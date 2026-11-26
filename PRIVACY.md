# Grafana Mimir on TOS privacy policy

This policy covers the self-hosted TOS package for Grafana Mimir. The NAS administrator operates the installation and controls its data and backups.

## Data and purpose

Mimir receives Prometheus metrics, labels and samples, and serves queries to connected clients. Labels can contain addresses or other sensitive identifiers. Metrics blocks, write-ahead logs, rules and alerting state may be stored under `/var/lib/mimir/mimir` on the NAS.

## Sharing and external services

The package uses local filesystem storage and disables Grafana usage reporting. Clients that are allowed to query the service receive matching data. Alerts can send labels and annotations to the destinations configured by the operator.

Installation and updates can contact TOS distribution services and container registries to obtain packages and images. Requests to external services are handled according to the services and locations selected by the operator.

## Retention, access, correction and deletion

Retention is controlled by Mimir's deployed storage settings and the administrator's backup policy. Query or export data through the Mimir API. To correct a metric, fix its source and, where needed, remove affected data with Mimir's supported deletion controls. For instance-wide deletion, stop the service before removing its data.

To remove an entire instance, stop it and identify the app-owned storage in Docker Manager before deleting it. The NAS administrator should handle retained backups separately and verify the effects of the TOS uninstall options. Contact the NAS administrator to request access, correction or deletion of data held by the instance.

## Security and support

The single-instance package runs with multitenancy disabled. Keep the service on a trusted network and apply authentication and TLS at a proxy when allowing access across trust boundaries.

For questions about the TOS package, use the repository's issue tracker. Omit private data, credentials and unredacted logs from public reports.
