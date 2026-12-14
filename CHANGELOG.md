# 0.19.0 (Dec 14, 2026)
* Upgraded pg-db-admin to 0.11, which removes the db admin invoker IAM user and its access key.
* Removed the `db_admin_invoker` output. Only postgres access modules older than 0.6.0 read it.
* Upgrading deletes the `*-invoker` IAM user, its access key and policy, and the function URL permission.

# 0.18.0 (Dec 14, 2026)
* Switched `metrics_reader` from an IAM user with access keys to an IAM role assumable by the Nullstone agent. The output is now `{ role_arn, session_duration }` and no longer sensitive.
* Upgrading deletes the `log-reader-*` IAM user and its access key.

# 0.17.0 (Nov 27, 2026)
* Added `storage_type` (default `gp2`, matching the previous hard-coded value, so existing instances are unchanged). Set `storage_type: gp3` to switch: an online modification followed by several hours of storage optimization with slightly elevated latency; gp3 costs about 20% less and has a 3,000 IOPS / 125 MiB/s baseline below 400 GiB.
* Added `monitoring_interval` (default `5`, unchanged) to control the Enhanced Monitoring sample rate; `0` disables it.

# 0.16.1 (Sep 21, 2026)
* Enabled `copy_tags_to_snapshot` so automated and final snapshots carry the workspace tags.

# 0.16.0 (Sep 01, 2026)
* Upgraded pg-db-admin to 0.10, adding the `ensure_role_password` event that repairs a role's password only when a login attempt with it fails.
* Added `db_admin_ensure_password` output so access modules only send the event to a lambda that supports it.

# 0.15.2 (Jul 15, 2026)
* Fixed terraform lock file.

# 0.15.1 (Jul 15, 2026)
* Added optional `connection.notification` that, when enabled, alerts when there is a high rate of errors on the db admin lambda.

# 0.15.0 (Jul 02, 2026)
* Added `var.log_retention` (default 90 days) to control CloudWatch retention for the postgresql and upgrade log groups.
* Upgraded terraform providers.
* Expanded tags to include governance elements: owner, data classification, etc.

# 0.14.2 (Jul 10, 2025)
* Updated default engine version to 17.

# 0.14.1 (Jun 23, 2025)
* Fixed metrics ordering to fix metrics retrieval error.

# 0.14.0 (Jun 05, 2025)
* Added `var.maintenance_window` to control system updates are applied.
* Added `var.auto_upgrade_minor` to allow disabling of minor version upgrades.

# 0.13.9 (May 29, 2025)
* Added `db_hostname` and `db_port` outputs.

# 0.13.8 (Apr 17, 2025)
* Eliminated problematic special characters from password generation.

# 0.13.7 (Mar 17, 2025)
* Added support for storage auto-scaling.

# 0.13.6 (Aug 07, 2024)
* Upgraded CA Certificate for RDS instance.

# 0.13.5 (Mar 10, 2024)
* Pinned aws provider upgrade in lockfile. 

# 0.13.4 (Mar 10, 2024)
* Upgraded aws provider to 5.26.0.

# 0.13.3 (Mar 10, 2024)
* Upgrade providers to latest.

# 0.13.2 (Feb 06, 2024)
* Added metrics support.

# 0.13.1 (Oct 24, 2023)
* Added description (with link to available choices) to `instance_class`.

# 0.13.0 (Oct 13, 2023)
* Upgraded `pg-db-admin` to support lambda invocations.

# 0.12.1 (Sep 07, 2023)
* Using `name_prefix` for db parameter group to ensure unique names in AWS.

# 0.12.0 (May 12, 2023)
* Upgraded `pg-db-admin` to fix issues when user chooses `database_name="postgres"` in postgres access.

# 0.11.5 (Feb 09, 2023)
* Added `db_admin_function_url` output.

## 0.9.1 (Jun 07, 2022)
* Fixed `random_string` `number` deprecation: changed to `numeric`. 

## 0.9.0 (Apr 19, 2022)
* All changes made to the database as a result of this module are now applied immediately.
* Minor version upgrades are now automatically performed.
* Postgresql logs are now emitted to a Cloudwatch log group.
* Removed unused `user` security group.
* Enabled enhanced monitoring on database instance.
* Secrets and logs are encrypted using a CMK (customer-managed key) instead of the default key.
* Enabled IAM authentication on database instance.
* Enabled query logging.
* Change default postgresql version to 13.
