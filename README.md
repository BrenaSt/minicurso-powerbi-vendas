# 🛒 Pipeline de Dados — Varejo

Projeto de construção de um pipeline de dados completo para uma empresa varejista, utilizando Python, PostgreSQL e Power BI, seguindo a arquitetura de Data Warehouse em camadas **Bronze → Silver → Gold**.

---

## 📁 Estrutura do Projeto

```
pipeline-varejo/
│
├── dados/
│   ├── clientes.csv
│   ├── produtos.csv
│   ├── lojas.csv
│   ├── vendas.csv
│   ├── itens_venda.csv
│   └── pagamentos.csv
│
├── notebooks/
│   └── pipeline.ipynb        # Pipeline completo em Python
│
├── relatorio/
│   └── relatorio_vendas.pbix # Relatório Power BI
│
└── README.md
```

---

## 🛠️ Tecnologias Utilizadas

| Ferramenta | Versão | Finalidade |
|---|---|---|
| Python | 3.x | Leitura, tratamento e carga dos dados |
| pandas | 2.x | Manipulação e transformação dos dados |
| SQLAlchemy | 2.x | Conexão Python → PostgreSQL |
| PostgreSQL | 16.x | Armazenamento das camadas Bronze, Silver e Gold |
| pgAdmin | 4.x | Interface gráfica do PostgreSQL |
| Power BI Desktop | Atual | Visualização e relatório final |

---

## 🏗️ Arquitetura do Pipeline

```
CSVs (dados brutos)
      │
      ▼
 [ Python / pandas ]
      │
      ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   BRONZE    │────▶│   SILVER    │────▶│    GOLD     │
│ Dados brutos│     │Dados tratados│    │ Modelo DW   │
└─────────────┘     └─────────────┘     └─────────────┘
                                               │
                                               ▼
                                         [ Power BI ]
                                       Relatório de Vendas
```

---

## 📂 Camada Bronze

Recebe os dados **diretamente dos arquivos CSV**, sem transformações. O objetivo é preservar os dados originais como fonte de verdade.

**Tabelas criadas:**

| Tabela | Descrição | Linhas |
|---|---|---|
| `bronze.clientes` | Cadastro de clientes | 200 |
| `bronze.produtos` | Cadastro de produtos | 80 |
| `bronze.lojas` | Cadastro de lojas | 10 |
| `bronze.vendas` | Cabeçalho das vendas | 1.000 |
| `bronze.itens_venda` | Itens de cada venda | 2.975 |
| `bronze.pagamentos` | Pagamentos realizados | 1.000 |

**Como foi feito:**
```python
df = pd.read_csv("clientes.csv", sep=";")
df.to_sql("clientes", engine, schema="bronze", if_exists="replace", index=False)
```

---

## 🧹 Camada Silver

Camada de **tratamento e padronização** dos dados. Antes dos tratamentos, foi realizada uma análise exploratória completa em cada tabela, verificando tipos de dados, nulos, duplicatas, valores únicos e inconsistências de escrita.

**Análise exploratória realizada:**
- Shape, tipos e nulos por coluna
- Contagem de duplicatas
- Valores únicos por coluna de texto (para detectar inconsistências de escrita)
- Estatísticas descritivas das colunas numéricas
- Verificação de integridade referencial entre as tabelas

**Conclusões da análise:**
- Nenhuma duplicata encontrada em nenhuma tabela
- Nenhum valor nulo encontrado
- Nenhuma inconsistência de escrita detectada
- CPF/CNPJ lido como `int64` → tratado com `zfill(11)` para preservar zeros à esquerda
- Datas lidas como `str` → convertidas para `datetime`
- Acentos mantidos — dados em português correto

**Tratamentos aplicados:**

| Tratamento | Colunas afetadas |
|---|---|
| `str.strip().str.upper()` | Todos os campos de texto |
| `pd.to_datetime()` | `data_cadastro`, `data_venda` |
| `zfill(11)` | `cpf_cnpj` |
| `pd.to_numeric()` | Colunas numéricas dos itens |
| `.fillna(0)` | `desconto` (ausência de desconto = 0) |
| `.round(2)` | `valor_bruto`, `valor_liquido` |
| `drop_duplicates()` | Todas as tabelas |
| `dropna()` | Chaves primárias e campos obrigatórios |

**Regras de negócio aplicadas:**
```python
stg_itens["valor_bruto"]   = (stg_itens["quantidade"] * stg_itens["valor_unitario"]).round(2)
stg_itens["valor_liquido"] = (stg_itens["valor_bruto"] - stg_itens["desconto"]).round(2)
```

**Tabelas criadas:**

| Tabela | Linhas | Colunas |
|---|---|---|
| `silver.stg_clientes` | 200 | 8 |
| `silver.stg_produtos` | 80 | 5 |
| `silver.stg_lojas` | 10 | 5 |
| `silver.stg_vendas` | 1.000 | 8 |
| `silver.stg_itens_venda` | 2.975 | 8 |
| `silver.stg_pagamentos` | 1.000 | 4 |

