# Cutover and acceptance plan (proposed)

**Design-only supplement. No commands, cloud changes, migration, or acceptance tests have been executed.** Use only with prior authorization in a sandbox or approved change window; all examples refer to the fictional Harborline Services architecture.

## Readiness and ownership

| Owner | Required evidence before production cutover |
| --- | --- |
| Platform/network | Account baseline, private EKS and ALB access, corporate route/DNS validation, documented failover path |
| Application | Approved image digest and manifest version, smoke/load results, compatible schema, deployment rollback procedure |
| Database | Verified source/target compatibility and schema, authenticated read/write in STAGING, restorable backup, DMS validation and lag thresholds |
| Security/operations | Workload IAM and network isolation review, security findings triaged, alert/readiness checks |
| Change owner | Signed-off scope, notification/escalation path, change window, business decision-maker and STOP criteria |

## Cutover sequence

1. Confirm restore evidence, source/target configuration, release version, current replication lag, capacity and known exceptions. Pause if any mandatory gate is missing.
2. Start/verify authorized DMS full load plus CDC and data validation where supported. Reconcile important business totals, row counts, key relationships and unsupported objects independently; row counts alone are insufficient.
3. At the approved freeze time, block or pause source writes at the application boundary. Confirm in-flight transactions are drained. Record the source's last known committed change, then wait for migration catch-up and validate reconciliations. Do not interpret a low single lag metric alone as proof that every business transaction is present.
4. Confirm the new app is configured for the RDS hostname through the intended private network path with TLS and approved credentials. Keep old and new writers from operating concurrently. Promote the approved container digest and switch the internal DNS/traffic entry point using the controlled configuration.
5. Perform an authorized health check, an approved read, and an idempotent or rollback-safe write in the target. Verify actual HTTP content, data integrity, telemetry and alarms; assess response times and error rates. Record time at each checkpoint.
6. Declare go-live only after the business/change owner signs off. Keep the legacy system read-only and preserve rollback evidence during the agreed observation period. Retire it only after a separately approved decommission plan.

## Rollback decision tree

- **Before target writes are enabled:** Cancel cutover; if the source remains consistent, restore old application routing and authorize source writes. Reconcile data again before a future attempt.
- **After target writes are enabled:** Freeze both sides and escalate to the database/application owners. Do not simply switch DNS to a now-stale source. Recover via a verified reverse migration or a forward-fix/data reconciliation procedure that protects new writes, according to the approved recovery plan. Reverse DMS replication is not assumed or automatic.
- **Connectivity-only failure:** If source business data is still authoritative, remediate approved route/DNS/endpoint policy issues; retest the transaction and evaluate the recovery window before resuming.
- **Regional recovery:** Restore verified cross-Region backups into the recovery account/Region, rebuild required networking, secrets and workloads, then validate application/data health before updating the endpoint. Multi-AZ failover is distinct from regional recovery.

## Evidence template (blank, not completed)

| Check | Expected result | Actual evidence | Owner / timestamp |
| --- | --- | --- | --- |
| Private DNS | Intended private endpoint resolves from representative source | Pending | Pending |
| HTTPS and database-backed read | Correct response content, TLS, expected record | Pending | Pending |
| Cross-account isolation | Unauthorized DEV/WorkSpaces path to PROD denied | Pending | Pending |
| Application rollback | Prior image restored and health verified | Pending | Pending |
| Data reconciliation | Agreed business reconciliation criteria met | Pending | Pending |
| Planned Multi-AZ rehearsal | DB endpoints reconnect and app transactions recover | Pending | Pending |
| Backup restoration | Restored database plus application transaction; record RPO/RTO | Pending | Pending |
| DX/VPN rehearsal | Approved route failover and functional recovery verified | Pending | Pending |
| Release decision | Business/change owner signs off, or rollback declared | Pending | Pending |

## References

- [AWS DMS best practices](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_BestPractices.html)
- [AWS DMS ongoing replication](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html)
- [AWS DMS data validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html)
- [RDS point-in-time restoration](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)
