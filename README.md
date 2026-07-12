<div align="center">

# 🏗️ Fabric FP&A Control Tower

### Plataforma analítica end-to-end para FP&A construída no Microsoft Fabric

**Lakehouse · Medallion Architecture · PySpark · Delta Lake · Data Pipelines**

<p>
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-107C10?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Fabric"/>
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=for-the-badge&logo=delta&logoColor=white" alt="Delta Lake"/>
</p>
<p>
  <img src="https://img.shields.io/badge/OneLake-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="OneLake"/>
  <img src="https://img.shields.io/badge/Lakehouse-2E77BC?style=for-the-badge&logo=databricks&logoColor=white" alt="Lakehouse"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

<p>
  <a href="#-arquitetura-da-solução">Arquitetura</a> ·
  <a href="#-medallion-architecture">Camadas</a> ·
  <a href="#%EF%B8%8F-orquestração--data-pipeline">Pipeline</a> ·
  <a href="#-como-reproduzir">Como Reproduzir</a> ·
  <a href="#-decisões-de-engenharia">Decisões de Engenharia</a>
</p>

</div>

---

## 📌 Visão Geral

O **Fabric FP&A Control Tower** simula o cenário real de um time de **FP&A (Financial Planning & Analysis)** que precisa consolidar dados de **vendas, orçamento e despesas operacionais (OPEX)** — hoje espalhados em arquivos CSV — em uma plataforma analítica única, governada e auditável.

A solução ingere os arquivos brutos em um **Lakehouse no OneLake**, promove os dados por camadas progressivas de qualidade (**Bronze → Silver → Gold**) com **PySpark** e **Delta Lake**, e entrega tabelas analíticas prontas para consumo em modelo semântico e Power BI — tudo orquestrado por um **Data Pipeline** com dependências de sucesso entre as etapas.

> [!NOTE]
> Os dados são **100% sintéticos**, cobrindo **janeiro/2025 a junho/2026**. As vendas foram propositalmente divididas em **18 arquivos mensais** para viabilizar a demonstração de cargas incrementais.

| | |
|---|---|
| 🎯 **Problema de negócio** | Dados financeiros fragmentados, sem rastreabilidade nem visão unificada de realizado vs. orçado |
| 🏗️ **Solução** | Lakehouse com Medallion Architecture no Microsoft Fabric, com qualidade validada em cada camada |
| 📦 **Entregável** | Tabelas Delta `bronze_sales` → `silver_sales` → `gold_sales_summary`, orquestradas de ponta a ponta |
| 👥 **Consumidores-alvo** | Analistas de FP&A, modelos semânticos e dashboards Power BI |

## 📑 Sumário

