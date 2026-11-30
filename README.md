# 🛒 Pipeline de Dados — Varejo

| Informações do minicurso | |
|---|---|
| **Disciplina** | Inteligência de Negócios (BI) · FAGEN |
| **Professor responsável** | José Eduardo |
| **Curso** | Gestão da Informação · Universidade Federal de Uberlândia (UFU) |
| **Alunos responsáveis** | Brena Stephany, Jessica Lara, Ana Luiza, Diego Xavier e Camila Gomes |

Material do minicurso de Power BI (disciplina de Inteligência de Negócio) — projeto de construção de um pipeline de dados completo para uma empresa varejista, utilizando Python e Power BI, seguindo a arquitetura em camadas **Bronze → Silver → Gold**. As camadas Bronze e Silver são gravadas em **CSV** e a Gold em **Parquet** (pasta `data/`), e o Power BI lê a camada Gold diretamente desses arquivos. Não é preciso instalar banco de dados.

---

## 📁 Estrutura do Projeto

As pastas seguem a **ordem do fluxo** do minicurso:

```
├── dados_brutos/        # Etapa 1 — CSVs de origem (clientes, produtos, lojas, vendas, itens_venda, pagamentos)
├── pipeline_python/     # Etapa 2 — pipeline.ipynb: Bronze → Silver → Gold, gravando Bronze e Silver em CSV e Gold em Parquet
├── data/                # Saída do pipeline — CSV em bronze/ e silver/, Parquet em gold/ (já incluída no repositório)
├── powerbi/             # Etapa 3 — Dashboard_Vendas_Varejo.pbix (lê data/gold) e fundo_dashboard_1920x1080.png (imagem de fundo da página)
├── documentacao/        # Materiais de apoio do minicurso
└── README.md
```

---

## 🛠️ Tecnologias Utilizadas

| Ferramenta | Versão | Finalidade |
|---|---|---|
| Python | 3.x | Leitura, tratamento e gravação dos dados |
| pandas | 2.x ou 3.x | Manipulação e transformação dos dados |
| pyarrow | Atual | Gravação dos arquivos Parquet da camada Gold |
| VSCode + extensões Python e Jupyter | Atual | Execução do notebook |
| Power BI Desktop | Atual | Modelagem, medidas DAX e dashboard (somente Windows) |

**Por que a Gold é Parquet (e Bronze/Silver são CSV)?** Bronze e Silver ficam em CSV porque são camadas de conferência: qualquer pessoa abre o arquivo no Excel ou no Bloco de Notas e vê o que cada etapa produziu. A Gold é a camada que o Power BI lê, e nela o Parquet leva vantagem: é um formato colunar e compacto, **guarda o tipo de cada coluna** (número, data, texto) e dispensa banco de dados. Resumo das vantagens e explicação completa na seção 3 do [guia](documentacao/GUIA_DETALHADO_DO_PROJETO.md).

---

## 🏗️ Arquitetura do Pipeline

```
CSVs (dados_brutos/)
      │
      ▼
 [ Python / pandas ]
      │
      ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│    BRONZE    │────▶│    SILVER    │────▶│     GOLD     │
│ data/bronze/ │     │ data/silver/ │     │  data/gold/  │
│ cópia fiel   │     │ dados tratados│    │ modelo estrela│
└──────────────┘     └──────────────┘     └──────────────┘
   (Bronze/Silver em .csv, Gold em .parquet)      │
                                                  ▼
                                            [ Power BI ]
                                          Relatório de Vendas
```

Cada camada lê **somente** a anterior: a Silver lê os arquivos da Bronze, e a Gold lê os da Silver. Assim cada etapa pode ser conferida abrindo os arquivos da pasta `data/`.

---

## 📂 Camada Bronze

Recebe os dados **diretamente dos arquivos CSV**, sem transformações, e os grava em CSV na pasta `data/bronze/`. O objetivo é preservar os dados originais como fonte de verdade.

**Arquivos criados em `data/bronze/`:**

| Arquivo | Descrição | Linhas |
|---|---|---|
| `clientes.csv` | Cadastro de clientes | 200 |
| `produtos.csv` | Cadastro de produtos | 80 |
| `lojas.csv` | Cadastro de lojas | 10 |
| `vendas.csv` | Cabeçalho das vendas | 1.000 |
| `itens_venda.csv` | Itens de cada venda | 2.975 |
| `pagamentos.csv` | Pagamentos realizados | 1.000 |

