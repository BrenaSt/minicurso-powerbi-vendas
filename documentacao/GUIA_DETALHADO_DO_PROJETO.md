# Guia detalhado do projeto — do CSV ao dashboard

| Informações do minicurso | |
|---|---|
| **Disciplina** | Inteligência de Negócios (BI) · FAGEN |
| **Professor responsável** | José Eduardo |
| **Curso** | Gestão da Informação · Universidade Federal de Uberlândia (UFU) |
| **Alunos responsáveis** | Brena Stephany, Jessica Lara, Ana Luiza, Diego Xavier e Camila Gomes |

Este guia explica, passo a passo, como os dados saem de arquivos CSV, passam pelo Python, são gravados em arquivos (CSV na Bronze e na Silver, Parquet na Gold, uma pasta por camada) e chegam ao Power BI. Foi escrito para quem **nunca** fez esse caminho.

> Resumo de uma página: [`FLUXO_DO_PROJETO.md`](FLUXO_DO_PROJETO.md) · Como rodar: [`../README.md`](../README.md)

---

## Quem usa qual parte deste guia

O minicurso tem cinco apresentadores. Cada um vai apresentar as seguintes partes:

| # | Parte | Leia nas seções | O que o guia entrega |
|---|---|---|---|
| 1 | Tratamento de dados e geração dos arquivos (CSV e Parquet) | 1, 2, 3, 4 e **4.7** | Fluxo em camadas, o que cada tratamento faz e por quê, como pedir e validar código de IA |
| 2 | Conexão Parquet → Power BI e modelagem | 6.1, 6.2, **6.2.1** e **6.2.2** | Passo a passo da conexão, relações e o **dicionário de cada tabela e coluna**, com os tratamentos |
| 3 | DAX (medidas e coluna adicional) | 7 (e 6.3) | Cada medida linha a linha, com conferência numérica |
| 4 | Visualização dos dados | 6.4, 9 e **9.8** | Visual a visual, análises sugeridas e mapa "pergunta → gráfico" |
| 5 | Edição visual | 8, 8.1, **8.2**, **8.3** e **8.4** | Antes e depois, ajustes, checklist de acabamento, **fundo da página e filtros no topo** e o resultado final |

Todos devem ler a seção 0 (vocabulário) e o [`FLUXO_DO_PROJETO.md`](FLUXO_DO_PROJETO.md). Problemas comuns de todas as partes estão na seção 11. Quem participa do minicurso pode usar a mesma tabela para ir direto à etapa que quer acompanhar.

---

## 0. Vocabulário básico

| Termo | O que significa |
|---|---|
| **CSV** | Arquivo de texto com uma tabela. Aqui as colunas são separadas por `;` |
| **Parquet** | Formato de arquivo para tabelas (usado na Gold): compacto, guarda os tipos das colunas e é lido direto pelo Power BI. Um arquivo `.parquet` = uma tabela |
| **Camada** | Uma etapa do pipeline com sua própria pasta de arquivos: `data/bronze`, `data/silver`, `data/gold` |
| **DataFrame** | Uma tabela dentro do Python (biblioteca pandas) |
| **pyarrow** | Biblioteca do Python que grava e lê arquivos Parquet (usada na camada Gold) |
| **Data Warehouse (DW)** | Conjunto de dados organizado para análise, não para o dia a dia da operação (aqui, em arquivos: CSV nas camadas de conferência e Parquet na Gold) |
| **Dimensão** | Tabela que *descreve* (quem, o quê, onde, quando): cliente, produto, loja, data |
| **Fato** | Tabela que *mede* (quanto, quantos): uma linha por item vendido |
| **Modelo estrela** | Uma fato no centro, ligada às dimensões ao redor |
| **Medida (DAX)** | Cálculo do Power BI, como "soma do faturamento". Recalcula conforme os filtros |

---

## 1. Visão geral do fluxo

```
dados_brutos (6 CSVs)
      │  pandas lê os arquivos e grava CSV (bronze/silver) e Parquet (gold)
      ▼
┌──────────┐  cópia fiel   ┌──────────┐  limpeza   ┌──────────┐  modelo estrela
│  BRONZE  │ ────────────▶ │  SILVER  │ ─────────▶ │   GOLD   │ ───────────────▶ Power BI
└──────────┘               └──────────┘            └──────────┘
   data/bronze/*.csv       data/silver/*.csv       data/gold/*.parquet
```

Por que três camadas?

- **Bronze:** guarda os dados exatamente como chegaram (em CSV, o mesmo formato da origem). Se algo der errado depois, a origem está preservada.
- **Silver:** dados limpos e com tipos corretos (datas são datas, números são números).
- **Gold:** dados prontos para análise, no modelo estrela. É a única camada que o Power BI lê.

---

## 2. Os dados de origem (`dados_brutos/`)

Seis arquivos CSV, separados por `;`:

| Arquivo | Linhas | Colunas | Descrição |
|---|---|---|---|
| `clientes.csv` | 200 | id_cliente, nome_cliente, cpf_cnpj, cidade, uf, tipo_cliente, data_cadastro | Quem compra |
| `produtos.csv` | 80 | id_produto, nome_produto, categoria, preco_tabela, status_produto | O que é vendido |
| `lojas.csv` | 10 | id_loja, nome_loja, cidade, uf, tipo_loja | Onde é vendido |
| `vendas.csv` | 1.000 | id_venda, id_cliente, id_loja, data_venda, status_venda | Cabeçalho de cada venda |
| `itens_venda.csv` | 2.975 | id_venda, seq_item, id_produto, quantidade, valor_unitario, desconto | Cada produto dentro de uma venda |
| `pagamentos.csv` | 1.000 | id_venda, forma_pagamento, valor_pago, status_pagamento | Como cada venda foi paga |

Como as tabelas se ligam: `vendas` liga `clientes` e `lojas`; `itens_venda` e `pagamentos` ligam-se à venda por `id_venda`; `itens_venda` liga `produtos` por `id_produto`.

Período das vendas: 01/01/2026 a 15/05/2026.

---

## 3. A pasta `data/`: CSV nas camadas de conferência, Parquet na Gold

### 3.1 O que é Parquet e por que a Gold usa esse formato
**CSV** é um arquivo de texto: cada linha é um registro e os valores são separados por `;` (ou vírgula). Qualquer programa abre, inclusive o Bloco de Notas. Por isso Bronze e Silver ficam em CSV: são camadas para **olhar e conferir**, e qualquer pessoa do grupo consegue abrir o arquivo e ver o que o Python produziu.

**Parquet** é um formato de arquivo feito para guardar **tabelas** de forma eficiente. Não dá para abrir no Bloco de Notas (é binário), mas o Power BI, o Excel (via Power Query), o pandas e a maioria das ferramentas de dados o leem direto. Um arquivo `.parquet` = uma tabela. A camada **Gold**, que é a que o Power BI consome, usa esse formato.

O que o Parquet faz melhor que o CSV:

| Vantagem | O que significa na prática |
|---|---|
| **Guarda o tipo de cada coluna** | Número volta como número, data como data, texto como texto. No CSV tudo é texto e quem lê precisa adivinhar (ou declarar) o tipo, o que já causou erro neste projeto: o `cpf_cnpj` lido como número perde os zeros à esquerda (veja 3.5). |
| **Compacto** | O arquivo é comprimido. Neste projeto a `fato_vendas` ocupa cerca de 110 KB em Parquet contra cerca de 175 KB em CSV. Com milhões de linhas a diferença chega a ser de 5 a 10 vezes. |
| **Formato colunar** | Os dados são guardados coluna por coluna. Para somar só `valor_liquido`, o programa lê apenas essa coluna em vez do arquivo inteiro. É o jeito de trabalhar de um modelo de BI. |
| **Leitura rápida** | Menos bytes lidos e sem precisar interpretar texto: a atualização do Power BI tende a ser mais rápida. |
| **Sem problemas de separador, aspas e acentos** | No CSV, o `;`, a vírgula decimal e a codificação de caracteres (`ç`, `ã`) podem quebrar a leitura em outro computador ou idioma. O Parquet não tem esse problema. |
| **Padrão do mercado de dados** | É o formato usado em data lakes e em ferramentas como Spark, Databricks e Microsoft Fabric. Aprender aqui vale fora do minicurso. |

Pontos de atenção:
- Com os poucos milhares de linhas deste projeto, o ganho de tamanho e de velocidade é **pequeno**. A escolha também serve para mostrar como se trabalha em projetos reais, em que os dados são grandes.
- Parquet **não é legível a olho nu**. Por isso a conferência visual foi deixada para as camadas Bronze e Silver, em CSV.
- É preciso a biblioteca `pyarrow` no Python, que o notebook instala na segunda célula. O Power BI não precisa de nada extra.

**Resumo:** *Bronze e Silver ficam em CSV para dar para abrir e conferir. A Gold fica em Parquet porque é o que o Power BI lê: menor, mais rápido e já com os tipos certos.*

### 3.2 Como a pasta é organizada
O notebook cria a pasta `data/` (na raiz do projeto) com uma subpasta por camada:

