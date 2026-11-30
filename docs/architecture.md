# Architecture

CloudStack schedules Ubuntu Server virtual machines. Kubernetes runs application workloads, while Docker supports containerized services. The diagram shows conceptual relationships without deployment-specific topology.

```mermaid
flowchart LR
    Visitors --> Cloudflare --> Apps
    Operators --> NetBird --> JumpServer[JumpServer Custom Edition]
    JumpServer --> Ubuntu
    subgraph Infrastructure
      CloudStack[Apache CloudStack] --> Ubuntu[Ubuntu Server VMs]
      Ubuntu --> Kubernetes --> Apps[Application workloads]
      Ubuntu --> Docker --> nBase
      Apps --> OTel[OpenTelemetry]
      OTel --> Jaeger
      OTel --> Grafana
      OTel --> Logstash --> Elasticsearch --> Kibana
    end
```

[Mermaid source](../diagrams/architecture.mmd)
