<p align="center">
  <img src="./assets/banner-v2.svg" width="100%" alt="Aaditya Bhilegaonkar: Data Engineer + AI Engineer"/>
</p>

<p align="center">
  <a href="https://github.com/Aaditya-git">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=640&lines=Bad+data+is+a+business+risk%2C+not+a+ticket.;Every+job+safe+to+re-run.;Catch+it+before+downstream+does." alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aadityabhilegaonkar/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://youtu.be/sccuBocRD4s"><img src="https://img.shields.io/badge/60--sec_intro-FF0000?style=flat&logo=youtube&logoColor=white" alt="Intro video"/></a>
  <img src="https://img.shields.io/badge/Based_in-Sunnyvale%2C_CA-555?style=flat" alt="Location"/>
  <img src="https://img.shields.io/badge/Open_to-Data_%26_AI_Engineering_roles-2ea44f?style=flat" alt="Open to roles"/>
</p>

---

### The short version

```python
class Aaditya:
    role       = "Data Engineer / AI Engineer"
    experience = "3 years: telecom billing at scale, ed-tech data platforms, LLM research"
    builds     = ["ETL/ELT pipelines", "data models + warehouses", "LLM + agent systems"]
    habits     = [
        "assume the source will misbehave",
        "make every job safe to re-run",
        "catch it before downstream does",
        "know exactly what breaks before shipping a change",
    ]
    currently  = "building tools that make data pipelines debug themselves"
```

---

### Things I built because I needed them

| Project | The problem | What it does |
|---|---|---|
| [**blast-radius**](https://github.com/Aaditya-git/blast-radius) | You rename a column and three dashboards break next week | Claude Code skill that traces every downstream consumer across dbt, SQL, Python, notebooks and orchestration, then writes the migration plan |
| [**agentic-data-engineering-platform**](https://github.com/Aaditya-git/agentic-data-engineering-platform) | Writing the same pipeline boilerplate over and over | Multi-agent ETL builder on Google ADK: describe a pipeline in YAML, agents generate and orchestrate it on BigQuery or DuckDB |
| [**cc-catalyst**](https://github.com/Aaditya-git/cc-catalyst) | AI coding sessions burn tokens on noise | Local proxy for Claude Code that trims token usage without hurting output quality |
| [**chatgpt-kg**](https://github.com/Aaditya-git/chatgpt-kg) | Years of chat history, none of it searchable | Personal knowledge graph from ChatGPT exports in Neo4j, served to Claude Code through an MCP tool |
| [**LaRA**](https://github.com/Aaditya-git/LaRA) | RAG vs long-context benchmarks need a GPU cluster | Benchmark with a fully local Ollama run path, so RAG vs long-context LLM studies run on a laptop |
| [**snowflake-dbt-analytics**](https://github.com/Aaditya-git/snowflake-dbt-analytics) | Raw JSON and Parquet nobody can query | ELT on Snowflake with dbt: star schema, tests and docs |
| [**PYSPARK**](https://github.com/Aaditya-git/PYSPARK) | PySpark tutorials skip the parts that matter | Zero-to-working PySpark notebooks, my most starred repo |

---

### My stack, laid out the way I use it

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'fontFamily':'Fira Code, monospace'}}}%%
flowchart LR
    S["🛰️ Sources<br/>Kafka · APIs · S3 · Oracle"] --> I["📥 Ingest<br/>Python · Fivetran · Airflow"]
    I --> T["⚙️ Transform<br/>Spark · dbt · SQL"]
    T --> W["🏛️ Warehouse<br/>Snowflake · BigQuery · Redshift"]
    W --> A["🤖 AI layer<br/>LLMs · RAG · Agents · MCP"]
    T -.-> Q["🛡️ Guardrails<br/>tests · lineage · blast-radius"]
    Q -.-> W

    classDef stage fill:#0d1117,stroke:#36BCF7,stroke-width:2px,color:#e6edf3
    classDef guard fill:#0d1117,stroke:#2ea44f,stroke-width:2px,color:#e6edf3,stroke-dasharray:4 3
    class S,I,T,W,A stage
    class Q guard
```

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,kafka,postgres,mongodb,aws,gcp,docker,kubernetes,terraform,githubactions,fastapi,pytorch,linux,git&perline=14" alt="Tools"/>
</p>

---

<p align="center">
  <b>Hiring for data or AI engineering?</b> The fastest way to reach me is <a href="https://www.linkedin.com/in/aadityabhilegaonkar/">LinkedIn</a>.
</p>
