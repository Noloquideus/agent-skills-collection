# Observability and performance

Correlate request IDs across services and classify actual error sources. Distinguish current gauges, historical counters, latency distributions and missing telemetry; never fabricate zero values.

## Metrics, dashboards and alerts

| Name | URL | Use for |
| --- | --- | --- |
| Prometheus | https://prometheus.io/ | Metrics and alert expressions |
| Grafana | https://grafana.com/oss/grafana/ | Dashboards and time-range comparison |
| Alertmanager | https://prometheus.io/docs/alerting/latest/alertmanager/ | Alert routing and grouping |
| VictoriaMetrics | https://victoriametrics.com/ | Time-series storage |
| OpenMetrics | https://openmetrics.io/ | Metrics exposition specification |

## Traces and logs

| Name | URL | Use for |
| --- | --- | --- |
| OpenTelemetry | https://opentelemetry.io/docs/ | Vendor-neutral traces, metrics and logs |
| Jaeger | https://www.jaegertracing.io/ | Distributed tracing |
| Grafana Tempo | https://grafana.com/oss/tempo/ | Trace storage |
| Grafana Loki | https://grafana.com/oss/loki/ | Log aggregation |
| Vector | https://vector.dev/ | Telemetry pipeline |
| Fluent Bit | https://fluentbit.io/ | Log and telemetry forwarding |
| Sentry | https://github.com/getsentry/sentry | Error tracking and application performance |

## Profiling and diagnosis

| Name | URL | Use for |
| --- | --- | --- |
| Pyroscope | https://grafana.com/oss/pyroscope/ | Continuous profiles |
| py-spy | https://github.com/benfred/py-spy | Python sampling profiler |
| Scalene | https://github.com/plasma-umass/scalene | Python CPU and memory profiling |
| Perfetto | https://perfetto.dev/ | System tracing and performance analysis |
| Android Macrobenchmark | https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview | Android UI and startup benchmarks |
| Google SRE books | https://sre.google/books/ | SLOs, alerting and operating practices |