```
data/
├── bronze/   clientes, produtos, lojas, vendas, itens_venda, pagamentos      (6 arquivos .csv)
├── silver/   stg_clientes, stg_produtos, stg_lojas, stg_vendas,
│             stg_itens_venda, stg_pagamentos                                  (6 arquivos .csv)
└── gold/     dim_cliente, dim_produto, dim_loja, dim_forma_pagamento,
              dim_data, fato_vendas                                            (6 arquivos .parquet)
```
**A pasta `data/` já vem pronta no repositório (GitHub).** Quem só quer abrir o Power BI e acompanhar o minicurso **não precisa rodar o pipeline**: basta baixar o projeto e apontar o Power BI para `data/gold/`. Rodar o notebook só é necessário para refazer ou alterar os arquivos.

Bronze e Silver terminam em `.csv` e a Gold termina em `.parquet`. Cada execução do notebook **sobrescreve** os arquivos, então é seguro rodar de novo. O conjunto todo ocupa cerca de 450 KB.

### 3.3 Por que gravar também a Bronze e a Silver
Em teoria o pipeline poderia passar os dados de uma camada para outra só na memória do Python e gravar apenas a Gold, que é a que o Power BI usa. A escolha foi gravar as três camadas e fazer **cada uma ler somente a anterior**, porque:

1. **Mantém a arquitetura em camadas visível:** dá para abrir a pasta e ver o que cada etapa produziu.
2. **Cria pontos de verificação:** qualquer pessoa confere a Silver abrindo o arquivo, antes de chegar à Gold.
3. **Permite rodar a partir de uma camada:** para mexer só na Gold, basta ter a Silver pronta.
4. **Facilita o aprendizado:** cada passo tem uma saída concreta para consultar.

O custo é pequeno (poucos arquivos, de 2 a 120 KB).

### 3.4 Datas no Parquet (Gold)
O pandas grava datas com precisão de nanossegundos por padrão. O notebook grava em **milissegundos** (`coerce_timestamps="ms"`) para que o Power BI as leia sem problemas.

### 3.5 Tipos de dados nos CSV (Bronze e Silver)
O CSV não guarda tipos: tudo é texto. Quando o notebook lê a Silver para montar a Gold, ele precisa **declarar** o que é cada coluna. A função `ler_csv` recebe duas listas:
- `datas`: colunas que devem voltar como data (`data_cadastro`, `data_venda`);
- `tipos`: colunas com tipo definido (`cpf_cnpj` como texto, para não perder zeros à esquerda; `ano_venda`, `mes_venda` e `dia_venda` como inteiros).

Se isso fosse esquecido, o CPF viraria número e as datas virariam texto, e a Gold sairia com tipos errados. O Parquet da Gold resolve esse problema daí em diante: o Power BI já recebe cada coluna com o tipo certo.

---

## 4. O pipeline Python (`pipeline_python/pipeline.ipynb`)

O notebook é executado de cima para baixo. Cada seção abaixo corresponde a um bloco do notebook.

### 4.1 Bibliotecas e configuração das pastas
- Instala (se faltar) `pandas`, `numpy` e `pyarrow` (esta última só é usada na Gold).
- Localiza a **raiz do projeto**: a pasta que contém `dados_brutos`. Funciona mesmo que o VSCode execute o notebook de outra pasta; se não encontrar, mostra uma mensagem clara.
- Define as pastas `dados_brutos`, `data/bronze`, `data/silver` e `data/gold`, e as **cria** se ainda não existirem.
- Define as funções auxiliares: `salvar_csv` e `ler_csv` (Bronze e Silver) e `salvar_parquet` (Gold).
- Imprime `✅ Pastas prontas` e os caminhos. **Se não imprimir isso, pare e corrija antes de continuar.**

### 4.2 Camada Bronze — cópia fiel
Para cada um dos 6 CSVs:
```python
df = pd.read_csv(DIR_DADOS / arquivo, sep=";")
salvar_csv(df, DIR_BRONZE / f"{tabela}.csv")
```
- `read_csv` lê o arquivo; `sep=";"` informa o separador.
- `salvar_csv` grava o DataFrame em `data/bronze/<tabela>.csv`, sem nenhuma transformação (mesmo separador `;` da origem).
- Rodar de novo sobrescreve os arquivos, sem duplicar dados.

Resultado esperado: `clientes` (200 linhas), `produtos` (80), `lojas` (10), `vendas` (1.000), `itens_venda` (2.975), `pagamentos` (1.000).

### 4.3 Análise exploratória
A partir daqui o notebook lê os arquivos da **Bronze** (`data/bronze/*.csv`), não mais os CSVs de `dados_brutos`. Antes de tratar, ele olha cada tabela (formato, tipos, nulos, duplicatas, valores únicos, estatísticas) e confere a **integridade referencial** (por exemplo: todo item pertence a uma venda que existe?).

Conclusões registradas no notebook:
- Nenhuma duplicata e nenhum valor nulo.
- Nenhuma inconsistência de escrita.
- `cpf_cnpj` foi lido como número, o que perde zeros à esquerda → será tratado.
- Datas foram lidas como texto → serão convertidas.

### 4.4 Camada Silver — tratamento
Cada tabela vira uma `stg_*` (staging):

| Tabela | Tratamentos |
|---|---|
| `stg_clientes` | Textos com `strip()` + maiúsculo; `cpf_cnpj` como texto com `zfill(11)`; `data_cadastro` para data; remove duplicados por `id_cliente` |
| `stg_produtos` | Textos com `strip()` + maiúsculo; `preco_tabela` numérico |
| `stg_lojas` | Textos com `strip()` + maiúsculo; remove duplicados por `id_loja` |
| `stg_vendas` | `status_venda` em maiúsculo; `data_venda` para data; cria `ano_venda`, `mes_venda`, `dia_venda`; remove nulos e duplicados |
| `stg_itens_venda` | Colunas numéricas; `desconto` nulo vira 0; calcula `valor_bruto` e `valor_liquido`; remove linhas com quantidade, valor unitário ou valor líquido inválidos |
| `stg_pagamentos` | Textos em maiúsculo; `valor_pago` numérico; remove linhas sem forma de pagamento ou com valor ≤ 0 |

**Regra de negócio** (itens):
```
valor_bruto   = quantidade × valor_unitario
valor_liquido = valor_bruto − desconto
```
Depois as seis tabelas são gravadas em `data/silver/` (`stg_*.csv`).

### 4.5 Camada Gold — modelo estrela
O notebook começa lendo os arquivos da **Silver**. Tudo é montado em Python, com `merge` (equivalente ao JOIN do SQL).

**Dimensões**

| Tabela | Linhas | Chave | Observações |
|---|---|---|---|
| `dim_cliente` | 200 | `id_cliente` | Dados descritivos do cliente |
| `dim_produto` | 80 | `id_produto` | Nome, categoria, preço, status |
| `dim_loja` | 10 | `id_loja` | Nome, cidade, UF, tipo |
| `dim_forma_pagamento` | 5 | `sk_forma_pagamento` | Valores únicos de forma de pagamento + chave sequencial |
| `dim_data` | 135 | `sk_data` (AAAAMMDD) | Datas únicas de venda + ano, mês, dia, `nome_mes`, trimestre, dia da semana, fim de semana |

*(`sk` = surrogate key, uma chave criada para o modelo.)*

**Fato**

`fato_vendas` — **uma linha por item vendido** (2.975 linhas). Montada assim:
1. Parte dos itens (`stg_itens_venda`).
2. Junta a venda (`id_cliente`, `id_loja`, `data_venda`, `status_venda`).
3. Junta o pagamento (`forma_pagamento`, `valor_pago`, `status_pagamento`) e traz a chave `sk_forma_pagamento`.
4. Traz a chave `sk_data` de `dim_data`.
5. Seleciona as colunas finais e cria `sk_venda`.

Colunas: `sk_venda`, `id_venda`, `seq_item`, `id_cliente`, `id_produto`, `id_loja`, `sk_data`, `sk_forma_pagamento`, `status_venda`, `status_pagamento`, `quantidade`, `valor_unitario`, `valor_bruto`, `desconto`, `valor_liquido`, `valor_pago`.

Uma verificação final confirma que a combinação `id_venda + seq_item` não tem duplicatas. Por fim as 6 tabelas são gravadas em `data/gold/` (um `.parquet` por tabela).

### 4.6 Conferência final
A última célula lista cada arquivo gerado, por camada, com o tamanho em KB.

### 4.7 Usando IA para tratar os dados

O foco desta etapa é entender a estrutura do tratamento e saber pedir ajuda à IA. O roteiro abaixo pode ser reproduzido por qualquer pessoa.

**1. Descreva a tabela e o objetivo, não só "limpe os dados".** Um bom prompt tem: o formato do arquivo, as colunas com um exemplo de cada, o problema e o resultado esperado.

> *Exemplo:* "Tenho o arquivo `clientes.csv` (separador `;`) com as colunas id_cliente, nome_cliente, cpf_cnpj (número), cidade, uf, tipo_cliente e data_cadastro (texto `2023-08-17`). Escreva código pandas para: tirar espaços e deixar os textos em maiúsculo, converter `cpf_cnpj` em texto com 11 dígitos preenchendo zeros à esquerda, converter `data_cadastro` para data e remover duplicados por `id_cliente`. Explique cada linha."

