# Production Troubleshooting Questions

## How to use this guide
Use the answers as a starting point. Explain the concept in your own words, add a practical example from a lab, and state how you would verify the result. Do not claim production experience you have not had.

## Core questions and answers

### 1. What is Production Troubleshooting Questions and why is it important?
Production Troubleshooting Questions is an important part of cloud and DevOps engineering because it helps teams build, deliver, operate and secure reliable applications. A strong answer should define the concept, explain the problem it solves, and give a short example.

### 2. Explain the main components.
Identify the control plane or management interface, the data or workload plane, configuration, identity/access controls, monitoring and failure-handling mechanisms where relevant. Describe how the components interact rather than only listing names.

### 3. How would you troubleshoot a failure?
1. Confirm the impact, scope and start time.
2. Check recent changes and deployment history.
3. Verify health, connectivity, permissions, capacity and dependencies.
4. Inspect relevant logs, metrics and events.
5. Form one hypothesis at a time and test safely.
6. Apply an approved mitigation, verify recovery and document the root cause.

### 4. What security practices would you apply?
Use least-privilege access, protect credentials, encrypt data in transit and at rest, patch supported versions, scan dependencies/images, restrict network exposure and audit important actions.

### 5. How do you demonstrate this in a portfolio?
Build a small reproducible lab, keep configuration in version control, document prerequisites and commands, capture expected outcomes, include failure tests, and explain cleanup/cost controls.

## Scenario questions

**A deployment succeeds but the application is unavailable. What do you check?**  
Check rollout status, process/container health, readiness checks, service discovery, ports, network policy/firewall rules, application logs and dependency health. Roll back only when evidence indicates the new release caused the issue and the rollback is approved.

**A service is slow but not down. How do you investigate?**  
Compare latency, traffic, error rate and saturation. Break the request path into application, database, network and external dependencies. Look for resource throttling, connection-pool exhaustion, slow queries and recent configuration changes.

**A secret was accidentally committed. What do you do?**  
Treat it as compromised: revoke or rotate it immediately, remove exposure from active branches/history where appropriate, inspect audit logs for misuse, move the secret to an approved secret manager, and add prevention checks. Deleting the visible line alone is not sufficient.

## Interview answer structure
- **Define:** one or two clear sentences.
- **Explain:** describe the mechanism and important components.
- **Example:** connect it to a small lab or project.
- **Operate:** explain monitoring, troubleshooting and security.
- **Verify:** mention the command, event, metric or test that proves success.

## Quick revision
- Understand the purpose before memorising commands.
- Be precise about trade-offs and limitations.
- Separate what you have practised from what you have only studied.
- In production scenarios: check impact → investigate evidence → fix under company policy → verify → document.
