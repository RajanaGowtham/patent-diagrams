#Ethics Patent Diagrams
---

## 🔷 System Architecture

```mermaid
flowchart LR

%% INPUT
subgraph INPUT
direction TB
A1[Network Traffic]
A2[Endpoints]
A3[Cloud Systems]
A4[IoT Devices]
A5[Threat Intelligence]
end

%% CORE
subgraph CORE[AI Threat Processing]
direction TB
B[Data Collection & Preprocessing]
C[Behavior Analysis Engine]
D[Generative AI Simulation]
E[Prediction & Risk Engine]
end

%% OUTPUT
subgraph OUTPUT
direction TB
F[Automated Response]
G[Security Dashboard]
end

%% LEARNING
H[Model Learning Loop]

%% FLOW
A1 --> B
A2 --> B
A3 --> B
A4 --> B
A5 --> B

B --> C
B --> D
C --> E
D --> E

E --> F
F --> G

G --> H
H --> E
H --> C

%% SAFE STYLING (GitHub compatible)
classDef input fill:#e3f2fd,color:#000;
classDef core fill:#e8f5e9,color:#000;
classDef output fill:#ede7f6,color:#000;
classDef learn fill:#fce4ec,color:#000;

class A1,A2,A3,A4,A5 input
class B,C,D,E core
class F,G output
class H learn
```

---

## 🔷 Level 3 Data Flow Diagram (DFD)

```mermaid
flowchart LR

%% ENTITIES
User((Security Analyst))
Systems((Systems & Devices))
Intel((Threat Intelligence))

%% DATA STORES
D1[(Raw Logs)]
D2[(Processed Data)]
D3[(Behavior Models)]
D4[(Threat Models)]
D5[(Incident Logs)]

%% STAGE 1
subgraph S1[1. Data Collection]
direction TB
P11[Collect Logs]
P12[Collect Network Data]
P13[Ingest Threat Intel]
end

%% STAGE 2
subgraph S2[2. Processing]
direction TB
P21[Clean Data]
P22[Normalize Data]
P23[Extract Features]
end

%% STAGE 3
subgraph S3[3. Analysis]
direction TB
P31[Build Baseline]
P32[Detect Anomalies]
P33[Predict Threats]
end

%% STAGE 4
subgraph S4[4. Response]
direction TB
P41[Classify Threat]
P42[Execute Actions]
end

%% STAGE 5
subgraph S5[5. Output & Learning]
direction TB
P51[Generate Alerts]
P52[Update Models]
end

%% FLOW
Systems --> P11
Systems --> P12
Intel --> P13

P11 --> D1
P12 --> D1
P13 --> D1

D1 --> P21
P21 --> P22
P22 --> D2

D2 --> P23
P23 --> P31

P31 --> D3
D2 --> P32
D3 --> P32

P32 --> P33
P33 --> D4

P33 --> P41
P41 --> P42

P42 --> D5
P42 --> P51

P51 --> User

User --> P52
D5 --> P52
P52 --> D4

%% SAFE STYLING
classDef entity fill:#e3f2fd,color:#000;
classDef process fill:#e8f5e9,color:#000;
classDef store fill:#fff3e0,color:#000;

class User,Systems,Intel entity
class P11,P12,P13,P21,P22,P23,P31,P32,P33,P41,P42,P51,P52 process
class D1,D2,D3,D4,D5 store
```
