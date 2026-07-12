# 🏗️ Fabric FP&A Control Tower

> Solução end-to-end de dados para **FP&A (Financial Planning & Analysis)** construída no **Microsoft Fabric**, utilizando arquitetura **Lakehouse** com **Medallion Architecture** (Bronze → Silver → Gold), **PySpark** e **Delta Lake**, orquestrada por **Data Pipelines**.

<p align="left">
  <img src="https://img.shields.io/badge/Microsoft%20Fabric-107C10?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Fabric"/>
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?style=for-the-badge&logo=delta&logoColor=white" alt="Delta Lake"/>
  <img src="https://img.shields.io/badge/OneLake-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="OneLake"/>
  <img src="https://img.shields.io/badge/Lakehouse-2E77BC?style=for-the-badge&logo=databricks&logoColor=white" alt="Lakehouse"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

---

## 📋 Sobre o Projeto

O **Fabric FP&A Control Tower** simula o cenário real de um time de FP&A que precisa consolidar dados de **vendas, orçamento e despesas operacionais (OPEX)** em uma plataforma analítica única, confiável e auditável.

Arquivos CSV brutos (extraídos de sistemas transacionais fictícios) são ingeridos em um **Lakehouse no OneLake**, passam por camadas progressivas de qualidade e enriquecimento (**Bronze → Silver → Gold**) e resultam em tabelas analíticas prontas para consumo em modelos semânticos e dashboards de Power BI.

> 💡 Os dados são **100% sintéticos**, cobrindo o período de **janeiro/2025 a junho/2026**, e as vendas foram divididas em arquivos mensais justamente para demonstrar cenários de **carga incremental**.

## 🎯 Objetivo

Demonstrar, na prática, competências de **Engenharia de Dados** e **Analytics Engineering** no ecossistema Microsoft Fabric:

- Modelagem de um **Lakehouse** com Medallion Architecture;
- Ingestão parametrizada e auditável com **PySpark**;
- Persistência em **Delta Lake** (transações ACID, schema enforcement);
- Validações de qualidade de dados em cada camada;
- Orquestração com **Data Pipelines** (execução sequencial com dependências de sucesso);
- Preparação de indicadores financeiros (receita, margem bruta, COGS, realizado vs. orçado) para consumo analítico.

## 🏛️ Arquitetura

```mermaid
graph TD
    A["📄 CSV Files<br/>(vendas, budget, OPEX, dimensões)"] --> B["📥 Landing Zone<br/>OneLake · Files/landing"]
    B --> C["🥉 Bronze Layer<br/>Delta · dados brutos + metadados técnicos"]
    C --> D["🥈 Silver Layer<br/>Delta · dados limpos e enriquecidos"]
    D --> E["🥇 Gold Layer<br/>Delta · KPIs agregados para FP&A"]
    E --> F["📊 Analytics<br/>Modelo Semântico · Power BI"]

    P["⚙️ Data Pipeline<br/>Orquestração"] -.-> C
    P -.-> D
    P -.-> E
```

**Fluxo implementado:**

```
CSV Files → Landing Zone → Bronze Layer → Silver Layer → Gold Layer → Analytics
```

## 🧱 Medallion Architecture

A Medallion Architecture organiza o Lakehouse em camadas progressivas de qualidade, onde cada camada tem responsabilidade única e bem definida:

### 🥉 Bronze — Ingestão bruta e auditável

Notebook: [`nb_01_bronze_ingestion.ipynb`](notebooks/nb_01_bronze_ingestion.ipynb)

- Leitura parametrizada dos CSVs da Landing Zone (entidade, caminho, tabela destino e chave primária são parâmetros — o mesmo notebook serve para qualquer entidade);
- Validação da Landing Zone e das colunas obrigatórias antes do processamento;
- Checagens de qualidade **sem alterar os dados**: contagem de nulos por coluna e verificação de duplicidade da chave primária;
- **Enriquecimento técnico** para auditoria e rastreabilidade: timestamp da carga, arquivo de origem, entidade, sistema de origem, ID da execução e hash do registro;
- Gravação como tabela **Delta** (`bronze_sales`) com validação pós-escrita (contagem origem vs. destino);
- Resumo estruturado da execução (`execution_summary`) ao final.

### 🥈 Silver — Dados limpos e prontos para análise

Notebook: [`nb_02_silver_transform.ipynb`](notebooks/nb_02_silver_transform.ipynb)

- Leitura da tabela Delta Bronze;
- Remoção de registros inválidos (pedidos cancelados);
- Criação de **colunas de calendário** (ano, mês, trimestre) para análises temporais;
- Cálculo de **indicadores financeiros** utilizados pelo time de FP&A (ex.: margem bruta %);
- Classificação da receita por faixa de faturamento;
- Gravação como tabela **Delta** (`silver_sales`) com validação final.

### 🥇 Gold — Camada analítica de consumo

Notebook: [`nb_03_gold_transform.ipynb`](notebooks/nb_03_gold_transform.ipynb)

- Leitura da camada Silver;
- Agregação por ano, mês e trimestre;
- Consolidação dos principais KPIs de FP&A: **receita líquida, COGS, lucro bruto, margem bruta % e volume**;
- Gravação da tabela analítica **Delta** (`gold_sales_summary`), pronta para o modelo semântico e o Power BI.

