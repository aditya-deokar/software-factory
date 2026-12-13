# Production checklist

Infrastructure, deployment, security, and operations. Walk this list before
a messaging change reaches production, and use it as the frame for an audit.

## Concept

A RabbitMQ change is production-ready when the broker is sized and
secured, topology is reproducible, every queue is observable, and on-call
knows what to do when a queue backs up. Code that works on a laptop broker
meets none of that by default.

## Why it exists

Most RabbitMQ incidents are operational: a disk fills, a DLQ grows for
weeks, a consumer silently stops, a guest account is left open. Each one is
cheap to prevent and expensive to discover.

## Local and dev setup

```yaml
# docker-compose.yml (development)
services:
  rabbitmq:
    image: rabbitmq:4.4-management     # pin the version production runs
    hostname: rabbitmq                 # node name and data dir depend on it
    ports:
      - "5672:5672"                    # AMQP
      - "15672:15672"                  # management UI
    environment:
      RABBITMQ_DEFAULT_USER: dev
      RABBITMQ_DEFAULT_PASS: dev       # dev only; production uses secrets
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
      - ./rabbitmq/definitions.json:/etc/rabbitmq/definitions.json:ro
      - ./rabbitmq/rabbitmq.conf:/etc/rabbitmq/conf.d/20-app.conf:ro
volumes:
  rabbitmq-data:
```

```ini
# rabbitmq/rabbitmq.conf
definitions.import_backend = local_filesystem
definitions.local.path = /etc/rabbitmq/definitions.json
```

Export definitions from a configured broker with
`rabbitmqctl export_definitions /tmp/definitions.json` or the management
API, and keep them in the repo.

## Topology and configuration

- [ ] Every exchange, queue, binding, and policy is defined in code or in a
      committed definitions file. Nothing exists only because someone
      clicked it in the UI.
- [ ] Production-critical queues are quorum queues. No classic mirroring
      policies (`ha-mode`, `ha-params`); they were removed in 4.0.
- [ ] No `x-queue-mode: lazy` arguments or `queue-mode` policies; ignored
      since 3.12.
- [ ] Limits, TTLs, DLX, delivery limits, and delayed retry live in
      policies, applied with `--apply-to` the right queue type.
- [ ] Every quorum queue has a dead-letter target. Every DLQ has an owner
      and an alert.
- [ ] Queues that can grow have `max-length` or `max-length-bytes` with a
      chosen overflow behaviour.
- [ ] No use of the archived delayed-message-exchange plugin; any existing
      use has a migration plan.

## Cluster and capacity

- [ ] Three nodes (or five) for quorum queues to survive one (or two) node
      losses. Nodes in separate failure domains.
- [ ] Memory high watermark understood (default 0.6 of RAM); the node has
      headroom at peak queue depth.
- [ ] `disk_free_limit` raised well above the default (for example
      `disk_free_limit.absolute = 5GB`, or relative to RAM); disk alarms
      block every publisher.
- [ ] File descriptor limits sized for connections (each connection uses
      one).
- [ ] On Kubernetes, the RabbitMQ Cluster Operator manages the cluster,
      with persistent volumes and pod anti-affinity.
- [ ] Upgrade path checked: supported version jumps, feature flags enabled
      before upgrading, client compatibility.

## Security

- [ ] The `guest` user is deleted or never exposed. (It can only connect
      from localhost by default; do not change that.)
- [ ] One user per service, with permissions limited by vhost and regex
      (configure, write, read) to the resources it needs.
- [ ] Credentials come from the secret store, not the repo or image.
- [ ] TLS for client connections (`amqps://`, port 5671) and inter-node
      traffic outside a trusted network; certificates rotated.
- [ ] The management UI is not on the public internet; access through VPN
      or SSO (OAuth 2 plugin) where available.
- [ ] Vhosts separate environments or tenants.
- [ ] Message payloads carry no secrets; PII is minimised and covered by
      retention rules (DLQs hold data too).

## Observability

- [ ] Prometheus plugin enabled (`rabbitmq_prometheus`, port 15692) and
      scraped; the standard Grafana dashboards installed.
- [ ] Alerts:

| Signal | Alert when |
|---|---|
| Queue ready depth | Grows steadily for N minutes, or passes a per-queue threshold |
| Messages unacknowledged | High and flat (consumers stuck) |
| Consumers on a work queue | Zero |
| DLQ depth | Greater than zero, or above the agreed rate |
| Memory or disk alarm | Any |
| Publisher blocked or flow-controlled connections | Any sustained |
| Redelivery rate | Spikes (crash loops, requeue loops) |
| Connection or channel churn | High (connection per request bug) |
| Node down, quorum queue without leader or below quorum | Any |
| Outbox lag (app metric) | Oldest unsent row older than N seconds |

- [ ] Application logs carry `messageId`, `correlationId`, queue, and
      outcome. Traces propagate through message headers.

## Operations

- [ ] A runbook per critical queue: what it does, owner, normal depth,
      what to check when it backs up, how to replay its DLQ.
- [ ] A DLQ replay tool (script or shovel) that is tested, rate-limited,
      and resets retry counters.
- [ ] Deploys drain consumers gracefully (termination grace period longer
      than the consumer's drain timeout).
- [ ] Backups: definitions are in git; message backup is not a substitute
      for replication (quorum) and idempotent replay from source systems.
- [ ] Capacity reviewed when traffic or message size changes.

## Real-world use case

Before launching order events in production: definitions committed, three
node cluster with quorum queues, per-service users, TLS, DLQ alerts routed
to the billing team, a runbook in the service README, and a staging soak
showing flat queue depth at twice expected peak.

## Use when

Every change that adds or alters queues, exchanges, policies, users, or
broker configuration in an environment other people depend on.

## Common mistakes

- Topology created by hand in production and lost on rebuild.
- Default disk limit on a small volume.
- One shared admin user for every service.
- Alerting on queue depth only, missing "zero consumers".
- DLQs with no alert, discovered months later with a million messages.

## Production considerations

- Managed services (Amazon MQ, CloudAMQP) change what you control: check
  their supported versions, plugins, and policy limits before designing
  around a feature.
- Blue-green broker upgrades (a new cluster plus shovels or federation)
  avoid rolling-upgrade risk for large version jumps.

## Interview-level understanding

- **Why delete guest?** It is a well-known credential; RabbitMQ limits it
  to localhost, and anything that loosens that becomes an open door.
- **Which single alert catches the most outages?** Zero consumers on a
  work queue, paired with steady depth growth.
- **Why keep definitions in git?** The topology is part of the application;
  a rebuilt broker must come back identical.
