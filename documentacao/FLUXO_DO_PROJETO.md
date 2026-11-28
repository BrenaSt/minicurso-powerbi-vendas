# Resumo do fluxo do projeto

> **Informações do minicurso**
> Minicurso proposto na disciplina de **Inteligência de Negócios (BI)** da **FAGEN**, pelo professor responsável **José Eduardo**. Curso de **Gestão da Informação** da **Universidade Federal de Uberlândia (UFU)**.  
> **Alunos responsáveis:** Brena Stephany, Jessica Lara, Ana Luiza, Diego Xavier e Camila Gomes.

> Versão completa, passo a passo: [`GUIA_DETALHADO_DO_PROJETO.md`](GUIA_DETALHADO_DO_PROJETO.md)

```
dados_brutos ──▶ pipeline_python ──▶ data/ (CSV e Parquet) ──▶ powerbi
 (6 CSVs)        (pandas + pyarrow)   bronze → silver → gold       (dashboard)
```

| Etapa | Pasta | O que acontece |
|---|---|---|
| 1. Origem | `dados_brutos/` | 6 CSVs (separador `;`): clientes, produtos, lojas, vendas, itens e pagamentos |
| 2. Tratamento e modelagem | `pipeline_python/` | **Bronze:** cópia fiel · **Silver:** limpeza e tipos · **Gold:** modelo estrela. Bronze e Silver gravam CSV; a Gold grava Parquet |
| 3. Arquivos gerados | `data/` | Subpastas `bronze/`, `silver/` e `gold/`, com 6 arquivos cada (`.csv` em bronze e silver, `.parquet` em gold) (já vem pronta no repositório; o notebook a regenera) |
| 4. Visualização | `powerbi/` | Power BI lê os 6 arquivos de `data/gold/` (tabelas `gold fato_vendas`, `gold dim_data` etc.) e mostra o dashboard |

## As três camadas em uma frase
- **Bronze:** os dados exatamente como vieram dos CSVs.
- **Silver:** os mesmos dados, limpos (textos padronizados, datas e números com tipo correto, `valor_bruto` e `valor_liquido` calculados).
- **Gold:** modelo estrela, com a `fato_vendas` no centro e 5 dimensões (cliente, produto, loja, data, forma de pagamento).

## O dashboard
Cinco cartões (vendas, faturamento, ticket médio, itens, desconto), quatro gráficos (por mês, categoria, loja e forma de pagamento) e uma tabela com o Top 10 de produtos (com % do faturamento e % acumulado). Os cálculos ficam na tabela `medidas`, em três pastas: **Basicas**, **Evolução Mensal** e **Participação**. Explicação linha a linha na seção 7 do [`GUIA_DETALHADO_DO_PROJETO.md`](GUIA_DETALHADO_DO_PROJETO.md).

## O que cada pessoa precisa ter na própria máquina
Python (com `pandas`, `numpy` e `pyarrow`), VSCode e Power BI Desktop. Quem só quer abrir o Power BI nem precisa rodar o pipeline, pois a pasta `data/` já está no repositório. Não há banco de dados nem senha: o pipeline gera a pasta `data/` e o Power BI lê os arquivos dela. Instruções completas no [`README.md`](../README.md).

## Pontos de atenção (detalhes no guia, seção 10)
Vendas canceladas entram no faturamento (26,5% do total) · maio é um mês parcial (tratado com média diária) · meses ainda ordenados por valor no gráfico · total do Top 10 mostra o total da empresa.