---

## 🥇 Camada Gold — Modelo Dimensional (Star Schema)

Camada de **consumo analítico**, estruturada no modelo Star Schema com dimensões e tabela fato. Os dados foram preparados em Python com merges encadeados, sem uso de SQL, para maior controle e legibilidade.

### Modelo dimensional

```
                    dim_cliente
                        │
          dim_data ──────┤
                        │
dim_forma_pagamento ── fato_vendas ── dim_produto
                        │
                    dim_loja
```

### Tabelas dimensão

**`gold.dim_cliente`** — 200 linhas
Contém todos os atributos descritivos do cliente: nome, CPF/CNPJ, cidade, UF, tipo e data de cadastro.

**`gold.dim_produto`** — 80 linhas
Contém nome do produto, categoria, preço de tabela e status.

**`gold.dim_loja`** — 10 linhas
Contém nome da loja, cidade, UF e tipo de loja.

**`gold.dim_forma_pagamento`** — 5 linhas
Contém os valores únicos de forma de pagamento com surrogate key sequencial.

**`gold.dim_data`** — 135 linhas
Gerada a partir das datas únicas de venda. Contém:

| Campo | Descrição |
|---|---|
| `sk_data` | Chave no formato `YYYYMMDD` (ex: 20260207) |
| `data_venda` | Data completa |
| `ano_venda` | Ano |
| `mes_venda` | Número do mês |
| `dia_venda` | Dia |
| `nome_mes` | Nome do mês por extenso |
| `trimestre` | Trimestre (1 a 4) |
| `dia_semana` | Nome do dia da semana |
| `fim_de_semana` | Boolean — True se sábado ou domingo |

### Tabela fato

**`gold.fato_vendas`** — 2.975 linhas

Granularidade: **um item de venda por linha** (cada produto dentro de cada venda).

| Coluna | Tipo | Descrição |
|---|---|---|
| `sk_venda` | int | Chave surrogate da fato |
| `id_venda` | int | ID original da venda |
| `seq_item` | int | Sequência do item na venda |
| `id_cliente` | int | Chave para dim_cliente |
| `id_produto` | int | Chave para dim_produto |
| `id_loja` | int | Chave para dim_loja |
| `sk_data` | int | Chave para dim_data |
| `forma_pagamento` | str | Chave para dim_forma_pagamento |
| `quantidade` | int | Quantidade vendida |
| `valor_unitario` | float | Valor unitário do produto |
| `valor_bruto` | float | quantidade × valor_unitario |
| `desconto` | float | Desconto aplicado |
| `valor_liquido` | float | valor_bruto − desconto |

---

## 📊 Relatório Power BI

Conectado diretamente ao PostgreSQL (schema `gold`), o relatório conta com:

**KPIs (Cartões):**
- Faturamento Total — `SUM(fato_vendas[valor_liquido])`
- Quantidade de Vendas — `DISTINCTCOUNT(fato_vendas[id_venda])`
- Ticket Médio — `DIVIDE([Faturamento Total], [Qtd Vendas])`
- Quantidade de Itens Vendidos — `SUM(fato_vendas[quantidade])`
- Desconto Total — `SUM(fato_vendas[desconto])`

**Gráficos:**
- Faturamento por mês (colunas) — com ordenação cronológica correta
- Faturamento por loja (barras horizontais)
- Faturamento por categoria de produto (barras horizontais)
- Faturamento por forma de pagamento (pizza com % e valor)

**Tabela:**
- Top 10 produtos por faturamento — filtrado via medida DAX de ranking

**Segmentações de dados (filtros interativos):**
- Ano da venda
- Loja
- Categoria do produto

---

## ▶️ Como reproduzir o projeto

**1. Pré-requisitos:**
- Python 3.x com as bibliotecas: `pandas`, `sqlalchemy`, `psycopg2-binary`
- PostgreSQL instalado localmente com banco `dw_varejo` criado
- Power BI Desktop instalado

**2. Criar os schemas no PostgreSQL:**
```sql
CREATE SCHEMA IF NOT EXISTS bronze;
CREATE SCHEMA IF NOT EXISTS silver;
CREATE SCHEMA IF NOT EXISTS gold;
```

**3. Executar o notebook:**

Abra `notebooks/pipeline.ipynb` no VSCode e execute as células em ordem:
1. Conexão com o banco
2. Carga Bronze
3. Análise exploratória
4. Tratamentos Silver
5. Carga Silver
6. Construção Gold (dimensões e fato)
7. Carga Gold

**4. Abrir o relatório:**

Abra `relatorio/relatorio_vendas.pbix` no Power BI Desktop. Caso peça credenciais, insira usuário `postgres` e sua senha local.

---

## 👩‍💻 Autora

Desenvolvido como entrega da Prova Prática de Estágio em Dados.