- [🎯 Objetivo](#-objetivo)
- [🏛️ Arquitetura da Solução](#%EF%B8%8F-arquitetura-da-solução)
- [🧰 Stack Tecnológica](#-stack-tecnológica)
- [🧱 Medallion Architecture](#-medallion-architecture)
- [⚙️ Orquestração — Data Pipeline](#%EF%B8%8F-orquestração--data-pipeline)
- [🗂️ Estrutura do Repositório](#%EF%B8%8F-estrutura-do-repositório)
- [📊 Modelo de Dados](#-modelo-de-dados)
- [🚀 Como Reproduzir](#-como-reproduzir)
- [🧠 Decisões de Engenharia](#-decisões-de-engenharia)
- [📚 Principais Aprendizados](#-principais-aprendizados)
- [🗺️ Melhorias Futuras](#%EF%B8%8F-melhorias-futuras)
- [✅ Conclusão](#-conclusão)

## 🎯 Objetivo

Demonstrar, com um caso de uso realista de FP&A, competências práticas de **Engenharia de Dados** e **Analytics Engineering** no ecossistema Microsoft Fabric:

- Modelagem de um **Lakehouse** com Medallion Architecture e responsabilidades claras por camada;
- Ingestão **parametrizada e reutilizável** com PySpark (um único notebook atende N entidades);
- Persistência em **Delta Lake** — transações ACID, schema enforcement e time travel;
- **Qualidade de dados como cidadã de primeira classe**: validações de nulos, duplicidade de chave e reconciliação de contagens em todas as camadas;
- **Rastreabilidade de ponta a ponta** via metadados técnicos (ID de execução, hash de registro, arquivo de origem);
- **Orquestração** com Data Pipelines e dependências de sucesso entre atividades.

## 🏛️ Arquitetura da Solução

```mermaid
graph LR
    subgraph SRC["📄 Fontes (CSV)"]
        S1["sales_YYYY_MM.csv<br/>18 arquivos mensais"]
        S2["fact_*_budget.csv<br/>orçamento"]
        S3["fact_opex_actual.csv<br/>OPEX realizado"]
        S4["dim_*.csv<br/>dimensões"]
    end

    subgraph FABRIC["☁️ Microsoft Fabric · OneLake · lh_fpa_control_tower"]
        LZ["📥 Landing Zone<br/><i>Files/landing/</i>"]
        BZ["🥉 Bronze<br/><i>bronze_sales</i><br/>bruto + auditoria"]
        SV["🥈 Silver<br/><i>silver_sales</i><br/>limpo + enriquecido"]
        GD["🥇 Gold<br/><i>gold_sales_summary</i><br/>KPIs agregados"]
    end

    subgraph BI["📊 Consumo"]
        SE["SQL Endpoint"]
        PBI["Modelo Semântico<br/>+ Power BI"]
    end

    S1 & S2 & S3 & S4 --> LZ
    LZ -->|"nb_01_bronze_ingestion"| BZ
    BZ -->|"nb_02_silver_transform"| SV
    SV -->|"nb_03_gold_transform"| GD
    GD --> SE & PBI

    PL["⚙️ Data Pipeline · pl_ingestao_bronze"] -.orquestra.-> BZ & SV & GD
```

Todos os artefatos vivem em um workspace do Fabric: o Lakehouse `lh_fpa_control_tower` (com SQL Endpoint provisionado automaticamente), os três notebooks PySpark e o pipeline de orquestração:

<div align="center">
  <img src="images/visao_geral.png" alt="Workspace do Microsoft Fabric com Lakehouse, SQL Endpoint, notebooks e pipeline" width="900"/>
  <br/><sub><i>Workspace do projeto no Fabric: Lakehouse + SQL Endpoint, notebooks das três camadas e o pipeline de orquestração — com execução bem-sucedida das três atividades.</i></sub>
</div>

## 🧰 Stack Tecnológica

| Tecnologia | Papel na solução |
|---|---|
| **Microsoft Fabric** | Plataforma SaaS unificada: workspace, computação Spark, orquestração e consumo analítico em um só lugar |
| **OneLake** | Storage único e hierárquico (`Files/` para landing, `Tables/` para Delta) — sem gerenciamento de infraestrutura |
| **Lakehouse** | Item central do projeto: combina data lake (arquivos) e warehouse (tabelas Delta consultáveis via SQL) |
| **PySpark** | Engine de processamento distribuído usada em toda a lógica de ingestão, validação e transformação |
| **Delta Lake** | Formato de armazenamento das três camadas: transações ACID, schema enforcement e evolução de schema |
| **Data Pipelines** | Orquestração das atividades de notebook com encadeamento condicional (*on success*) |

## 🧱 Medallion Architecture

Cada camada tem um **contrato explícito** — o que entra, o que sai e o que é garantido:

| | 🥉 Bronze | 🥈 Silver | 🥇 Gold |
|---|---|---|---|
| **Notebook** | [`nb_01_bronze_ingestion`](notebooks/nb_01_bronze_ingestion.ipynb) | [`nb_02_silver_transform`](notebooks/nb_02_silver_transform.ipynb) | [`nb_03_gold_transform`](notebooks/nb_03_gold_transform.ipynb) |
| **Entrada** | CSVs da Landing Zone | `bronze_sales` | `silver_sales` |
| **Saída** | `bronze_sales` (Delta) | `silver_sales` (Delta) | `gold_sales_summary` (Delta) |
| **Fidelidade** | Dado bruto preservado, byte a byte | Regras de negócio aplicadas | Agregado analítico |
| **Qualidade** | Medida e registrada, **nunca corrigida** | Registros inválidos removidos | Reconciliada com a Silver |
| **Grão** | 1 linha por item de nota fiscal | 1 linha por item de nota fiscal válido | Ano × mês × trimestre |
| **Consumidor** | Engenharia (reprocessos, auditoria) | Analistas e cientistas de dados | Modelo semântico / Power BI |

### 🥉 Bronze — Ingestão bruta e auditável

O notebook de Bronze é **parametrizado** (entidade, caminho de origem, tabela destino, chave primária e modo de escrita concentrados em uma única célula), o que permite ao pipeline reutilizá-lo para qualquer entidade sem duplicação de código. O fluxo interno:

1. **Validação da Landing Zone** — verifica acessibilidade e lista os arquivos antes de processar;
2. **Leitura consolidada** — todos os CSVs do caminho parametrizado em um único DataFrame Spark;
3. **Gates de qualidade (não bloqueantes)** — inspeção de schema, contagem de nulos por coluna e verificação de duplicidade/nulidade da chave primária. Os resultados são registrados como *evidência*, sem alterar o dado bruto;
4. **Enriquecimento técnico** — colunas de auditoria: timestamp da carga, arquivo de origem, entidade, sistema de origem, **ID da execução** e **hash do registro**;
5. **Escrita Delta + reconciliação** — grava `bronze_sales` e relê a tabela para confirmar que `linhas de origem == linhas persistidas`;
6. **Resumo estruturado da execução** — DataFrame final com contagens, chaves nulas/duplicadas, modo de escrita e status (`SUCCESS`), pronto para alimentar uma malha de observabilidade.

### 🥈 Silver — Dados limpos e prontos para análise

- Leitura direta da tabela Delta Bronze;
- **Remoção de pedidos cancelados** — apenas vendas válidas seguem adiante;
- **Colunas de calendário** (ano, mês, trimestre) para análises temporais no Power BI;
- **Indicadores financeiros** de FP&A, como margem bruta %;
- **Classificação da receita** por faixa de faturamento;
- Escrita Delta de `silver_sales` com validação final de contagens.

### 🥇 Gold — Camada analítica de consumo

- Agregação por **ano × mês × trimestre**;
- Consolidação dos KPIs centrais de FP&A: **receita líquida, COGS, lucro bruto, margem bruta % e volume**;
- Escrita de `gold_sales_summary` com `overwriteSchema` habilitado — a Gold pode evoluir de forma independente sem quebrar reexecuções.

As três tabelas Delta ficam disponíveis em `Tables/` no Lakehouse, imediatamente consultáveis via SQL Endpoint:

<div align="center">
  <img src="images/lake_house.png" alt="Lakehouse com as tabelas bronze_sales, silver_sales e gold_sales_summary" width="900"/>
  <br/><sub><i>Lakehouse <code>lh_fpa_control_tower</code>: as três tabelas Delta da Medallion Architecture e o preview de <code>bronze_sales</code> (18 colunas, incluindo as de auditoria técnica).</i></sub>
</div>

## ⚙️ Orquestração — Data Pipeline

O pipeline `pl_ingestao_bronze` encadeia os três notebooks com **dependência de sucesso** (*on success*): uma camada downstream jamais processa dados de uma etapa que falhou.

```mermaid
graph LR
    A["📓 nb_01_bronze_ingestion"] -->|"✔ on success"| B["📓 nb_02_silver_transform"]
    B -->|"✔ on success"| C["📓 nb_03_gold_transform"]

    style A fill:#8C6239,color:#fff
    style B fill:#8A8A8A,color:#fff
    style C fill:#B8860B,color:#fff
```

**Resultado da execução completa** (validada sem erros e concluída com status *Bem-sucedido*):

| # | Atividade | Status | Duração |
|---|---|---|---|
| 1 | `nb_01_bronze_ingestion` | ✅ Bem-sucedido | 1m 13s |
| 2 | `nb_02_silver_transform` | ✅ Bem-sucedido | 1m 36s |
| 3 | `nb_03_gold_transform` | ✅ Bem-sucedido | 1m 06s |
| | **Pipeline completo** | ✅ **Bem-sucedido** | **~4 min** |

<div align="center">
  <img src="images/sucesso_import.png" alt="Execução do pipeline com as três atividades bem-sucedidas" width="900"/>
  <br/><sub><i>Execução do pipeline no Fabric: as três atividades encadeadas concluídas com sucesso, com ID de execução e durações registradas.</i></sub>
</div>

> [!TIP]
> A escrita em modo `overwrite` nas três camadas torna o pipeline **idempotente**: qualquer reexecução parte do mesmo estado e produz o mesmo resultado — sem duplicação de dados.

## 🗂️ Estrutura do Repositório

```
fabric-fpa-control-tower/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── notebooks/                          # Notebooks PySpark (exportados do Fabric)
│   ├── nb_01_bronze_ingestion.ipynb    #   Landing Zone → Bronze (Delta + auditoria)
│   ├── nb_02_silver_transform.ipynb    #   Bronze → Silver (limpeza + enriquecimento)
│   └── nb_03_gold_transform.ipynb      #   Silver → Gold (KPIs agregados)
│
├── data/                               # Dados sintéticos (espelham a Landing Zone)
│   ├── sales/                          #   18 arquivos mensais (2025-01 a 2026-06)
│   ├── budget/                         #   Orçamento de vendas e de OPEX
│   ├── opex/                           #   Despesas operacionais realizadas
│   └── master_data/                    #   dim_customer · dim_product · dim_cost_center · dim_account
│
├── images/                             # Evidências de execução no Fabric
│
└── docs/
    ├── dicionario_de_dados.md          # Dicionário de dados completo
    └── dicionario_de_dados.csv         # Versão tabular do dicionário
```

## 📊 Modelo de Dados

A entidade principal (`sales`) tem grão de **item de nota fiscal** e carrega as métricas financeiras completas — receita bruta/líquida, descontos, COGS e lucro bruto — além de chaves para as dimensões de cliente e produto:

| Grupo | Colunas (amostra) |
|---|---|
| 🔑 Identificação | `invoice_id` (PK) · `invoice_date` · `customer_id` · `product_id` |
| 💰 Métricas financeiras | `quantity` · `unit_price` · `gross_revenue` · `discount_amount` · `net_revenue` · `unit_cost` · `cogs` · `gross_profit` |
| 🏷️ Contexto | `currency` · `sales_order_status` · `source_system` · `ingestion_date` |
| 🧾 Auditoria (adicionadas na Bronze) | timestamp de carga · arquivo de origem · entidade · ID de execução · hash do registro |

O dataset completo inclui ainda **orçamento** (vendas e OPEX), **OPEX realizado** e **4 dimensões** — suportando análises de realizado vs. orçado, margem, OPEX por centro de custo e EBITDA gerencial.

> [!IMPORTANT]
> O dicionário de dados completo — grão, finalidade e schema de cada arquivo — está em [`docs/dicionario_de_dados.md`](docs/dicionario_de_dados.md).

## 🚀 Como Reproduzir

**Pré-requisito:** acesso a um workspace do Microsoft Fabric (trial ou capacidade dedicada).

| Passo | Ação |
|---|---|
| 1️⃣ | Crie um **Lakehouse** no workspace (ex.: `lh_fpa_control_tower`) |
| 2️⃣ | Em `Files/`, crie `landing/` com as subpastas `sales/`, `budget/`, `opex/` e `master_data/`, e faça upload dos CSVs de [`data/`](data/) para as pastas correspondentes |
| 3️⃣ | Importe os notebooks de [`notebooks/`](notebooks/) e vincule-os ao Lakehouse |
| 4️⃣ | Crie um **Data Pipeline** com três atividades de notebook encadeadas por dependência de sucesso (ou execute manualmente na ordem `nb_01` → `nb_02` → `nb_03`) |
| 5️⃣ | Valide: as tabelas `bronze_sales`, `silver_sales` e `gold_sales_summary` estarão em `Tables/`, consultáveis via SQL Endpoint ou consumíveis no Power BI |

## 🧠 Decisões de Engenharia

Decisões deliberadas de design — e o racional por trás de cada uma:

| Decisão | Racional |
|---|---|
| **Notebook de ingestão parametrizado** | Parâmetros (entidade, caminho, tabela, PK) concentrados em uma célula permitem que o pipeline injete valores e reutilize o mesmo código para N entidades — ingestão escala sem duplicação |
| **Qualidade mede, não corrige, na Bronze** | Nulos e duplicidades são registrados como evidência, mas o dado bruto é preservado intacto. Correção é responsabilidade da Silver — isso mantém a Bronze reprocessável e auditável |
| **Hash de registro + ID de execução** | Habilitam detecção de mudanças, deduplicação futura e rastreio de qualquer linha até a execução exata que a carregou |
| **Reconciliação de contagens em toda escrita** | Cada notebook confirma `origem == destino` após persistir — falhas silenciosas de escrita são detectadas na hora |
| **`overwrite` idempotente nesta versão** | Simplicidade operacional primeiro: reexecuções são seguras por construção. Carga incremental (merge/append) está no roadmap com o dado mensal já preparado para isso |
| **Resumo estruturado de execução** | Cada notebook emite um DataFrame de telemetria (contagens, status, modo de escrita) — fundação para observabilidade e alertas |

## 📚 Principais Aprendizados

- **Parametrização é o que separa script de plataforma** — um notebook genérico de ingestão é a base para escalar para dezenas de entidades;
- **Rastreabilidade barata evita debugging caro** — metadados técnicos adicionados na ingestão custam segundos e economizam horas de investigação;
- **Delta Lake no Fabric remove o "plumbing"** — ACID, schema enforcement e disponibilidade imediata via SQL Endpoint, sem infraestrutura para gerenciar;
- **Contratos por camada disciplinam a arquitetura** — saber exatamente o que cada camada garante (e o que não garante) elimina ambiguidade sobre onde cada regra de negócio pertence;
- **Orquestração com dependências de sucesso** é a diferença entre um conjunto de notebooks e um processo de dados confiável.

## 🗺️ Melhorias Futuras

- [ ] **Schema explícito** na leitura dos CSVs (substituindo a inferência) para previsibilidade total;
- [ ] **Carga incremental** na Bronze (merge/append por arquivo mensal) — o particionamento mensal do dado já foi desenhado para isso;
- [ ] Ingestão das demais entidades (budget, OPEX, dimensões) reutilizando o notebook parametrizado;
- [ ] **Gold em esquema estrela**: fatos + dimensões conformadas e análise de realizado vs. orçado (variação de preço, volume e mix);
- [ ] **Framework de Data Quality** com regras declarativas e quarentena de registros rejeitados;
- [ ] **Modelo semântico + dashboard Power BI** sobre a Gold (EBITDA gerencial, margem por categoria/região);
- [ ] **Agendamento** do pipeline e alertas de falha;
- [ ] **CI/CD** com a integração Git nativa do Fabric (deployment pipelines).

## ✅ Conclusão

Este projeto percorre o ciclo completo de uma solução de dados moderna no Microsoft Fabric: da ingestão de arquivos brutos à camada analítica de consumo, com **qualidade validada em cada etapa**, **rastreabilidade de ponta a ponta** e **orquestração automatizada com execução comprovada**. A arquitetura é simples de operar, idempotente por construção e desenhada para evoluir — exatamente o que se espera de uma fundação de dados para FP&A.

---

<div align="center">

## 👤 Autor

**Kaique Roberto Machado Souza**

📧 kaiquerobertosouza@gmail.com

<sub>Distribuído sob a licença MIT — veja <a href="LICENSE">LICENSE</a>.</sub>

</div>
