# Sentinel automation playbooks

Two Azure Logic Apps playbooks built for the [Pacific Watch SOC](https://github.com/jennafrank/cyber-range-soc). Both are advisory: neither closes an incident nor takes a containment action.

One turns a Sentinel incident into a Jira case. The other reads 90 days of incident history for the same account, host or IP and posts a recommendation as a comment, leaving the decision to the analyst. Both are rule-based: there is no model or other AI anywhere in either playbook. Sentinel to Jira is a sanitized definition to read and adapt. Incident Lookback is an ARM template you can deploy with your own workspace ID, once its managed identity has the role described under Permission setup.

| Playbook | What it does | Status |
|---|---|---|
| [`sentinel-to-jira.workflow.json`](sentinel-to-jira/sentinel-to-jira.workflow.json) | Turns a Sentinel incident into a Jira Alert Case | Built and run on the cyber range. Currently inactive |
| [`incident-lookback.azuredeploy.json`](incident-lookback/incident-lookback.azuredeploy.json) | Checks 90 days of incidents for the same account, host or IP, then comments a recommendation on the incident | Tested in a lab workspace on sample incidents, December 2026. Not attached to an automation rule |

## Sentinel to Jira

```mermaid
flowchart LR
    A[Sentinel incident] --> B[Parse alert details]
    B --> C[Build description and dedup key]
    C --> D[Key Vault: get credential]
    D --> E[Create Jira case]
```

This is a sanitized workflow definition for reference, not a one-click deployment. Replace every `YOUR_` value and `YOUR-SITE`. The `customfield_` IDs belong to the original Jira project and must be mapped to yours.

**The parsing problem.** Sentinel delivers custom details as a JSON string inside the alert, and each value is an array with one item. Lists are encoded a second time. The workflow decodes both layers and falls back safely when a field is missing.

**Credential handling.** The Jira credential comes from Key Vault at run time. Key Vault alone was not enough: Logic Apps saves step outputs in run history, so the secret was readable there. The Key Vault step now has secure inputs and outputs, and the HTTP step has secure inputs.

### Known limits

- The dedup key is written to the Jira case, but nothing searches for it first. Duplicates are not suppressed.
- The key is the rule name plus the hour. It has no host or account, so two different hosts hit by the same rule in one hour would share a key. This needs fixing before the key is used to suppress anything.
- Only the first alert in an incident is read.
- The Alert Count field is filled from the `Accounts` custom detail, so it holds an account count where one exists and 0 otherwise.

## Incident lookback

```mermaid
flowchart LR
    A[Sentinel incident] --> B[KQL lookback]
    B --> C[Comment with recommendation]
    C --> D[Analyst decides]
```

The query is also in [`incident-lookback.kql`](incident-lookback/incident-lookback.kql) for reading and tuning.

| Result | When |
|---|---|
| **No history** | No earlier incident shares these entities |
| **Review first** | Any related incident was closed as a true positive |
| **Possible recurring false positive** | At least 3 incidents share the same rule and the same account or IP, and all were closed as false positives |
| **Inconclusive** | Anything else |

**Design choices**

- **A shared host alone is weak evidence.** Busy hosts appear in many incidents, so a host match never supports a false positive recommendation.
- **One true positive outweighs any number of false positives.**
- **Missing verdicts are counted and shown,** not treated as benign.
- **Entity names are untrusted.** An attacker chooses the usernames in failed logons, so names are base64-encoded before they reach the query and cleaned before they reach the comment.
- **Managed identity, no stored credentials.** It needs Microsoft Sentinel Responder on the workspace.

The threshold of 3 is a starting value, not a measured one.

### Test results

Run in a lab Sentinel workspace against four sample incidents that shared one rule, account, IP and host. Each test ran the playbook on incident 4 after changing the verdicts on incidents 1 to 3.

| Verdicts on incidents 1 to 3 | Recommendation posted | As expected |
|---|---|---|
| None recorded | Inconclusive | Yes |
| 3 false positives | Possible recurring false positive | Yes |
| 2 false positives, 1 true positive | Review first | Yes |

The "No history" result has not been tested, and the playbook has not been run on real incident data.

### Permission setup

Assign Microsoft Sentinel Responder to the playbook's managed identity **on the Log Analytics workspace**. Assigning it on the playbook's API connection looks similar in the portal, but the query then fails with `403 InsufficientAccessError`. In testing, the role took between four and six minutes to take effect.

## Repo layout

```
sentinel-to-jira/
  sentinel-to-jira.workflow.json      workflow definition (sanitized)
incident-lookback/
  incident-lookback.azuredeploy.json  ARM template
  incident-lookback.kql               the lookback query, for reading and tuning
```

## License

MIT. See [LICENSE](LICENSE).
