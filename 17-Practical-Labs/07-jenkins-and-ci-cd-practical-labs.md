# Jenkins and CI CD Practical Labs

## Lab objective
Practise 17-Practical-Labs tasks in a controlled environment and learn to verify the result. Use a disposable local environment or an explicitly approved cloud sandbox.

## Prerequisites
- A computer with a terminal and a code editor.
- Required CLI/SDK installed and version checked.
- A test project/repository with no production credentials.
- For cloud labs: confirm account permissions, region, budget alerts and free-tier limits before creating resources.

## Lab workflow
1. Read the relevant detailed notes in this repository.
2. Create a separate working directory and record tool versions.
3. Implement the smallest working configuration.
4. Validate syntax/configuration before applying changes.
5. Run the task and capture the important output.
6. Test a failure case, such as invalid input, denied access or unavailable dependency.
7. Fix the issue and repeat the verification.
8. Destroy temporary resources and confirm that billable resources are removed.

## Suggested exercises
- Draw the architecture and identify trust boundaries.
- Configure a basic service/resource using documented defaults.
- Add health checks and useful logs.
- Restrict access using least privilege.
- Simulate one failure and troubleshoot using evidence.
- Automate repeatable steps and store code in Git.

## Evidence to record
| Evidence | What to capture |
|---|---|
| Environment | OS, tool versions and prerequisites |
| Configuration | Sanitised config; never publish secrets |
| Execution | Key commands and meaningful output |
| Verification | Health check, test or resource state |
| Troubleshooting | Symptom, evidence, root cause and fix |
| Cleanup | Confirmation that temporary resources were removed |

## Safety
Never paste access keys, tokens, passwords, private keys or personal data into screenshots or Git. Avoid destructive commands on a personal or production system. Follow organisational approval and change-control rules.
