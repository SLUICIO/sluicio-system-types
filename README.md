# Sluicio system types

Community-shared **system types** for [Sluicio](https://sluicio.com) —
portable monitoring definitions for the brokers, gateways, and runtimes
that carry your integrations. Each file bundles what Sluicio needs to
recognise a system and watch it: metric-name **detection prefixes** and
a set of **starter health checks** (metric thresholds, log matchers,
failed-trace / latency / traffic dead-man rules).

One YAML file. Export from your cell, import into any other. Apache-2.0.

## Use a type from this repo

Download the `.systemtype.yaml` you want from [`types/`](types/), then
either:

- **UI**: System types → **Import…** → pick the file, or
- **API**:

  ```sh
  curl -X POST https://your-cell.example.com/api/v1/system-types/import \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/yaml" \
    --data-binary @rabbitmq.systemtype.yaml
  ```

Importing a key that matches a Sluicio built-in creates your org's
**override** of it; a new key becomes a custom type. Add `?replace=true`
to update a type you imported before.

## Share your own

1. Build your type in Sluicio (System types → New, or fork a built-in
   and tune the checks on a real system).
2. System types → **Export** — you get `<key>.systemtype.yaml`.
3. Open a PR adding it to `types/`.

Guidelines:

- Name the file `<key>.systemtype.yaml`; keys are lowercase
  (`[a-z0-9._-]`, max 63 chars).
- Add a short comment header: what it monitors, which versions you
  tested against, anything a stranger should know before trusting the
  thresholds.
- No credentials, internal hostnames, or company-specific values —
  the file is meant to travel.
- Thresholds are starting points, not gospel — say so in the header if
  yours are opinionated.

The full format specification lives in the app repo:
[docs/system-types-sharing.md](https://github.com/SLUICIO/sluicio-app/blob/main/docs/system-types-sharing.md).

## Included types

| Type | File | What it watches |
|---|---|---|
| .NET service | [`types/dotnet-service.systemtype.yaml`](types/dotnet-service.systemtype.yaml) | Runtime counters, error rates |
| ActiveMQ Artemis | [`types/artemis.systemtype.yaml`](types/artemis.systemtype.yaml) | Address/queue metrics, broker health |
| Airflow DAG processor | [`types/airflow-dag-processor.systemtype.yaml`](types/airflow-dag-processor.systemtype.yaml) | DAG import errors, a stopped processor, an empty DAG bag, stale or slow parsing |
| Airflow triggerer | [`types/airflow-triggerer.systemtype.yaml`](types/airflow-triggerer.systemtype.yaml) | A stopped triggerer, a trigger blocking the async loop, capacity |
| Apache Airflow | [`types/airflow.systemtype.yaml`](types/airflow.systemtype.yaml) | The SCHEDULER: per-DAG task and operator failures, a stopped scheduler, pool starvation, executor saturation |
| Apache Camel | [`types/camel.systemtype.yaml`](types/camel.systemtype.yaml) | Per-route failures, dead-lettering, in-flight backlog, stopped routes, broker redeliveries, failed and slow exchanges |
| Apache Cassandra | [`types/cassandra.systemtype.yaml`](types/cassandra.systemtype.yaml) | Refused, failed and timed out requests, nodes that miss their writes, compactions that fall behind, a cluster that stopped reporting. Read by OpenTelemetry's Java agent or JMX scraper |
| Apache Kafka | [`types/kafka.systemtype.yaml`](types/kafka.systemtype.yaml) | Consumer-group lag, empty groups, in-sync replicas, broker count |
| Apache Pulsar | [`types/pulsar.systemtype.yaml`](types/pulsar.systemtype.yaml) | A broker SCRAPED from `/metrics/` (`pulsar_*`): topic backlog, backlog age, consumers blocked on unacked messages, backlog quota evicting unread messages |
| Apache Pulsar (OpenTelemetry) | [`types/pulsar-otel.systemtype.yaml`](types/pulsar-otel.systemtype.yaml) | The same checks for a broker that exports OTLP itself (`pulsar.broker.*`) |
| Argo CD | [`types/argocd.systemtype.yaml`](types/argocd.systemtype.yaml) | The application controller: applications that are degraded, cannot be compared with Git or failed to sync, lost clusters, a stopped controller |
| Azure Service Bus | [`types/azure-servicebus.systemtype.yaml`](types/azure-servicebus.systemtype.yaml) | Per-queue/subscription depth and DLQ metrics |
| cert-manager | [`types/cert-manager.systemtype.yaml`](types/cert-manager.systemtype.yaml) | Certificates that are not ready or overdue for renewal, issuers that cannot issue, a stopped controller |
| Confluent Kafka | [`types/confluent-kafka.systemtype.yaml`](types/confluent-kafka.systemtype.yaml) | Consumer lag, cluster load, hot partitions (Confluent Cloud Metrics API) |
| Debezium | [`types/debezium.systemtype.yaml`](types/debezium.systemtype.yaml) | Connector connectivity, CDC lag, event-queue capacity |
| Grafana Alloy | [`types/alloy.systemtype.yaml`](types/alloy.systemtype.yaml) | Unhealthy components, a rejected configuration, a full export queue, traces, metrics and logs that do not get through. Not recognised as an OTel Collector: its `otelcol_*` counters have other names |
| Harbor | [`types/harbor.systemtype.yaml`](types/harbor.systemtype.yaml) | The EXPORTER: an unhealthy or silent registry, the component that is down, jobs waiting to start |
| Harbor job service | [`types/harbor-jobservice.systemtype.yaml`](types/harbor-jobservice.systemtype.yaml) | Failing replication, scan, garbage collection and retention jobs, which leave Harbor itself healthy |
| Kargo | [`types/kargo.systemtype.yaml`](types/kargo.systemtype.yaml) | Failed promotions and verifications, unhealthy stages, warehouses that cannot find freight, a stopped controller. Split per project |
| kgateway | [`types/kgateway.systemtype.yaml`](types/kgateway.systemtype.yaml) | The gateway PROXY (Envoy): failed requests, routes to a missing backend, unhealthy, refusing and timing-out backends, latency, a silent or stopped proxy, a proxy cut off from its control plane. Picked by hand: nothing in Envoy's telemetry names kgateway |
| kgateway control plane | [`types/kgateway-controller.systemtype.yaml`](types/kgateway-controller.systemtype.yaml) | Configuration a gateway rejected (routes still say Programmed and are not served), a stopped controller, reconcile, translation and status-write failures |
| KrakenD | [`types/krakend.systemtype.yaml`](types/krakend.systemtype.yaml) | Gateway 5xx/error traces, backend transport failures & timeouts |
| Kubernetes | [`types/kubernetes.systemtype.yaml`](types/kubernetes.systemtype.yaml) | Node readiness, deployment availability, restart loops, failed pods and Jobs, node disk (k0s, k3s, RKE2, MicroK8s, kubeadm, EKS, AKS, GKE, OpenShift) |
| Kubernetes (kube-state-metrics) | [`types/kube-state-metrics.systemtype.yaml`](types/kube-state-metrics.systemtype.yaml) | The same cluster through kube-state-metrics or the Grafana k8s-monitoring chart (`kube_*`): nodes, deployments, containers that cannot start, restart loops, failed Jobs, DaemonSets |
| MySQL | [`types/mysql.systemtype.yaml`](types/mysql.systemtype.yaml) | A server that stopped answering, refused connections, a replica that is behind or stopped, row lock waits, slow queries. Read by the Collector's `mysql` receiver, with `mysql.connection.errors`, `mysql.query.slow.count` and `mysql.replica.time_behind_source` enabled |
| NATS | [`types/nats.systemtype.yaml`](types/nats.systemtype.yaml) | Slow consumers, client connections, server memory |
| Node-RED | [`types/node-red.systemtype.yaml`](types/node-red.systemtype.yaml) | Failed and incomplete flow executions, slow flows, a runtime gone quiet. Detected from `node_red.` SPAN ATTRIBUTES, not metric names |
| OTel Collector | [`types/otel-collector.systemtype.yaml`](types/otel-collector.systemtype.yaml) | Pipeline throughput, refused/dropped telemetry |
| Paperless-ngx | [`types/paperless-ngx.systemtype.yaml`](types/paperless-ngx.systemtype.yaml) | Document ingest failures/latency, queue backlog, unfiled documents, component health, storage |
| PostgreSQL | [`types/postgresql.systemtype.yaml`](types/postgresql.systemtype.yaml) | A server that stopped answering, connections near the limit, deadlocks, a standby that is behind or gone. Read by the Collector's `postgresql` receiver, with `postgresql.deadlocks` enabled |
| RabbitMQ | [`types/rabbitmq.systemtype.yaml`](types/rabbitmq.systemtype.yaml) | Queue depth, consumers, delivery health |
| Renovate | [`types/renovate.systemtype.yaml`](types/renovate.systemtype.yaml) | Runs that could not start, repositories it gave up on, rate limiting, runs that did not happen. Detected from `renovate.` SPAN ATTRIBUTES, not metric names |
| WSO2 API Manager | [`types/wso2-apim.systemtype.yaml`](types/wso2-apim.systemtype.yaml) | Failed invocations, gateway latency, dead-man, error logs, JVM heap |

Most of these mirror the built-ins shipped with Sluicio, exported verbatim -
fork away.
