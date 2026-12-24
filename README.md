# Análise de Vendas em Python

Projeto de portfólio em Python com pandas: análise de indicadores de vendas (faturamento, corte e avarias) a partir de uma base fictícia com 120 registros.

## O que foi feito

- Leitura e inspeção da base com pandas (`read_csv`, `head`, `shape`, `dtypes`)
- Criação da coluna `faturamento` (quantidade × preço unitário)
- Totais do período: faturamento, corte e avarias
- Ranking de faturamento por vendedor e por produto com `groupby`
- Gráfico de barras do faturamento por vendedor

## Principais resultados

- Faturamento total: R$ 57.403,40, com 510 unidades de corte e 306 de avarias
- Melhor vendedor: Bruno (R$ 15.699,40); último colocado: Diego (R$ 8.807,40)
- Produto que mais faturou: bolo de cenoura (R$ 19.296,90), quase o dobro do segundo colocado

## Como executar

Abra `analise_vendas.ipynb` no Google Colab ou Jupyter, envie `dados/vendas.csv` para o ambiente e execute as células em ordem.

## Tecnologias

Python, pandas, matplotlib
