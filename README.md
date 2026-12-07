# Financiamento de veículo no Brasil em 2026 — Tabela Price

Parcela mensal do **financiamento de veículo** (Tabela Price) para 5 faixas de preço, 4 prazos e entrada de 20%, à taxa de **1,49% a.m.** (19,4% a.a.), com o **total pago** e os **juros totais** de cada combinação.

**Resposta curta:** financiar R$ 100.000 em 48 meses custa **R$ 2.344,99/mês** e **R$ 112.559,35 no total** — R$ 32.559,35 de juros. Encurtar para 24 meses sobe a parcela para R$ 3.989,29 mas corta os juros para R$ 15.742,99. Aumentar a entrada de 20% para 40% corta a parcela em 25%.

**Versão em página:** https://jhonnysabino.github.io/financiamento-de-veiculo-brasil/

| Preço do carro | 24 meses | 36 meses | 48 meses | 60 meses |
|---:|---:|---:|---:|---:|
| R$ 50.000 | R$ 1.994,65 | R$ 1.443,69 | R$ 1.172,49 | R$ 1.013,13 |
| R$ 80.000 | R$ 3.191,43 | R$ 2.309,90 | R$ 1.875,99 | R$ 1.621,00 |
| R$ 100.000 | R$ 3.989,29 | R$ 2.887,38 | R$ 2.344,99 | R$ 2.026,26 |
| R$ 120.000 | R$ 4.787,15 | R$ 3.464,85 | R$ 2.813,98 | R$ 2.431,51 |
| R$ 150.000 | R$ 5.983,94 | R$ 4.331,07 | R$ 3.517,48 | R$ 3.039,38 |

Parcela mensal em reais, entrada de 20%, taxa de 1,49% a.m. (19,4% a.a.).

## O que a tabela mostra

- **Prazo curto economiza juros:** 24 meses em R$ 100.000 custa R$ 15.742,99 de juros; 60 meses custa R$ 41.575,33 — 2,6x mais.
- **A parcela cai ~40% de 24 para 60 meses** (R$ 3.989,29 → R$ 2.026,26), mas o custo total sobe R$ 25.832,34.
- **A entrada é a alavanca mais barata:** cada 10 pontos percentuais a mais de entrada cortam a parcela em 10% e os juros na mesma proporção, sem alongar o prazo.
- **A taxa importa mais que o prazo:** a 2,49% a.m. a parcela de R$ 100.000 em 48 meses sobe para R$ 2.775,96 — R$ 430,97 a mais por mês que a 1,49% a.m.

## Como a conta é feita

Parcela mensal pela **Tabela Price** (sistema francês): `PMT = PV × i × (1+i)^n / ((1+i)^n − 1)`, onde `PV` é o valor financiado (preço menos entrada), `i` é a taxa mensal e `n` é o número de parcelas. Total pago = parcela × n. Juros totais = total pago − valor financiado.

A taxa de 1,49% a.m. é uma referência de mercado para financiamento de veículo novo em 2026; o seu banco pode oferecer mais ou menos. A entrada de 20% é a referência mínima usual; algumas financeiras exigem 30%.

**Fontes:** fórmula da Tabela Price (sistema francês de amortização). Os valores de taxa e entrada são referências de exemplo — confirme as condições com a sua financeira.

## Dados abertos

A tabela completa está em [`dados/financiamento-veiculo-2026.csv`](dados/financiamento-veiculo-2026.csv) com as colunas:

```
preco_veiculo_reais, entrada_percentual, valor_financiado_reais, prazo_meses, taxa_juros_am, parcela_mensal_reais, total_pago_reais, juros_totais_reais, pagina
```

Você pode usar os dados citando a fonte: **Moedux — Financiamento de veículo no Brasil (2026), https://github.com/jhonnysabino/financiamento-de-veiculo-brasil**.

## Calcule com os seus números

Ajuste preço, entrada, taxa e prazo na calculadora: https://www.moedux.com/calculadoras/financiamento-veiculo?utm_source=github&utm_medium=repo&utm_campaign=financiamento-veiculo-2026

Depois de saber a parcela, o próximo problema é se ela cabe no seu mês: a prévia do Mar Vermelho mostra em que data o seu saldo chega a zero com essa parcela como Saída mensal — https://www.moedux.com/previa-mar-vermelho?utm_source=github&utm_medium=repo&utm_campaign=financiamento-veiculo-2026

## Licença

Dados e texto: CC BY 4.0 — use, adapte e cite a fonte. https://creativecommons.org/licenses/by/4.0/
path: /opt/data/cache/scratch/scratchpad/financiamento-de-veiculo-brasil/README.md