**Como foi feito:**
```python
df = pd.read_csv(DIR_DADOS / "clientes.csv", sep=";")
salvar_csv(df, DIR_BRONZE / "clientes.csv")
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
| `.round(2)` | `valor_unitario` e `desconto` (usados no cálculo de `valor_bruto` e `valor_liquido`) |
| `drop_duplicates()` | Todas as tabelas |
| `dropna()` | Chaves primárias e campos obrigatórios |

**Regras de negócio aplicadas:**
```python
stg_itens["valor_bruto"]   = (stg_itens["quantidade"] * stg_itens["valor_unitario"]).round(2)
stg_itens["valor_liquido"] = (stg_itens["valor_bruto"] - stg_itens["desconto"]).round(2)
```

**Arquivos criados em `data/silver/`:**

| Arquivo | Linhas | Colunas |
|---|---|---|
| `stg_clientes.csv` | 200 | 7 |
| `stg_produtos.csv` | 80 | 5 |
| `stg_lojas.csv` | 10 | 5 |
| `stg_vendas.csv` | 1.000 | 8 |
| `stg_itens_venda.csv` | 2.975 | 8 |
| `stg_pagamentos.csv` | 1.000 | 4 |

---

## 🥇 Camada Gold — Modelo Dimensional (Star Schema)

Camada de **consumo analítico**, estruturada no modelo Star Schema com dimensões e tabela fato. Os dados foram preparados em Python com merges encadeados, sem uso de SQL, para maior controle e legibilidade. Cada tabela é gravada em `data/gold/<nome>.parquet`.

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

**`dim_cliente`** — 200 linhas
Contém todos os atributos descritivos do cliente: nome, CPF/CNPJ, cidade, UF, tipo e data de cadastro.

**`dim_produto`** — 80 linhas
Contém nome do produto, categoria, preço de tabela e status.

**`dim_loja`** — 10 linhas
Contém nome da loja, cidade, UF e tipo de loja.

**`dim_forma_pagamento`** — 5 linhas
Contém os valores únicos de forma de pagamento com surrogate key sequencial.

**`dim_data`** — 135 linhas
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

**`fato_vendas`** — 2.975 linhas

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
| `sk_forma_pagamento` | int | Chave para dim_forma_pagamento |
| `status_venda` | texto | `FINALIZADA` ou `CANCELADA` |
| `status_pagamento` | texto | `PAGO` ou `PENDENTE` |
| `quantidade` | int | Quantidade vendida |
| `valor_unitario` | float | Valor unitário do produto |
| `valor_bruto` | float | quantidade × valor_unitario |
| `desconto` | float | Desconto aplicado |
| `valor_liquido` | float | valor_bruto − desconto |
| `valor_pago` | float | Valor pago da venda inteira (repetido em cada item da venda; não some, use `valor_liquido`) |

---

## 📊 Relatório Power BI

Conectado aos arquivos Parquet da pasta `data/gold/`, o relatório conta com:

**KPIs (Cartões):**
- Faturamento Total — `SUM(fato_vendas[valor_liquido])`
- Quantidade de Vendas — `DISTINCTCOUNT(fato_vendas[id_venda])`
- Ticket Médio — `DIVIDE([Faturamento Total], [Qtd Vendas])`
- Quantidade de Itens Vendidos — `SUM(fato_vendas[quantidade])`
- Desconto Total — `SUM(fato_vendas[desconto])`

**Gráficos:**
- Faturamento por mês (colunas)
- Faturamento por loja (barras horizontais)
- Faturamento por categoria de produto (barras horizontais)
- Faturamento por forma de pagamento (pizza com % e valor)

**Tabela:**
- Top 10 produtos por faturamento — filtrado via medida DAX de ranking

**Filtros:** o topo da página tem duas segmentações (**Período** e **Cidade da loja**) e um filtro de página fixo (`status_produto = ATIVO`); as medidas básicas consideram só vendas `FINALIZADA`. Veja a seção 8.3 do guia.

**Pontos de atenção** (detalhes em [`documentacao/GUIA_DETALHADO_DO_PROJETO.md`](documentacao/GUIA_DETALHADO_DO_PROJETO.md), seção 10): maio é um mês parcial e os meses aparecem em inglês e fora de ordem.

---

## ▶️ Como rodar o projeto no seu computador

> **Resumo:** o notebook cria a pasta `data/` (CSV em bronze/silver e Parquet em gold/), e o Power BI lê os arquivos de `data/gold/`. Não há banco de dados nem senha.
>
> **Só quer ver ou praticar no Power BI?** A pasta `data/` já vem pronta neste repositório. **Não é preciso rodar o pipeline**: instale apenas o Power BI Desktop, baixe o projeto e pule para o passo 4. Rode o pipeline (passos 1 a 3) somente se quiser refazer ou alterar os arquivos.

### 1. Instale os programas
| Programa | Observação |
|---|---|
| **Python 3.x** | Pode ser via Miniconda/Anaconda. |
| **VSCode** + extensões *Python* e *Jupyter* | Para abrir e rodar o notebook. |
| **Power BI Desktop** | Só existe para **Windows**. |

### 2. Abra o projeto no VSCode
1. **File → Open Folder** e escolha a pasta do projeto (a raiz, onde está este README).
2. Se aparecer a faixa *Restricted Mode*, clique em **Manage** e confie na pasta.
3. Abra `pipeline_python/pipeline.ipynb`.
4. No canto superior direito, em **Select Kernel**, escolha um ambiente Python. Ele precisa ter `pandas`, `numpy` e `pyarrow`. Se faltar alguma, instale no terminal do VSCode:
   ```
   pip install pandas numpy pyarrow
   ```

### 3. Rode o pipeline
Clique em **Run All** ou rode as células em ordem com **Shift+Enter**. Confira as mensagens:
- `✅ Pastas prontas`: o notebook achou os CSVs e criou `data/bronze`, `data/silver` e `data/gold`.
- `✅ bronze/<tabela>.csv — N linhas`: 200, 80, 10, 1.000, 2.975 e 1.000 linhas.
- `✅ silver/...` e `✅ gold/...`: as outras camadas.
- No fim, a **conferência** lista cada arquivo gerado e seu tamanho.

Pode rodar de novo à vontade: os arquivos são sobrescritos. Se o Windows reclamar de permissão ao gravar (`PermissionError`), feche o arquivo que estiver aberto em outro programa e rode de novo.

Resultado esperado em `data/`:

| Pasta | Arquivos |
|---|---|
| `bronze/` | `clientes`, `produtos`, `lojas`, `vendas`, `itens_venda`, `pagamentos` |
| `silver/` | `stg_clientes`, `stg_produtos`, `stg_lojas`, `stg_vendas`, `stg_itens_venda`, `stg_pagamentos` |
| `gold/` | `dim_cliente`, `dim_produto`, `dim_loja`, `dim_forma_pagamento`, `dim_data`, `fato_vendas` |

(Bronze e Silver com extensão `.csv`; Gold com extensão `.parquet`)

### 4. Conecte o Power BI aos arquivos Parquet
O Power BI só precisa da pasta **`data/gold/`**: são 6 arquivos, um por tabela.

**Para cada um dos 6 arquivos** (`dim_cliente`, `dim_produto`, `dim_loja`, `dim_forma_pagamento`, `dim_data` e `fato_vendas`):
1. **Página Inicial → Obter dados → Mais…**, procure **Parquet** e clique em **Conectar**.
2. Em *Caminho do arquivo ou URL*, informe o caminho completo do arquivo, por exemplo:
   `C:\CAMINHO\DO\PROJETO\data\gold\fato_vendas.parquet`
   *(Dica: no Explorador de Arquivos, segure Shift, clique com o botão direito no arquivo e escolha **Copiar como caminho**. Cole e apague as aspas.)*
3. Clique em **OK** e depois em **Carregar** (ou **Transformar dados**, se quiser conferir antes).

**Renomeie cada tabela com o prefixo `gold `.** O nome das tabelas no Power BI se mantém exatamente como antes, para que as medidas DAX e os visuais funcionem sem alteração. No Editor do Power Query, em *Configurações da consulta → Nome*, ou na Visão de Modelo (botão direito → Renomear):

| Arquivo | Nome da tabela no Power BI |
|---|---|
| `fato_vendas.parquet` | `gold fato_vendas` |
| `dim_cliente.parquet` | `gold dim_cliente` |
| `dim_produto.parquet` | `gold dim_produto` |
| `dim_loja.parquet` | `gold dim_loja` |
| `dim_forma_pagamento.parquet` | `gold dim_forma_pagamento` |
| `dim_data.parquet` | `gold dim_data` |

#### Atalho: o relatório já tem as tabelas `gold ...` (trocar só a origem)
Se o relatório já foi montado, **não crie tabelas novas**: troque a origem de cada tabela existente. Assim relações, medidas DAX e visuais continuam funcionando.

1. **Página Inicial → Transformar dados**.
2. Na lista **Consultas**, selecione a tabela (por exemplo `gold dim_cliente`).
3. Na **barra de fórmulas**, substitua o conteúdo por esta linha, trocando `C:\CAMINHO\DO\PROJETO` pela pasta do projeto no seu computador e o nome do arquivo pelo da tabela:
   ```
   = Parquet.Document(File.Contents("C:\CAMINHO\DO\PROJETO\data\gold\dim_cliente.parquet"))
   ```
4. Tecle **Enter** e repita para as 6 tabelas (veja a tabela de nomes acima).
5. Se sobrarem etapas com erro depois de *Fonte* (como *Navegação* ou *Tipo Alterado*), exclua-as com o **X** no painel *Etapas aplicadas*.
6. Opcional: `data_venda` (`gold dim_data`) e `data_cadastro` (`gold dim_cliente`) chegam como data e hora. Para mostrar só a data, mude o tipo dessas colunas para **Data**.
7. **Fechar e Aplicar**.

O caminho vai **entre aspas**, dentro de `Parquet.Document(File.Contents(...))`, e termina em **`.parquet`**. Sem isso o Power BI mostra `Expression.SyntaxError: Esperava-se o token Eof`.

#### Relações entre as tabelas
Na **Visão de Modelo** (nomes das tabelas com o prefixo `gold `, como acima; na tabela abaixo ele foi omitido por clareza), confirme (ou crie, arrastando a coluna da dimensão até a coluna da fato) as relações **um-para-muitos (1 → \*)**, com filtro em uma direção, da dimensão para a fato:

| Dimensão (lado 1) | Coluna | Fato (lado \*) | Coluna |
|---|---|---|---|
| `dim_cliente` | `id_cliente` | `fato_vendas` | `id_cliente` |
| `dim_produto` | `id_produto` | `fato_vendas` | `id_produto` |
| `dim_loja` | `id_loja` | `fato_vendas` | `id_loja` |
| `dim_data` | `sk_data` | `fato_vendas` | `sk_data` |
| `dim_forma_pagamento` | `sk_forma_pagamento` | `fato_vendas` | `sk_forma_pagamento` |

Depois, siga a seção 6 do [guia detalhado](documentacao/GUIA_DETALHADO_DO_PROJETO.md): classificar `nome_mes` por `mes_venda`, criar a tabela de medidas e montar os visuais.

#### Dica para compartilhar o relatório: use um parâmetro para a pasta
O `.pbix` guarda o caminho completo dos arquivos, e cada computador tem uma pasta diferente. Com um parâmetro, quem recebe o arquivo muda **um único valor**:
1. **Transformar dados → Gerenciar parâmetros → Novo parâmetro**. Nome: `PastaGold`; Tipo: *Texto*; Valor atual: o caminho da pasta `data\gold\` **com a barra invertida no final**.
2. Em cada consulta, abra o **Editor Avançado** e deixe assim (trocando o nome do arquivo em cada tabela):
   ```
   let
       Fonte = Parquet.Document(File.Contents(PastaGold & "fato_vendas.parquet"))
   in
       Fonte
   ```
3. Para atualizar em outro computador: **Transformar dados → Gerenciar parâmetros**, troque o valor de `PastaGold` e clique em **Atualizar**.

### Problemas comuns
| Mensagem | Causa provável | O que fazer |
|---|---|---|
| `FileNotFoundError ... dados_brutos` | VSCode aberto fora da pasta do projeto | Passo 2, item 1 |
| `ImportError: Unable to find a usable engine` / `No module named 'pyarrow'` | Falta o `pyarrow` no kernel escolhido | `pip install pyarrow` no ambiente do kernel e reinicie o kernel |
| `ModuleNotFoundError` (outra biblioteca) | Biblioteca faltando no kernel | Passo 2, item 4 |
| `NameError: name 'DIR_BRONZE' is not defined` | Células rodadas fora de ordem | Rode a célula de configuração (a 2ª de código) primeiro |
| `PermissionError` ao gravar | Arquivo aberto em outro programa | Feche o arquivo e rode de novo |
| Power BI: "não foi possível localizar o arquivo" | Caminho do `.parquet` diferente do salvo no relatório | Altere o parâmetro `PastaGold` ou, em *Configurações da fonte de dados*, **Alterar origem** de cada arquivo |
| Power BI: `Expression.SyntaxError: Esperava-se o token Eof` | Caminho colado sem `Parquet.Document(File.Contents("..."))`, sem aspas ou sem `.parquet` | Use a linha completa do atalho (passo 4) |
| Power BI: tabelas vazias ou desatualizadas | Pipeline ainda não rodou ou foi rodado depois | Rode o passo 3 e clique em **Atualizar** |

---

## 📚 Documentação

| Arquivo | Conteúdo |
|---|---|
| [`documentacao/FLUXO_DO_PROJETO.md`](documentacao/FLUXO_DO_PROJETO.md) | Resumo de uma página |
| [`documentacao/GUIA_DETALHADO_DO_PROJETO.md`](documentacao/GUIA_DETALHADO_DO_PROJETO.md) | Passo a passo completo: CSV → Python → Parquet → Power BI, cada visual, medidas DAX linha a linha e sugestões de análise |

---

## 👥 Sobre este material

Projeto reaproveitado como base prática do minicurso de Power BI, cobrindo do tratamento dos dados à modelagem e construção do dashboard.
