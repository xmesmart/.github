# Deployment Policy

Status: proposed baseline.

Development, staging and production should be separated according to product needs. Use environment-specific least-privilege credentials and keep them outside the repository. Never include infrastructure addresses, credentials or production data in public governance files.

Before deployment: verify authorization, target environment, artifact identity, configuration, migration plan, backups, rollback procedure and health checks. Test in staging when available. Do not run remote commands, change DNS, execute production migrations or deploy without explicit approval for the target and scope.

After an authorized deployment: verify health and relevant functionality, record the release and outcome, and report any failure. Stop on unexpected conditions and follow the approved recovery plan; do not improvise destructive actions.
