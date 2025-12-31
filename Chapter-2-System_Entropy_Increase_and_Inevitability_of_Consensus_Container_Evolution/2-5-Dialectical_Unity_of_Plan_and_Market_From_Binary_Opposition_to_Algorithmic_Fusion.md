# Chapter 2-5: System Fusion of Protocol and Competition: From "Resource Lock" to "Dynamic Scheduling"

## 1. Historical Debt of System Architecture: Hard Coding and Resource Contention

For a long time, distributed systems have been trapped in the architectural opposition between "Static Allocation" and "Preemptive Competition".
*   **Defects of Static Allocation**: Strong in system stability and resource reservation, but fails in the **Lag** of micro-regulation and **Resource Waste**. Central control nodes cannot sense load changes at the end in real-time, leading to "resource idleness" or "starvation".
*   **Defects of Preemptive Scheduling (Preemptive Competition)**: Strong in resource utilization rate, but fails in **Unpredictability** and **Thundering Herd Problem**. Disordered resource scrambling often leads to avalanches after system overload, at the cost of huge computing power waste and service unavailability.

**"Consensus Container" Proposes:** This opposition is a product of the pre-cloud-native era. Today, with highly mature microservice and container orchestration technologies, we have the capability to introduce **Fusion** at the architecture level through **Cloud Native Architecture**, retaining "QoS Guarantee" for core services while introducing "Elastic Scaling" for edge services.

## 2. Architectural Isomorphism: Kubernetes as "Protocol-ized Resource Scheduling Network"

We observe that the underlying logic of Kubernetes (K8s) architecture, which supports global digital infrastructure, is precisely **"Perfect Fusion of Declarative Configuration and Dynamic Controllers"**.

### 1. Macro Layer: Declarative API as "Protocol"
In containers, we do not directly operate underlying resources but submit a "Manifest".
*   **Set Goal**: For example, "Core service must always maintain 3 replicas with a memory limit of 512MB".
*   **Architectural Metaphor**: This corresponds to the system's **Baseline Management** and **SLA Guarantee**. It defines **"QoS Class"** and **"Resource Quota"**. No matter how traffic (internal interaction) fluctuates, the system must guarantee the resource supply of core businesses (such as basic computing power, storage, identity authentication) remains unshaken.
*   **Advantage**: Establishes **Determinism** of the system, avoiding deadlocks caused by resource scrambling.

### 2. Micro Layer: Controller Pattern as "Dynamic Response"
The K8s Control Loop constantly compares "Desired State" (Protocol) with "Actual State" (Status Quo).
*   **Dynamic Regulation**: When a service's traffic surges (load increases), HPA (Horizontal Pod Autoscaler) automatically scales out; when a node goes down (physical failure), the scheduler automatically migrates Pods to healthy nodes.
*   **Architectural Metaphor**: This corresponds to **Adaptive Mechanisms**. The system does not need manual intervention on "when to scale", but relies on distributed Metrics to respond to micro-loads in real-time.
*   **Advantage**: Establishes **Agility** of services, solving the difficulty of "Rigidity" in static architectures.

## 3. Iteration of Signal Medium: From "Token" to "Full-Link Observability"

The core defect of the old system lies in passing value signals through **"Single Token"**. However, Token signals are often not only delayed but also distorted (interfered by speculative behavior).

**Consensus Container Introduces "Full-Link Observability":**
1.  **De-financialized Signal Flow**: Within the container, we do not rely solely on Token transaction volume to judge demand. We use monitoring systems like Prometheus/Grafana to directly collect **Physical Metrics** (inventory level, consumption rate, queue depth) and **Experience Metrics** (node satisfaction, Issue resolution rate).
2.  **Duality of Data**:
    *   **As Signal for Scheduling**: Metrics trigger Scale actions in real-time, guiding millisecond-level scheduling of resources.
    *   **As Basis for Iteration**: Accumulation of Logs forms trend analysis, assisting the Architecture Committee in formulating "Base Image" updates for the next version.

## 4. Specific Practice of Hybrid Scheduling Strategy

### 1. "QoS Class" Strategy: Core Keep-Alive, Edge Competition
Kubernetes divides Pods into three QoS classes, which Consensus Container introduces into community resource governance:
*   **Guaranteed (Core Layer)**: Basic survival supplies, emergency medical care, basic education. These resources are absolutely locked by "Protocol", **Not Participating in Bidding**, and must be 100% satisfied no matter what happens. This is the **System Baseline**.
*   **Burstable (Hybrid Layer)**: Improvement resources (such as independent office space, high-performance terminals). These resources allow application within a certain range, but may be Throttled when resources are tight.
*   **BestEffort (Edge Layer)**: Personalized needs. Completely handed over to the **Internal Contribution Market**, whoever has high contribution value gets it, and is first "Evicted" (Recycled) when resources are insufficient.

### 2. Services Only "Restart", Nodes Never "Crash"
In the old system, failure in competition means node Crash.
In Consensus Container, we distinguish between **"Business Process"** and **"Base OS"**.
*   **Business Competition**: Different project groups (Services) can compete for efficiency; low efficiency ones will be "Offline" or "Rolled Back" by the system.
*   **Basic Fallback**: But the natural person attribute of participants belongs to "Host Resource". Even if the business process ends, the person will be "Rescheduled" to training nodes or maintenance nodes, **their basic survival Volume remains mounted**.
*   **Conclusion**: Use competitive pressure to optimize **Business Logic**, and use protocol guarantees to maintain **Node Liveness**.

## 5. Conclusion

"Consensus Container" is not doing "Addition" between static and dynamic, but realizing a **"CI/CD Pipeline"** in a higher dimension.

*   It utilizes the advantage of **Cloud Native Scheduling** to make protocols **"Real-time"**.
*   It utilizes **Immutable Infrastructure** to make competition **"Bounded"**.
*   It utilizes the mapping between **Physical and Digital Twins**, ensuring top-level architecture (Spec) can be losslessly translated into underlying running status (Status), and bottom-layer feedback can trigger updates to top-level architecture in real-time.

This is the engineering deduction of **Modern Distributed System Architecture** in the field of social collaboration.