## ⚙️ Data Pipeline

A orquestração é feita por um **Data Pipeline do Microsoft Fabric** que encadeia os três notebooks com **dependências de sucesso** (*on success*): cada etapa só executa se a anterior for concluída sem erros.

```
nb_01_bronze_ingestion ──✔──▶ nb_02_silver_transform ──✔──▶ nb_03_gold_transform
```

Características da execução:

- ✅ Pipeline **validado** sem erros na ferramenta de validação do Fabric;
- ✅ Execução completa **bem-sucedida** das três atividades em sequência;
- 🔁 Suporte a reexecução idempotente (escrita em modo `overwrite` nas tabelas Delta);
- 📝 Cada notebook produz um resumo de execução para auditoria (linhas lidas vs. gravadas, status, modo de escrita).

## 📁 Estrutura do Projeto

```
fabric-fpa-control-tower/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── notebooks/                          # Notebooks PySpark (exportados do Fabric)
│   ├── nb_01_bronze_ingestion.ipynb    # Landing Zone → Bronze (Delta)
│   ├── nb_02_silver_transform.ipynb    # Bronze → Silver (limpeza + enriquecimento)
│   └── nb_03_gold_transform.ipynb      # Silver → Gold (KPIs agregados)
│
├── data/                               # Dados sintéticos (espelham a Landing Zone)
│   ├── sales/                          # 18 arquivos mensais de vendas (2025-01 a 2026-06)
│   ├── budget/                         # Orçamento de vendas e de OPEX
│   ├── opex/                           # Despesas operacionais realizadas
│   └── master_data/                    # Dimensões: cliente, produto, centro de custo, conta
│
├── images/                             # Evidências de execução (prints do Fabric)
│
└── docs/
    ├── dicionario_de_dados.md          # Dicionário de dados completo
    └── dicionario_de_dados.csv         # Versão tabular do dicionário
```

## 🚀 Como Executar

Pré-requisito: acesso a um workspace do **Microsoft Fabric** (trial ou capacidade dedicada).

1. **Crie um Lakehouse** no seu workspace (ex.: `lh_fpa_control_tower`);
2. **Monte a Landing Zone**: em `Files/`, crie a pasta `landing/` com as subpastas `sales/`, `budget/`, `opex/` e `master_data/`, e faça upload dos CSVs de [`data/`](data/) para as pastas correspondentes;
3. **Importe os notebooks** de [`notebooks/`](notebooks/) para o workspace e vincule-os ao Lakehouse criado;
4. **Execute em ordem** — `nb_01` → `nb_02` → `nb_03` — ou crie um **Data Pipeline** com três atividades de notebook encadeadas por dependência de sucesso;
5. **Valide o resultado**: as tabelas `bronze_sales`, `silver_sales` e `gold_sales_summary` estarão disponíveis em `Tables/` no Lakehouse, prontas para consulta via SQL Endpoint ou consumo no Power BI.

## 📚 Principais Aprendizados

- **Parametrização de notebooks**: concentrar parâmetros em uma célula única permite que o pipeline reutilize o mesmo notebook para diferentes entidades — base para escalar a ingestão sem duplicar código;
- **Qualidade como evidência, não como bloqueio**: na Bronze, as validações (nulos, duplicidades) são registradas mas não alteram os dados — a correção pertence à Silver, preservando a rastreabilidade do dado bruto;
- **Metadados técnicos importam**: colunas de auditoria (execução, origem, hash) tornam o debugging e a auditoria drasticamente mais simples;
- **Delta Lake no Fabric**: transações ACID, `overwriteSchema` e integração nativa com SQL Endpoint e modelos semânticos eliminam boa parte do trabalho de "plumbing";
- **Orquestração com dependências**: encadear notebooks com condição de sucesso garante que camadas downstream nunca processem dados de uma etapa que falhou.

## 🔮 Melhorias Futuras

- [ ] **Schema explícito** na leitura dos CSVs (hoje o schema é inferido) para maior previsibilidade;
- [ ] **Carga incremental** real na Bronze (merge/append por arquivo mensal) em vez de `overwrite`;
- [ ] Ingestão das demais entidades (budget, OPEX e dimensões) reutilizando o notebook parametrizado da Bronze;
- [ ] Camada Gold estrela: fatos + dimensões conformadas e análise **realizado vs. orçado** (variação de preço, volume e mix);
- [ ] **Data Quality framework** com regras declarativas e quarentena de registros rejeitados;
- [ ] **Modelo semântico + dashboard Power BI** consumindo a Gold (EBITDA gerencial, margem por categoria/região);
- [ ] Agendamento do pipeline e alertas de falha;
- [ ] CI/CD com integração Git do Fabric (deployment pipelines).

## ✅ Conclusão

Este projeto demonstra o ciclo completo de uma solução de dados moderna no Microsoft Fabric: da ingestão de arquivos brutos à camada analítica de consumo, com qualidade validada em cada etapa, rastreabilidade de ponta a ponta e orquestração automatizada. A arquitetura é simples de operar, barata de manter e preparada para evoluir — exatamente o que se espera de uma fundação de dados para FP&A.

---

## 👤 Autor

**Kaique Roberto Machado Souza**

📧 kaiquerobertosouza@gmail.com

---

📝 Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE) para mais informações.
