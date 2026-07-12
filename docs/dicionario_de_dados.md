# 📖 Dicionário de Dados — Fabric FP&A Control Tower

Dados **100% sintéticos**, gerados para fins de portfólio, cobrindo o período de **janeiro/2025 a junho/2026**. As vendas foram divididas em arquivos mensais para permitir demonstrar cenários de **carga incremental**.

## Visão geral dos arquivos

| Pasta / Arquivo | Grão | Finalidade |
|---|---|---|
| `sales/sales_YYYY_MM.csv` | Uma linha por item de nota fiscal | Receita realizada, volume, preço, descontos, COGS e margem |
| `budget/fact_sales_budget.csv` | Mês e categoria | Budget de receita, volume, COGS e margem |
| `budget/fact_opex_budget.csv` | Mês, centro de custo e conta | Budget de despesas operacionais |
| `opex/fact_opex_actual.csv` | Mês, centro de custo e conta | Despesas operacionais realizadas |
| `master_data/dim_customer.csv` | Cliente | Segmento, canal, região e estado |
| `master_data/dim_product.csv` | Produto | Categoria, subcategoria, preço e custo padrão |
| `master_data/dim_cost_center.csv` | Centro de custo | Departamento e gestor |
| `master_data/dim_account.csv` | Conta contábil | Descrição e grupo da conta |

> A versão tabular (CSV) deste dicionário está em [`dicionario_de_dados.csv`](dicionario_de_dados.csv).

## Schema — `sales_YYYY_MM.csv`

Entidade principal do projeto (ingerida na tabela `bronze_sales`).

| Coluna | Tipo | Descrição |
|---|---|---|
| `invoice_id` | string | Identificador da nota fiscal (chave primária) |
| `invoice_date` | date | Data de emissão da nota |
| `customer_id` | string | Chave para `dim_customer` |
| `product_id` | string | Chave para `dim_product` |
| `quantity` | integer | Quantidade vendida |
| `unit_price` | double | Preço unitário |
| `gross_revenue` | double | Receita bruta |
| `discount_amount` | double | Valor de desconto concedido |
| `net_revenue` | double | Receita líquida |
| `unit_cost` | double | Custo unitário |
| `cogs` | double | Custo dos produtos vendidos |
| `gross_profit` | double | Lucro bruto |
| `currency` | string | Moeda da transação |
| `sales_order_status` | string | Status do pedido (usado na Silver para filtrar cancelados) |
| `source_system` | string | Sistema de origem |
| `ingestion_date` | date | Data de referência da ingestão |

## Tabelas geradas no Lakehouse

| Tabela | Camada | Origem | Conteúdo |
|---|---|---|---|
| `bronze_sales` | 🥉 Bronze | `Files/landing/sales/` | Dados brutos + colunas de auditoria (timestamp de carga, arquivo de origem, entidade, sistema de origem, ID de execução, hash do registro) |
| `silver_sales` | 🥈 Silver | `bronze_sales` | Vendas válidas (sem cancelados), colunas de calendário, margem bruta % e faixa de faturamento |
| `gold_sales_summary` | 🥇 Gold | `silver_sales` | KPIs agregados por ano/mês/trimestre: receita líquida, COGS, lucro bruto, margem bruta % e volume |

## Casos de análise suportados

- Receita, volume, preço e mix;
- Margem bruta;
- Realizado versus orçamento (actual vs. budget);
- OPEX por centro de custo e conta;
- EBITDA gerencial;
- Anomalias e drivers de variação.
