# Runtime Flow: Universal Solver Fabric

This document details the canonical runtime path for executing an optimization request through the Universal Solver Fabric, deployed as a Platform Service.

## Canonical Runtime Path

The execution flow enforces strict separation between domain logic (the consumer application) and execution logic (the solver fabric).

1. **User Request**: An authorized consumer (e.g., Domain Application) initiates an optimization task.
2. **Platform Service API**: The request hits the `Optimization.SolverFabric.v1` Platform Service endpoint (`POST /execute`).
3. **Universal Solver Fabric**: The service validates the incoming payload against capability schemas and passes it to the fabric orchestrator.
4. **Solver Selection Engine**: The fabric queries the Selection Engine to deterministically rank registered solvers capable of handling the problem schema.
5. **Execution Adapter**: The highest-ranked active solver's specific adapter is invoked, binding the agnostic problem variables to the underlying engine's specific format.
6. **Execution & Evidence**: The engine executes the optimization. The adapter captures the result, convergence state, and generates cryptographic or deterministic evidence of the execution.
7. **Replay Metadata & Observability**: Telemetry is emitted, and the response is wrapped with replay metadata (e.g., seeds and versions) guaranteeing exact reproducibility before returning to the user.

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User as Consumer / User Application
    participant PS as Platform Service (API)
    participant Fabric as Universal Solver Fabric
    participant SE as Solver Selection Engine
    participant Adapter as Execution Adapter
    participant Engine as Optimization Engine (e.g. Qiskit, OR-Tools)
    
    User->>PS: POST /execute (Problem Payload)
    activate PS
    PS->>Fabric: Validate Request Schema
    activate Fabric
    
    Fabric->>SE: select_solvers(constraints, problem_type)
    activate SE
    SE-->>Fabric: Ranked List of Compatible Solvers
    deactivate SE
    
    Fabric->>Adapter: bind_and_execute(ProblemPayload)
    activate Adapter
    Adapter->>Engine: Translate & Execute
    activate Engine
    Engine-->>Adapter: Raw Result + Telemetry
    deactivate Engine
    
    Adapter->>Adapter: Generate Evidence & Replay Metadata
    Adapter-->>Fabric: Standardized Response (Solution + Metadata)
    deactivate Adapter
    
    Fabric-->>PS: Response Object
    deactivate Fabric
    
    PS-->>User: 200 OK (Solution + Confidence + Replay Metadata)
    deactivate PS
```
