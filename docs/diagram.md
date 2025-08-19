# Diagrama de Arquitectura (Mermaid)

Pega este bloque en el README o mantenlo aquí para versionarlo.

```mermaid
flowchart LR
  subgraph Azure["Azure"]
    subgraph Storage["ADLS Gen2"]
      RAW[[raw/olist/*]] -->|Auto Loader| BRZ[[bronze tables]]
      BRZ --> SLV[[silver tables]]
      SLV --> GLD[[gold tables]]
    end
    ADF["Azure Data Factory (orquestración)"] -->|Notebook tasks| DBX["Databricks"]
    DBX --> Storage
  end
  GLD --> PBI["Power BI / Fabric (Direct Lake más adelante)"]
```