**2. Peça a explicação linha a linha antes de rodar.** Se você não consegue explicar uma linha, ela não entra no pipeline.

**3. Valide o resultado da IA** (a IA erra com confiança). Rode estas conferências antes e depois do tratamento:

```python
print(df.shape)                    # linhas e colunas: bateu com o esperado?
print(df.isna().sum())             # nulos por coluna
print(df.duplicated().sum())       # linhas duplicadas
print(df.dtypes)                   # tipos corretos? (data é data, número é número)
print(df["valor_liquido"].sum())   # um total conferido à mão ou em outra fonte
```

**4. Cuidados de segurança.** Nunca cole senhas, chaves nem dados reais de clientes no prompt. Use poucas linhas de exemplo e, se precisar, dados fictícios (como os deste projeto).

**5. Uma armadilha real deste projeto.** O `cpf_cnpj` foi lido como **número**, e números não guardam zeros à esquerda: um CPF `00123456789` virava `123456789`. A correção foi ler como texto e preencher com `zfill(11)`. É um bom exemplo de erro que a IA não avisa e só a conferência mostra. *(Neste conjunto de dados fictícios todos os documentos, inclusive os de pessoa jurídica, têm 11 dígitos.)*

**6. O que conferir no notebook:** a célula de configuração das pastas, a carga da Bronze com as contagens (`✅ bronze/...csv — N linhas`), as células de tratamento da Silver (seção 4.4) e a pasta `data/` com os arquivos gerados.

---

## 5. Conferindo os arquivos gerados

Depois de rodar o notebook, a pasta `data/` deve ter **18 arquivos** (6 por camada). Para conferir o conteúdo de uma tabela, numa célula nova do notebook:

```python
f = pd.read_parquet(DIR_GOLD / "fato_vendas.parquet")
print(f.shape)                           # (2975, 16)
print(round(f["valor_liquido"].sum(), 2))  # 832265.1
```

Totais esperados na `fato_vendas`: faturamento (soma de `valor_liquido`) de **832.265,10**, **10.491** itens (soma de `quantidade`), desconto de **26.170,92** e **1.000** vendas distintas. São os totais de **todos** os itens, sem filtro de produto nem de status; os cartões do dashboard mostram valores menores por causa dos filtros (seções 7.1 e 8.3).

---

## 6. Power BI — dos arquivos ao dashboard

![Dashboard final](imagens/dashboard.png)

### 6.1 Conectar aos arquivos Parquet
O Power BI usa apenas a pasta **`data/gold/`**. Para **cada um dos 6 arquivos** (`dim_cliente`, `dim_produto`, `dim_loja`, `dim_forma_pagamento`, `dim_data` e `fato_vendas`):

1. **Página Inicial → Obter dados → Mais…**, procure **Parquet** e clique em **Conectar**.
2. Em *Caminho do arquivo ou URL*, informe o caminho completo do arquivo, por exemplo `C:\CAMINHO\DO\PROJETO\data\gold\fato_vendas.parquet`. No Explorador de Arquivos, Shift + botão direito no arquivo → **Copiar como caminho** (depois apague as aspas).
3. Clique em **OK** e depois em **Carregar** (ou **Transformar dados**, para conferir antes).

**Nome das tabelas (importante):** o nome das tabelas no Power BI **se mantém exatamente como antes**, com o prefixo `gold `:

| Arquivo Parquet | Nome da tabela no Power BI |
|---|---|
| `fato_vendas.parquet` | `gold fato_vendas` |
| `dim_cliente.parquet` | `gold dim_cliente` |
| `dim_produto.parquet` | `gold dim_produto` |
| `dim_loja.parquet` | `gold dim_loja` |
| `dim_forma_pagamento.parquet` | `gold dim_forma_pagamento` |
| `dim_data.parquet` | `gold dim_data` |

Ao carregar, o Power BI sugere o nome do arquivo. Renomeie cada consulta no **Editor do Power Query** (painel *Configurações da consulta → Nome*) ou na Visão de Modelo (botão direito → Renomear). Com esses nomes, todas as medidas DAX deste guia, as relações e os visuais funcionam sem alteração. O prefixo `gold ` vem da época em que as tabelas ficavam no schema `gold` de um banco; foi mantido de propósito para não quebrar o relatório.

**Atalho: o relatório já tem as tabelas `gold ...` (trocar só a origem)**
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

**Para compartilhar o relatório, use um parâmetro com a pasta.** O `.pbix` guarda o caminho completo dos arquivos, e cada computador tem uma pasta diferente. Com um parâmetro, quem recebe o arquivo troca **um único valor**:

