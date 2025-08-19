# Azure Lakehouse – Proyecto 1 (Plantilla Día 1)

**Objetivo**: Lakehouse en Azure con arquitectura *medallion* (bronze → silver → gold) para un caso retail (Olist).  
**Stack**: Azure Data Lake Storage Gen2 (ADLS), Databricks, Delta Lake, ADF (orquestación), Power BI/Fabric (consumo).

## Diagrama (Mermaid)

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

## Carpeta & Convenciones
```
/docs                -> diagramas, ADRs, runbooks
/docs/adr            -> decisiones de arquitectura
/src/bronze|silver|gold  -> notebooks/py para cada capa
/orchestration/adf   -> json de pipelines y linked services
/tests               -> pruebas de datos (p. ej., Great Expectations más adelante)
/ci                  -> workflows de GitHub Actions
```
- *Branching*: `main` (prod), `dev` (default), feature branches por cambio.
- Commits: [Conventional Commits](https://www.conventionalcommits.org/).

## Dataset
- Olist (e-commerce Brasil). Alternativas: NYC TLC (volumen), AdventureWorks (clásico).

## Entregables Día 1
- Repo creado y carpetas base.
- Diagrama + README inicial.
- Plantilla ADR creada.

## Próximos pasos
- Día 2: recursos Azure (RG, ADLS, Databricks, Key Vault) y carga de datos a `raw/`.
- Día 3: Auto Loader a bronze; Día 4: silver; Día 5: ADF orquestación.