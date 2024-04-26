```mermaid
flowchart LR
    A[API Client] <--> B[Web Frontend]
    subgraph cloud [Cloud Deployment]
            B <--> C[(Datastore)]
            C <--> D[Worker 1]
            C <--> E[Worker 2]
            C <--> F[Worker N]
        subgraph workers [Worker Pool]
            D
            E
            F
        end
    end
    G[Alfalfa BACnet Bridge] <--> B
    H[Third Party API Compatible Tool] <--> B
    I[Alfalfa Bridge to Distribution Grid Model] <--> B
```