1. **Transformar dados → Gerenciar parâmetros → Novo parâmetro**: nome `PastaGold`, tipo *Texto*, valor atual = caminho da pasta `data\gold\` **com a barra invertida no final**.
2. Em cada consulta, abra o **Editor Avançado** e deixe:
   ```
   let
       Fonte = Parquet.Document(File.Contents(PastaGold & "fato_vendas.parquet"))
   in
       Fonte
   ```
   (troque `fato_vendas.parquet` pelo arquivo de cada tabela).
3. Em outro computador: **Transformar dados → Gerenciar parâmetros**, altere `PastaGold` e clique em **Atualizar**.

Se os dados estiverem importados no `.pbix` (modo padrão), o relatório abre normalmente em qualquer computador; o caminho só importa na hora de **Atualizar**, e a atualização exige que o pipeline já tenha gerado a pasta `data/gold/`.

### 6.2 Modelo de dados (Visão de Modelo)

![Modelo estrela](imagens/modelo_estrela.png)

Cada dimensão liga à fato por uma chave, relação **um-para-muitos** (1 → \*):

| Dimensão | Coluna na dimensão | Coluna na `fato_vendas` |
|---|---|---|
| `dim_cliente` | `id_cliente` | `id_cliente` |
| `dim_produto` | `id_produto` | `id_produto` |
| `dim_loja` | `id_loja` | `id_loja` |
| `dim_data` | `sk_data` | `sk_data` |
| `dim_forma_pagamento` | `sk_forma_pagamento` | `sk_forma_pagamento` |

Ajuste importante em `dim_data`: selecione a coluna `nome_mes` → **Ferramentas de coluna → Classificar por coluna → `mes_venda`**. Sem isso, os meses saem em ordem alfabética ou de valor, não cronológica.

### 6.2.1 Dicionário de dados: o que cada tabela e coluna significa

Para conferir no Power BI: **Visão de Tabela** (ícone de tabela na barra lateral), escolha a tabela no painel Dados e veja as linhas. Os valores de exemplo abaixo vêm dos arquivos `data/gold/*.parquet`. Os nomes das tabelas no Power BI têm o prefixo `gold ` (seção 6.1).

**Como ler:** *dimensão* = descreve (quem, o quê, onde, quando), *fato* = mede (quanto, quantos). Os tratamentos citados foram feitos no notebook, na camada Silver (seção 4.4) ou na Gold (seção 4.5).

#### `dim_cliente` (200 linhas) — quem comprou
Um registro por cliente. **Tratamentos:** textos sem espaços nas pontas e em maiúsculo; `cpf_cnpj` convertido de número para **texto de 11 dígitos** (preservando zeros à esquerda); `data_cadastro` convertida de texto para **data**; duplicados por `id_cliente` removidos.

| Coluna | Significado | Valores / exemplos |
|---|---|---|
| `id_cliente` | Identificador do cliente (**chave**, liga à fato) | 1 a 200 |
| `nome_cliente` | Nome do cliente | `CLIENTE 001`, `CLIENTE 002`… |
| `cpf_cnpj` | Documento do cliente, guardado como texto | `47544673531` |
| `cidade` | Cidade do cliente | 12 cidades: `UBERLÂNDIA`, `RIBEIRÃO PRETO`, `LONDRINA`… |
| `uf` | Estado | `GO`, `MG`, `PR`, `RJ`, `SP` |
| `tipo_cliente` | Pessoa física ou jurídica | `PF`, `PJ` |
| `data_cadastro` | Quando o cliente foi cadastrado | 02/01/2023 a 30/04/2025 |

#### `dim_produto` (80 linhas) — o que foi vendido
Um registro por produto. **Tratamentos:** textos sem espaços nas pontas e em maiúsculo; `preco_tabela` convertido para número decimal.

| Coluna | Significado | Valores / exemplos |
|---|---|---|
| `id_produto` | Identificador do produto (**chave**) | 1 a 80 |
| `nome_produto` | Nome do produto | `PRODUTO 001`… `PRODUTO 080` |
| `categoria` | Grupo do produto | 7: `ALIMENTOS`, `AÇOUGUE`, `BEBIDAS`, `HIGIENE`, `HORTIFRUTI`, `LIMPEZA`, `PADARIA` |
| `preco_tabela` | Preço de catálogo em R$ | 5,18 a 149,79 |
| `status_produto` | Se o produto está à venda | `ATIVO`, `INATIVO` (usado como **filtro de página**, veja 8.3) |

#### `dim_loja` (10 linhas) — onde foi vendido
Um registro por loja. **Tratamentos:** textos sem espaços nas pontas e em maiúsculo; duplicados por `id_loja` removidos.

| Coluna | Significado | Valores / exemplos |
|---|---|---|
| `id_loja` | Identificador da loja (**chave**) | 1 a 10 |
| `nome_loja` | Nome da loja | `LOJA 01` a `LOJA 10` |
| `cidade` | Cidade da loja | 7 cidades: `ANÁPOLIS`, `BELO HORIZONTE`, `CAMPINAS`, `GOIÂNIA`, `RIO DE JANEIRO`, `SÃO PAULO`, `UBERABA` |
| `uf` | Estado | `GO`, `MG`, `RJ`, `SP` |
| `tipo_loja` | Formato da loja | `ATACAREJO`, `EXPRESS`, `SUPERMERCADO` |

#### `dim_forma_pagamento` (5 linhas) — como foi pago
Criada na camada Gold: pega as **formas de pagamento distintas** dos pagamentos tratados (já em maiúsculo) e dá a cada uma uma chave numérica sequencial.

| Coluna | Significado | Valores / exemplos |
|---|---|---|
| `sk_forma_pagamento` | Chave criada para o modelo (*surrogate key*) | 1 a 5 |
| `forma_pagamento` | Nome da forma de pagamento | `BOLETO`, `CARTÃO CRÉDITO`, `CARTÃO DÉBITO`, `DINHEIRO`, `PIX` |

#### `dim_data` (135 linhas) — quando foi vendido
Criada na camada Gold a partir das **datas de venda distintas**. Cobre todos os dias de 01/01/2026 a 15/05/2026, sem lacunas. **Tratamentos:** `data_venda` convertida de texto para data; as colunas de ano, mês, dia, nome do mês, trimestre, dia da semana e fim de semana são **derivadas** da data; `sk_data` é a data no formato número `AAAAMMDD`.

| Coluna | Significado | Valores / exemplos |
|---|---|---|
| `sk_data` | Chave da data, no formato AAAAMMDD (**chave**) | `20260101` a `20260515` |
| `data_venda` | A data | 01/01/2026 a 15/05/2026 |
| `ano_venda` | Ano | 2026 |
| `mes_venda` | Número do mês (usado para **ordenar** os meses) | 1 a 5 |
| `dia_venda` | Dia do mês | 1 a 31 |
| `nome_mes` | Nome do mês, **em inglês e maiúsculo** | `JANUARY`, `FEBRUARY`, `MARCH`, `APRIL`, `MAY` |
| `trimestre` | Trimestre do ano | 1, 2 |
| `dia_semana` | Dia da semana, em inglês e maiúsculo | `MONDAY`… `SUNDAY` |
| `fim_de_semana` | Verdadeiro se for sábado ou domingo | `True`, `False` |
| `Mês (PT)` | *Coluna calculada no Power BI* (não vem do Parquet): traduz o número `mes_venda` para o mês em português com `SWITCH` (seção 7.3) | `Jan`, `Fev`, `Mar`… |

#### `fato_vendas` (2.975 linhas) — o que aconteceu
**Uma linha por item vendido.** Foi montada na Gold juntando itens, vendas e pagamentos (seção 4.5). **Tratamentos:** colunas numéricas convertidas; `desconto` vazio vira 0; `valor_bruto` e `valor_liquido` **calculados**; itens com quantidade, valor unitário ou valor líquido inválidos removidos; as chaves `sk_data` e `sk_forma_pagamento` vêm das dimensões.

| Coluna | Tipo | Significado | Valores / exemplos |
|---|---|---|---|
| `sk_venda` | Chave | Número sequencial da linha da fato | 1 a 2.975 |
| `id_venda` | Identificador | Número da venda (uma venda tem de 1 a 5 itens) | 1 a 1.000 |
| `seq_item` | Identificador | Ordem do item dentro da venda; `id_venda` + `seq_item` é único | 1 a 5 |
| `id_cliente` | Chave → `dim_cliente` | Quem comprou | 1 a 200 |
| `id_produto` | Chave → `dim_produto` | O que foi vendido | 1 a 80 |
| `id_loja` | Chave → `dim_loja` | Onde foi vendido | 1 a 10 |
| `sk_data` | Chave → `dim_data` | Quando foi vendido | `20260101` a `20260515` |
| `sk_forma_pagamento` | Chave → `dim_forma_pagamento` | Como foi pago | 1 a 5 |
| `status_venda` | Atributo | Situação da venda (repetida em cada item da venda) | `FINALIZADA`, `CANCELADA` |
| `status_pagamento` | Atributo | Situação do pagamento da venda | `PAGO`, `PENDENTE` |
| `quantidade` | Medida | Unidades do item | 1 a 6 |
| `valor_unitario` | Medida | Preço cobrado por unidade, em R$ (não coincide com `preco_tabela` nestes dados fictícios) | 4,11 a 159,86 |
| `valor_bruto` | Medida (calculada) | `quantidade × valor_unitario` | 4,33 a 959,04 |
| `desconto` | Medida | Desconto do item, em R$ (cerca de metade dos itens tem desconto) | 0,00 a 95,17 |
| `valor_liquido` | Medida (calculada) | `valor_bruto − desconto`: é o que o **Faturamento Total** soma | 4,33 a 959,04 |
| `valor_pago` | Medida (por venda) | Valor pago da venda **inteira**, igual à soma do `valor_liquido` dos itens dela. Aparece repetido em cada item, então **não deve ser somado**: use `valor_liquido` | — |

> **Atenção ao `status_venda`:** vendas `CANCELADA` continuam na fato. Para não contá-las no faturamento, filtre `status_venda = FINALIZADA` (seção 10).

### 6.2.2 Perguntas para fixar a modelagem
- **Por que não uma tabela única?** Repetir cliente, produto e loja em cada linha de venda aumenta o tamanho, dificulta corrigir um dado (mudar o nome de uma loja exigiria alterar milhares de linhas) e deixa o filtro menos claro. Na estrela, cada dimensão guarda o dado uma vez.
- **Por que a data é uma dimensão?** Para ter ano, mês, trimestre e dia da semana prontos e ordenar os meses com `mes_venda`.
- **O que muda quando o relatório é aberto em outro computador?** Os dados já importados continuam no `.pbix`; só a **atualização** depende do caminho dos arquivos Parquet (parâmetro `PastaGold`, seção 6.1).
- **O que é uma chave substituta (*surrogate key*)?** Uma chave criada para o modelo, como `sk_data` e `sk_forma_pagamento`, usada quando não há um identificador natural simples.

### 6.3 Medidas
Todas as medidas ficam numa tabela chamada `medidas`, organizada em pastas (**Basicas**, **Evolução Mensal**, **Participação**). A explicação **linha a linha** de cada uma, com sugestões de análises, está nas seções 7 a 9 deste guia. As cinco básicas, usadas nos cartões, são:

```DAX
Faturamento Total     = SUM('gold fato_vendas'[valor_liquido])
Qtd Vendas            = DISTINCTCOUNT('gold fato_vendas'[id_venda])
Ticket Médio          = DIVIDE([Faturamento Total], [Qtd Vendas])
Qtd Itens Vendidos    = SUM('gold fato_vendas'[quantidade])
Desconto Total        = SUM('gold fato_vendas'[desconto])
```

### 6.4 Construção dos visuais, um a um

| # | Visual | Como construir |
|---|---|---|
| 1 | Cartão **Qtd Total de Vendas** | Visual *Cartão* → campo `Qtd Vendas` |
| 2 | Cartão **Faturamento Total** | *Cartão* → `Faturamento Total` |
| 3 | Cartão **Ticket Médio** | *Cartão* → `Ticket Médio` |
| 4 | Cartão **Qtd de Itens Vendidos** | *Cartão* → `Qtd Itens Vendidos` |
| 5 | Cartão **Desconto Total** | *Cartão* → `Desconto Total` |
| 6 | **Faturamento por Mês** | *Gráfico de colunas e linha* → Eixo X: `dim_data[Mês (PT)]` · Colunas: `Faturamento Total` · Linha: `Faturamento Médio por Dia`. Classificar o eixo por `Mês (PT)` crescente |
| 7 | **Faturamento Total por Categoria** | *Gráfico de barras clusterizadas* → Eixo Y: `dim_produto[categoria]` · Valores: `Faturamento Total` |
| 8 | **Faturamento Total por Loja** | *Gráfico de barras clusterizadas* → Eixo Y: `dim_loja[nome_loja]` · Valores: `Faturamento Total` |
| 9 | **Faturamento por Forma de Pagamento** | *Gráfico de pizza* → Legenda: `dim_forma_pagamento[forma_pagamento]` · Valores: `Faturamento Total` · Rótulos: categoria, valor e %. |
| 10 | **Top 10 Produtos por Faturamento** | *Tabela* → colunas `Ranking Produto`, `nome_produto`, `categoria`, `% do Faturamento Total`, `% Acumulado Produtos`, `Faturamento Total`, `Qtd Itens Vendidos`. No painel **Filtros**, em *Filtro no visual*: `Ranking Produto` **é menor ou igual a** `10` |

A primeira versão do dashboard está em [`imagens/dashboard_inicial.png`](imagens/dashboard_inicial.png) (útil para comparar o antes e o depois das medidas). Dicas de formatação usadas no relatório: títulos grandes e coloridos, fundo claro com cartões brancos, rótulos de dados ligados nos gráficos, formato de exibição "Mil" nos valores grandes.

---

## 7. Medidas DAX explicadas linha a linha

![Pasta de medidas no Power BI](imagens/pasta_medidas.png)

O modelo tem uma tabela chamada **`medidas`**, que só guarda cálculos (não tem dados), organizada em três pastas:

| Pasta | Medidas | Para que serve |
|---|---|---|
| **Basicas** | Faturamento Total, Qtd Vendas, Ticket Médio, Qtd Itens Vendidos, Desconto Total | Os 5 cartões do dashboard |
| **Evolução Mensal** | Dias com Vendas, Faturamento Médio por Dia, Média Diária Mês Anterior, Variação % Média Diária, Situação do Mês | Comparar meses de forma justa |
| **Participação** | % do Faturamento Total, Ranking Produto, % Acumulado Produtos | Top 10 e curva ABC dos produtos |

Mais a coluna calculada **`Mês (PT)`** em `dim_data`.

> **Nota:** as fórmulas abaixo são as de referência do projeto. Se você alterou alguma, a explicação de linha vale para a versão original. Os nomes de tabelas (`'gold fato_vendas'`, `'gold dim_data'`, `'gold dim_produto'`) são os que aparecem no painel Dados. **Eles não mudam**: ao carregar os Parquet, cada tabela deve receber o prefixo `gold ` (seção 6.1).


---

### 7.1 Três ideias que explicam todas as fórmulas

1. **Medida × coluna.** Uma *coluna calculada* é calculada uma vez por linha e fica guardada. Uma **medida** é calculada na hora, **de novo a cada filtro**. Por isso `Faturamento Total` mostra 498 mil no cartão, 116 mil em janeiro e 57 mil na Loja 01, com a mesma fórmula.
2. **Contexto de filtro.** É "o que está filtrado agora": o mês da coluna do gráfico, a loja clicada, a categoria da barra. A medida enxerga esse contexto automaticamente.
3. **`CALCULATE` muda o contexto.** `CALCULATE(medida, filtro)` calcula a medida *com outro filtro*. É a função mais importante do DAX. `ALL(...)` dentro dela significa "ignore os filtros desta tabela/coluna".

Leitura de uma medida com `VAR` e `RETURN`: `VAR` cria uma variável (um valor guardado com nome) e `RETURN` diz qual é o resultado final.


### 7.2 Pasta `Basicas`

```DAX
Faturamento Total =
CALCULATE(
    SUM('gold fato_vendas'[valor_liquido]),
    'gold fato_vendas'[status_venda] = "FINALIZADA"
)
```
| Parte | Significado |
|---|---|
| `SUM(...)` | Soma todos os valores da coluna |
| `'gold fato_vendas'[valor_liquido]` | Coluna `valor_liquido` da tabela fato (quantidade × valor unitário − desconto, calculado na camada Silver) |
| `CALCULATE(..., filtro)` | Refaz a soma com um filtro a mais |
| `'gold fato_vendas'[status_venda] = "FINALIZADA"` | Só entram vendas finalizadas; as canceladas ficam de fora |

*Conferência:* com o filtro de página `status_produto = ATIVO`, 498.170,29. Sem o filtro de página (todos os produtos, só vendas finalizadas), 611.562,55.

```DAX
Qtd Vendas =
CALCULATE(
    DISTINCTCOUNT('gold fato_vendas'[id_venda]),
    'gold fato_vendas'[status_venda] = "FINALIZADA"
)
```
`DISTINCTCOUNT` conta valores **diferentes**. A fato tem uma linha por *item*, e uma venda tem vários itens, então contar linhas inflaria o número. Contando `id_venda` distintos, o resultado é 704 vendas (743 sem o filtro de página).

```DAX
Ticket Médio = DIVIDE([Faturamento Total], [Qtd Vendas])
```
`DIVIDE(a, b)` é a divisão segura: se `b` for zero ou vazio, devolve vazio em vez de erro. Resultado: 498.170,29 ÷ 704 = **707,63** por venda. Como usa as duas medidas acima, já considera só vendas finalizadas.

```DAX
Qtd Itens Vendidos =
CALCULATE(
    SUM('gold fato_vendas'[quantidade]),
    'gold fato_vendas'[status_venda] = "FINALIZADA"
)

Desconto Total =
CALCULATE(
    SUM('gold fato_vendas'[desconto]),
    'gold fato_vendas'[status_venda] = "FINALIZADA"
)
```
Somas com o mesmo filtro de status. *Conferência:* 6.239 itens e 15.461,78 de desconto (15.462 no cartão).


### 7.3 Pasta `Evolução Mensal`

Problema que ela resolve: **maio tem só 15 dias de vendas** (01 a 15/05), então o total de maio não é comparável ao de abril.

```DAX
Dias com Vendas =
DISTINCTCOUNT('gold dim_data'[data_venda])
```
Conta quantas datas diferentes existem no contexto atual. Para um mês no gráfico, é o número de dias daquele mês presentes na `dim_data`. *Conferência:* Jan 31, Fev 28, Mar 31, Abr 30, Mai 15.

```DAX
Faturamento Médio por Dia =
DIVIDE([Faturamento Total], [Dias com Vendas])
```
Faturamento ÷ dias. É o **ritmo diário**, que permite comparar mês completo com mês parcial. *Conferência:* Jan 6.473 · Fev 6.704 · Mar 5.457 · Abr 5.885 · Mai 6.546.

```DAX
Média Diária Mês Anterior =
VAR MesAtual = SELECTEDVALUE('gold dim_data'[mes_venda])
VAR AnoAtual = SELECTEDVALUE('gold dim_data'[ano_venda])
RETURN
    IF(
        NOT ISBLANK(MesAtual) && MesAtual > 1,
        CALCULATE(
            [Faturamento Médio por Dia],
            ALL('gold dim_data'),
            'gold dim_data'[ano_venda] = AnoAtual,
            'gold dim_data'[mes_venda] = MesAtual - 1
        )
    )
```
| Linha | O que faz |
|---|---|
| `VAR MesAtual = SELECTEDVALUE(...[mes_venda])` | Guarda o número do mês do contexto (ex.: 3 em março). `SELECTEDVALUE` devolve o valor **se houver só um**; se houver vários (ou nenhum), devolve vazio |
| `VAR AnoAtual = ...` | O mesmo para o ano |
| `RETURN IF(` | Começa uma decisão |
| `NOT ISBLANK(MesAtual)` | Só continua se existe um único mês no contexto. No cartão de total (todos os meses) não existe, e a medida devolve vazio |
| `&& MesAtual > 1` | `&&` é "e". Janeiro não tem mês anterior, então fica vazio |
| `CALCULATE([Faturamento Médio por Dia], ...)` | Calcula a média diária, mas com outro filtro de data |
| `ALL('gold dim_data')` | **Esquece** o filtro de data atual (senão ficaria preso em março) |
| `'gold dim_data'[ano_venda] = AnoAtual` | Aplica o mesmo ano |
| `'gold dim_data'[mes_venda] = MesAtual - 1` | Aplica o mês anterior |

Filtros de loja, categoria etc. **continuam valendo**, porque o `ALL` só atinge a `dim_data`. *Conferência:* em Fev mostra 6.473 (a média de janeiro).

```DAX
Variação % Média Diária =
DIVIDE([Faturamento Médio por Dia] - [Média Diária Mês Anterior], [Média Diária Mês Anterior])
```
(atual − anterior) ÷ anterior. *Conferência:* Fev +17,7% · Mar −30,1% · Abr +13,5% · Mai +12,5%. Janeiro fica vazio.

```DAX
Situação do Mês =
VAR UltimaData = MAX('gold dim_data'[data_venda])
RETURN
    IF(
        UltimaData < EOMONTH(UltimaData, 0),
        "Parcial (até " & FORMAT(UltimaData, "DD/MM") & ")",
        "Completo"
    )
```
| Linha | O que faz |
|---|---|
| `MAX(...[data_venda])` | Última data de venda no contexto |
| `EOMONTH(UltimaData, 0)` | Último dia **do mesmo mês** (31/05, por exemplo) |
| `UltimaData < EOMONTH(...)` | Se a última venda é antes do fim do mês, o mês está incompleto |
| `"Parcial (até " & FORMAT(UltimaData, "DD/MM") & ")"` | `&` junta textos. Resultado: `Parcial (até 15/05)` |
| `"Completo"` | Caso contrário |

Só faz sentido com **um mês** no contexto (no eixo do gráfico, tooltip ou segmentação). Sem filtro de mês, a última data é 15/05 e ela diria "Parcial".

**Coluna calculada `Mês (PT)`** (em `dim_data`):
```DAX
Mês (PT) =
SWITCH('gold dim_data'[mes_venda], 1, "Jan", 2, "Fev", 3, "Mar", 4, "Abr", 5, "Mai", ...)
```
`SWITCH` compara o número do mês com cada valor e devolve o texto da primeira correspondência. Ela traduz os meses (que vinham em inglês do Python). Para a ordem correta é preciso marcar **Classificar por coluna → `mes_venda`**.

*Opcionais (não implementadas): `Faturamento Mês Anterior` e `Variação % vs Mês Anterior` seguem a mesma lógica da média, mas com o total do mês. Em maio mostrariam −44%, que é enganoso. Para o minicurso, vale usá-las justamente como exemplo de "métrica que engana".*


### 7.4 Pasta `Participação`

```DAX
% do Faturamento Total =
DIVIDE(
    [Faturamento Total],
    CALCULATE([Faturamento Total], ALLSELECTED('gold dim_produto'))
)
```
| Linha | O que faz |
|---|---|
| `[Faturamento Total]` | Numerador: o faturamento do produto da linha |
| `CALCULATE(..., ALLSELECTED('gold dim_produto'))` | Denominador: o faturamento com o filtro **da linha** (o produto individual) removido, mas mantendo os filtros que vêm de fora da tabela: `status_produto`, segmentadores de categoria, loja e data |
| `DIVIDE` | Divide com segurança |

*Conferência (com o filtro de página `status_produto = ATIVO`, seção 8.3):* Produto 074 = 12.702,90 ÷ 498.170,29 = **2,5%**, o mesmo valor da primeira linha de `% Acumulado Produtos`, e a linha de total fecha em **100%**.

> **Por que `ALLSELECTED` e não `ALL`?** A primeira versão usava `ALL('gold dim_produto')`. O `ALL` remove **todos** os filtros da tabela de produtos, inclusive `status_produto = ATIVO`. Resultado: o denominador continuava sendo 611.562,55 (com inativos) e o `% Fat.` do produto 074 saía 2,1%, enquanto `% Acumulado Produtos` (que já usava `ALLSELECTED`) saía 2,5% na mesma linha, e o total da coluna fechava em 81,5%. Com `ALLSELECTED`, as três medidas da pasta `Participação` seguem a mesma regra: "participação dentro do que está selecionado".
>
> *Atenção:* se um dia o visual receber um filtro Top N de produtos, o `ALLSELECTED` passará a tratar só esses produtos como total. E se você quiser "participação no total de produtos ativos da empresa, mesmo com uma categoria filtrada", use `ALLEXCEPT('gold dim_produto', 'gold dim_produto'[status_produto])` no lugar do `ALLSELECTED`.

```DAX
Ranking Produto =
RANKX(
    ALLSELECTED('gold dim_produto'[nome_produto], 'gold dim_produto'[categoria]),
    [Faturamento Total],
    ,
    DESC,
    DENSE
)
```
| Parte | Significado |
|---|---|
| `RANKX(tabela, expressão, ...)` | Calcula a posição de cada linha dentro de uma lista |
| `ALLSELECTED(nome_produto, categoria)` | A lista de produtos a ranquear: todos os que sobraram **depois das segmentações**, ignorando só o filtro da linha atual |
| `[Faturamento Total]` | O critério do ranking |
| `,` (vazio) | Parâmetro "valor" não usado |
| `DESC` | Do maior para o menor (1º = maior faturamento) |
| `DENSE` | Empates não pulam posições (1, 2, 2, 3) |

Uso: a tabela Top 10 tem o filtro "Ranking Produto ≤ 10". *Conferência:* Produto 074 = 1º, Produto 060 = 10º.

```DAX
% Acumulado Produtos =
VAR FatAtual = [Faturamento Total]
VAR Tab =
    ADDCOLUMNS(
        ALLSELECTED('gold dim_produto'[nome_produto], 'gold dim_produto'[categoria]),
        "@Fat", [Faturamento Total]
    )
VAR Acumulado = SUMX(FILTER(Tab, [@Fat] >= FatAtual), [@Fat])
VAR Total = SUMX(Tab, [@Fat])
RETURN
    DIVIDE(Acumulado, Total)
```
| Linha | O que faz |
|---|---|
| `VAR FatAtual = [Faturamento Total]` | Faturamento do produto da linha atual |
| `VAR Tab = ADDCOLUMNS(...)` | Monta uma **tabela virtual** com todos os produtos e acrescenta a coluna `@Fat` (faturamento de cada um). O `@` é só parte do nome |
| `FILTER(Tab, [@Fat] >= FatAtual)` | Mantém os produtos que faturaram **tanto quanto ou mais** que o atual (ele e os que estão acima no ranking) |
| `SUMX(..., [@Fat])` | Soma o faturamento desses produtos: o acumulado até a linha atual |
| `VAR Total = SUMX(Tab, [@Fat])` | Soma de todos os produtos |
| `DIVIDE(Acumulado, Total)` | Fração acumulada |

*Conferência:* com o filtro `status_produto = ATIVO`: 1º = 2,5% · 5º = 11,3% · 10º = **21,5%**. Sem esse filtro (todos os produtos): 1º = 2,1% · 5º = 9,5% · 10º = 17,9%.



---

## 8. O dashboard atual e os ajustes recomendados

![Dashboard atual](imagens/dashboard.png)

| Visual | Medidas |
|---|---|
| Cartões | Qtd Vendas, Faturamento Total, Ticket Médio, Qtd Itens Vendidos, Desconto Total |
| Top 10 | Ranking Produto (coluna *Rk* e filtro), % do Faturamento Total (*% Fat.*), % Acumulado Produtos (*% Acum.*), Faturamento Total, Qtd Itens Vendidos |
| Faturamento por Mês | Colunas: Faturamento Total · Linha: Faturamento Médio por Dia |

### 8.1 Ajustes recomendados
| # | O que se vê | Ajuste |
|---|---|---|
| 1 | **Meses fora de ordem** (Jan, Fev, Abr, Mar, Mai): o visual está ordenado por valor | Mais opções (⋯) do visual → *Classificar eixo* → `Mês (PT)` → *Classificar em ordem crescente*. Confirme também *Classificar por coluna* na `Mês (PT)` |
| 2 | **Linha suavizada** mostra uma "queda" suave que não existe entre pontos | *Formatar → Linhas → Tipo de linha → Linha reta*, ligue os marcadores |
| 3 | **Eixo da linha começa em 3 mil**, o que exagera as variações | Defina o mínimo do eixo secundário em 0, ou deixe o eixo oculto e mantenha os rótulos |
| 4 | **Linha "Total" da Top 10** mostra Rk "1", 100% e 498.170,29 (total geral, não o das linhas visíveis) | *Formatar → Totais* → desligar |
| 5 | **Coluna 1** vazia na tabela `medidas` | **Ocultar**, sem excluir: na *Visão de Modelo* (ou no painel Dados), botão direito em `Coluna 1` → **Ocultar na visualização de relatório**. A tabela passa a aparecer só com as medidas. Para excluir de verdade, a coluna veio da opção *Inserir dados*, então a remoção é no Power Query (**Transformar dados** → consulta `medidas` → botão direito na coluna → **Remover** → *Fechar e aplicar*). Salve uma cópia do `.pbix` antes |
| 6 | **Pizza**: nome das formas de pagamento | Resolvido: a legenda identifica cada forma e os rótulos trazem valor e porcentagem |
| 7 | **Rótulos sobrepostos** no gráfico mensal (3.740 sobre 116 Mil) | Rótulos da linha acima do ponto; ou só nas colunas e a linha no tooltip |


### 8.2 Checklist de edição visual (passo a passo)
O dado já está certo; o objetivo agora é o dashboard ser **lido em poucos segundos**. Compare o [`dashboard_inicial.png`](imagens/dashboard_inicial.png) com o [`dashboard.png`](imagens/dashboard.png) e siga a ordem:

1. **Ordem de leitura.** Cartões no topo (números-chave), tendência no meio (gráfico mensal), detalhe embaixo ou ao lado (Top 10, categoria, loja, pagamento).
2. **Tema e cores.** *Exibição → Temas* para trocar a paleta de todo o relatório de uma vez. Use poucas cores e o mesmo significado de cor em todos os visuais.
3. **Alinhamento.** Selecione vários visuais com Ctrl + clique → *Formato → Alinhar* e *Distribuir horizontalmente/verticalmente*, para margens e tamanhos iguais.
4. **Títulos claros.** *Formatar → Geral → Título*: diga o que o visual mostra ("Faturamento por Forma de Pagamento"), com fonte e tamanho consistentes.
5. **Rótulos legíveis.** Ligue rótulos de dados onde ajudam, evite sobreposição e use unidades (Mil, %) iguais entre os visuais.
6. **Honestidade do gráfico.** Linha reta, eixo começando em 0 e meses em ordem cronológica (ajustes 1 a 3 da seção 8.1).
7. **Limpeza.** Desligue o total da Top 10 (ajuste 4 da 8.1); oculte a "Coluna 1" da tabela `medidas` (ajuste 5).
8. **Interações.** Clique numa barra e veja o resto reagir. Se algum visual não deve ser filtrado por outro: *Formato → Editar interações*.
9. **Teste final.** Veja o relatório em tela cheia, limpe as segmentações e confira se os cartões batem com os números esperados **com o filtro de página `status_produto = ATIVO`**: Faturamento Total 498,17 Mil, Qtd Vendas 704, Ticket Médio 707,63, Qtd Itens 6,24 Mil e Desconto Total 15,46 Mil. Sem o filtro de página (todos os produtos) seriam 611,56 Mil, 743, 823,10, 7,72 Mil e 19,35 Mil.

### 8.3 Fundo da página e filtros no topo
O objetivo é dar ao dashboard uma moldura que agrupe os visuais por tipo de medida e abrir espaço, no topo, para os filtros.

**Fundo: "Tela de fundo" ou "Papel de parede"?** Use a **Tela de fundo**.
- **Tela de fundo** (*Formato da página → Tela de fundo*) é a imagem que fica atrás dos visuais, **dentro da área da página**. É onde a imagem deste projeto vai.
- **Papel de parede** é a área **fora** da página, que aparece quando a janela é maior que a tela do relatório. Deixe uma cor lisa parecida com o fundo (por exemplo `#EADBF8`) para não aparecer uma borda diferente.

**Passo a passo**
1. Selecione a página (clique num espaço vazio) → **Formato → Configurações de tela**: tipo **16:9** e tamanho **1920 x 1080 (Full HD)**. A imagem tem exatamente esse tamanho.
2. **Formato → Tela de fundo → Imagem → Procurar** e escolha [`powerbi/fundo_dashboard_1920x1080.png`](../powerbi/fundo_dashboard_1920x1080.png). Ajuste da imagem: **Ajustar**; **Transparência: 0%**. (Os nomes dos botões podem variar um pouco conforme a versão do Power BI.)
3. **Formato → Papel de parede**: cor lisa próxima de `#EADBF8`, transparência 0%.
4. Posicione cada visual dentro do seu quadro branco, com a tabela abaixo. Selecione o visual → **Formato → Geral → Propriedades** (posição e tamanho) e digite os valores.
5. Título do relatório: caixa de texto em **branco**, sobre a faixa escura do topo (`X=32, Y=8, L=1100, A=48`).
6. Para os visuais combinarem com os quadros, deixe o fundo de cada visual **branco ou transparente** e as bordas arredondadas.

Cada quadro traz uma etiqueta com o **grupo de medidas** que ele mostra (pasta da tabela `medidas`):

| Etiqueta | Quadro | Medidas (seção 7) |
|---|---|---|
| **FILTRO · PERÍODO** e **FILTRO · CIDADE** | Dois cartões separados no topo | — |
| **BÁSICAS** | Cartões e gráficos por categoria, loja e forma de pagamento | Faturamento Total, Qtd Vendas, Ticket Médio, Qtd Itens Vendidos, Desconto Total |
| **PARTICIPAÇÃO** | Top 10 produtos | Ranking Produto, % do Faturamento Total, % Acumulado Produtos |
| **EVOLUÇÃO MENSAL** | Gráfico por mês | Faturamento Médio por Dia, Variação % Média Diária, Situação do Mês |

**Posições (em pixels, na página 1920 x 1080)**

| Visual | X | Y | Largura | Altura |
|---|---|---|---|---|
| Segmentação **Período** (intervalo de datas) | 44 | 116 | 416 | 48 |
| Segmentação **Cidade da loja** (lado a lado) | 508 | 116 | 1368 | 48 |
| 5 cartões (esquerda) | 44 | 236, 400, 564, 728, 892 | 336 | 144 |
| Top 10 produtos | 428 | 236 | 800 | 396 |
| Forma de pagamento | 428 | 692 | 800 | 344 |
| Faturamento por mês | 1276 | 236 | 600 | 224 |
| Por loja | 1276 | 520 | 600 | 264 |
| Por categoria | 1276 | 844 | 600 | 192 |

O cabeçalho tem 64 px de altura e os filtros ficam em **dois cartões separados** de 76 px (período à esquerda, cidade à direita). Com isso, a área dos gráficos ganha cerca de 44 px de altura, e o gráfico de lojas (10 barras) passa de 208 para 264 px. Se mesmo assim aparecer barra de rolagem nele, reduza a fonte do eixo ou desligue o título interno do visual.

![Guia de posições do fundo](imagens/fundo_dashboard_guia_posicoes.png)

*A imagem acima é só um mapa: os retângulos vermelhos mostram a área útil de cada visual. O fundo de verdade é `powerbi/fundo_dashboard_1920x1080.png`. A imagem é gerada por um script e pode ser refeita se o layout mudar.*

**Filtros do dashboard: duas segmentações no topo e um filtro de página**

*Segmentações no topo (quem usa o relatório clica):*
1. **Período** (`'gold dim_data'[data_venda]`, estilo *Entre*, de 01/01/2026 a 15/05/2026). Permite recortar qualquer intervalo (um mês, uma semana, o trecho parcial de maio) sem depender de clicar numa barra, e mostra o recorte escolhido de forma explícita.
2. **Cidade da loja** (`'gold dim_loja'[cidade]`, estilo *Lado a lado*). As 10 lojas ficam em 7 cidades, número que cabe em uma linha no topo. Permite comparar cidades no Top 10 e na evolução mensal ("O Produto 074 é o primeiro em todas as cidades?", seção 9.4) e manter a seleção visível, o que o clique numa barra não faz. Se algum nome quebrar em duas linhas (como "BELO HORIZONTE"), reduza a fonte para 14.

*Filtro de página (a regra fixa da análise, **não** é segmentação):* **`status_produto` = ATIVO**. Passo a passo:
1. Abra o **Painel de filtros** (*Exibição → Painel de filtros*) e arraste `'gold dim_produto'[status_produto]` para **Filtros nesta página**.
2. Em *Filtragem básica*, marque só **ATIVO**.
3. Opcional: clique no cadeado do filtro para **bloqueá-lo**, assim ninguém o altera por engano em modo de leitura.

**Por que filtro de página e não segmentação (e por que é a conduta adequada):**
- **É uma premissa de negócio, não uma exploração.** Produto inativo não faz parte do universo que se quer analisar. Segmentações servem para o público explorar; premissas devem estar fixas.
- **Vale para todos os visuais ao mesmo tempo.** Cartões, gráficos e Top 10 analisam o mesmo conjunto de produtos, então não surgem números que não fecham entre si (como o `% Fat.` e o `% Acum.` divergindo).
- **Evita erro de leitura.** Com uma segmentação, bastaria alguém clicar em "Todos" para os números mudarem sem que o leitor perceba por quê.
- **Mantém a tela limpa.** O topo fica para os filtros que o leitor realmente usa.
- **Deve ser comunicada.** Fixar o filtro é correto desde que a premissa apareça para quem lê: acrescente uma frase no relatório (por exemplo, no rodapé: "Considera apenas produtos ativos").

**Efeito nos números (conferência):** o conjunto tem 65 produtos ativos e 15 inativos.

| Cartão | Com o filtro de página (ATIVO) | Sem filtro (todos) |
|---|---|---|
| Faturamento Total | 498.170,29 | 611.562,55 |
| Qtd Vendas | 704 | 743 |
| Ticket Médio | 707,63 | 823,10 |
| Qtd Itens Vendidos | 6.239 | 7.716 |
| Desconto Total | 15.461,78 | 19.349,86 |

Todas as medidas da pasta `Participação` usam `ALLSELECTED` (seção 7.4), que **respeita** o filtro de página, então o `% do Faturamento Total` fecha em 100% com ele. Se você comparar com versões antigas do dashboard ou com o `.pbix` sem o filtro, lembre que os totais eram os da coluna da direita.

### 8.4 Visão final do dashboard (resultado do layout da seção 8.3)

![Visão final do dashboard](imagens/dashboard_final.png)

Esta é a página montada com o fundo, os dois filtros no topo (**Período** e **Cidade da loja**) e os visuais nas posições da seção 8.3. Use a imagem como referência de "como deve ficar" ao final da edição visual.

**Conferência: todos os visuais fecham com o filtro ATIVO na página e as medidas filtrando vendas finalizadas.** O filtro de página `status_produto = ATIVO` está valendo para a página inteira, e os números batem:

| Visual | Valor na página |
|---|---|
| Qtd Total de Vendas | 704 |
| Desconto Total | 15.462 |
| Qtd Itens Vendidos | 6.239 (aparece como "6 Mil") |
| Ticket Médio | 707,63 |
| Faturamento Total | 498.170 |
| Ranking de produtos (linha de total) | 498.170,29 e 6.239 itens |
| Pizza, Mês, Loja e Categoria | cada gráfico soma cerca de 498 mil |

Se um cartão ou gráfico mostrar 612 mil, o filtro ATIVO está só em um visual: arraste `status_produto` para **Filtros nesta página**.

Pontos ainda visíveis na imagem, para ajustar se quiser:
- Os meses aparecem fora de ordem (Jan, Fev, Abr, Mar, Mai). Classifique o eixo por `Mês (PT)` em ordem crescente (ajuste 1 da seção 8.1).
- O título do cartão está escrito "Tiket Médio" e deve ser "Ticket Médio".
- No gráfico mensal, os rótulos da linha (3740, 4401...) ficam sobre as colunas e o eixo da direita começa em 3.000 (ajustes 3 e 7 da seção 8.1).

---

## 9. Sugestões de visualizações e análises

Os números abaixo foram recalculados a partir dos CSVs e batem com o dashboard.

### 9.1 Tabela de evolução mensal (a mais didática)
Matriz com **Mês (PT)** nas linhas e as medidas nas colunas:

| Mês | Faturamento Total | Dias com Vendas | Média Diária | Média Mês Anterior | Variação % | Situação |
|---|---|---|---|---|---|---|
| Jan | 115.948 | 31 | 3.740 | | | Completo |
| Fev | 123.226 | 28 | 4.401 | 3.740 | +17,7% | Completo |
| Mar | 95.332 | 31 | 3.075 | 4.401 | −30,1% | Completo |
| Abr | 104.756 | 30 | 3.492 | 3.075 | +13,5% | Completo |
| Mai | 58.909 | 15 | 3.927 | 3.492 | +12,5% | Parcial (até 15/05) |

*Formatação:* ícones ou cor condicional (verde/vermelho) na coluna Variação %.
*Leitura:* **março foi o pior ritmo** (−30,1%), e abril e maio recuperaram. O total de maio parecia uma queda de −44%, mas o ritmo diário subiu.
*Pergunta para a turma:* por que o total engana aqui e a média não?

### 9.2 Cartões de contexto com segmentação de mês
Uma segmentação por `Mês (PT)` + cartões de **Faturamento Médio por Dia**, **Dias com Vendas** e **Situação do Mês**. Ao escolher "Mai", o aviso "Parcial (até 15/05)" aparece e a pessoa entende o porquê do total menor.

### 9.3 Curva ABC (Pareto) dos produtos
Gráfico de **colunas e linha**: eixo X = `nome_produto` (ordenado por Faturamento Total decrescente), colunas = Faturamento Total, linha (eixo secundário, 0–100%) = `% Acumulado Produtos`.

*O que os dados mostram:*
- O Top 10 soma **21,5%** do faturamento. São necessários **27 produtos (de 65) para 50%** e **48 para 80%**.
- O maior produto (Produto 074) vale 2,5%, e o menor, 0,87% (percentuais sobre os produtos ativos; sem o filtro de página, o maior vale 2,1% e o menor, 0,59%).
- **A regra 80/20 não vale aqui.** As vendas são pulverizadas, o que é uma descoberta para discutir (o catálogo é equilibrado, sem produtos-estrela).

### 9.4 Interação: o Top 10 muda por loja, categoria ou mês?
Como `Ranking Produto` e as duas porcentagens respeitam as segmentações (por usar `ALLSELECTED`), **clicar numa barra de loja, categoria ou mês recalcula o Top 10**.
*Perguntas:* "O Produto 074 é o primeiro em todas as lojas?" "Qual é o Top 10 de Alimentos?" *Atenção:* ao filtrar uma categoria, o ranking passa a ser dentro dela.

### 9.5 Participação por categoria e por loja
- **Por categoria:** use `% do Faturamento Total` num gráfico de barras por `categoria`. Funciona porque o `ALLSELECTED('gold dim_produto')` do denominador remove o filtro da categoria da barra (mantendo status, segmentadores, loja e data), e cada barra vira "categoria ÷ total selecionado".
- **Por loja:** a mesma medida **não serve** (o denominador manteria o filtro da loja e daria 100% em todas). Exercício: criar `% do Faturamento Total (Loja)` trocando `ALLSELECTED('gold dim_produto')` por `ALLSELECTED('gold dim_loja')`.

*O que os dados mostram:* Alimentos 30,6% · Limpeza 15,8% · Padaria 14,6% · Higiene 11,9% · Bebidas 11,8% · Hortifruti 11,2% · Açougue 4,1%. As lojas variam de 8,3% (Loja 10) a 11,4% (Loja 01).

### 9.6 Dica de ferramenta (tooltip) personalizada
Crie uma página de tooltip com **Faturamento Médio por Dia**, **Variação % Média Diária** e **Situação do Mês** e associe ao gráfico mensal. Ao passar o mouse na coluna de maio, aparecem o aviso e a variação.

### 9.7 Qualidade dos dados: o que falta para uma análise correta
Isto não usa as medidas atuais, mas é a análise mais importante para discutir:
- As vendas canceladas (R$ 220,7 mil, 26,5% do total) ficam de fora do faturamento, porque as medidas básicas filtram `status_venda = "FINALIZADA"`. Os R$ 225,6 mil em pagamentos pendentes continuam entrando.
- *Exercício:* criar `Faturamento Cancelado` (a mesma medida com `"CANCELADA"`) e comparar com o `Faturamento Total`, vendo o impacto no ticket médio e no ranking.


### 9.8 Como escolher o gráfico (pergunta → visual)
Comece sempre pela **pergunta de negócio**, depois escolha o gráfico.

| Pergunta | Visual | Exemplo no dashboard | Cuidado |
|---|---|---|---|
| Quanto? (um número) | Cartão | Faturamento Total, Ticket Médio | Dê contexto (período, filtro) |
| Como evolui no tempo? | Colunas e linha | Faturamento por Mês | Meses em ordem cronológica; eixo honesto |
| Quem é o maior e o menor? | Barras (horizontais para nomes longos) | Por categoria e por loja | Ordene do maior para o menor |
| Quanto de cada parte do total? | Pizza | Forma de pagamento | No máximo 5 fatias, com nomes e % |
| Quais itens e seus números exatos? | Tabela | Top 10 produtos | Poucas colunas; destaque o ranking |
| Os poucos itens concentram o resultado? | Colunas + linha de % acumulado (Pareto) | Curva ABC (9.3) | Explique a linha de acumulado |

Como ler um visual: (1) identifique a pergunta que ele responde, (2) escreva a **conclusão em uma frase** (por exemplo, "Alimentos concentra 30,6% do faturamento"), (3) clique num filtro e veja como a resposta muda. Feche com a seção 10 (pontos de atenção).

---

## 10. Pontos de atenção encontrados na revisão

Estes itens foram observados ao revisar o projeto e valem uma reflexão, porque são situações reais de análise de dados. A coluna *Situação* indica o que já foi tratado no dashboard atual.

| # | Ponto | Situação |
|---|---|---|
| 1 | **Vendas canceladas.** 257 das 1.000 vendas estão `Cancelada` (R$ 220,7 mil) | Tratado nas medidas básicas, que filtram `FINALIZADA` (seção 7.1) |
| 2 | **Pagamentos pendentes.** 267 das 1.000 linhas de `pagamentos.csv` estão `Pendente` (R$ 225,6 mil) | Em aberto |
| 3 | **Maio é um mês parcial** (vendas de 01 a 15/05). O total de maio parece uma queda de 44% | Tratado com as medidas de média diária e `Situação do Mês` |
| 4 | **Ordem dos meses.** O gráfico ordena por valor (Jan, Fev, Abr, Mar, Mai) | **Em aberto no dashboard.** Veja a seção 8.1 |
| 5 | **Meses em inglês** (`JANUARY`...) vindos do `strftime("%B")` | Tratado com a coluna `Mês (PT)` |
| 6 | **Total da tabela Top 10** mostra o total da empresa (498.170,29 e 100%), não o das 10 linhas | Em aberto: desligar totais |
| 7 | **Pizza sem nomes** das formas de pagamento | Tratado: legenda e rótulos com valor e percentual |
| 8 | **Sem segmentações** (ano, loja, categoria) | Em aberto |
| 9 | **Linha suavizada e eixo truncado** no gráfico mensal exageram as oscilações | Em aberto |

---

## 11. Solução de problemas
| Sintoma | Causa provável | O que fazer |
|---|---|---|
| "Coluna ou medida não encontrada" | Nome diferente de tabela/medida | Digite `'` ou `[` no editor para escolher da lista |
| Meses fora de ordem | Visual ordenado por valor ou falta *Classificar por coluna* | Ajuste 1 da seção 8.1 |
| `Variação % Média Diária` vazia em janeiro | Correto: não há mês anterior | Nada |
| `Situação do Mês` diz "Parcial" no cartão geral | Sem mês no contexto, a última data é 15/05 | Use só com um mês selecionado |
| Ranking diferente do esperado | Filtro de categoria/loja ativo (ranking respeita segmentações) | Limpe as segmentações |
| `Rk` e `% Acum.` com valores estranhos | Tabela com colunas além de `nome_produto` e `categoria` | Mantenha só essas duas de agrupamento |
| `Expression.SyntaxError: Esperava-se o token Eof` ao trocar a origem | Caminho colado sem `Parquet.Document(File.Contents("..."))`, sem aspas ou sem `.parquet` | Use `= Parquet.Document(File.Contents("C:\CAMINHO\DO\PROJETO\data\gold\<arquivo>.parquet"))` (seção 6.1) |
