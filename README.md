# Análise de Risco e Retorno de uma Carteira de Ações da B3

Projeto educacional em Python que analisa cinco ações brasileiras entre dezembro de 2021 e dezembro de 2026 e compara a carteira com o Ibovespa e com a Selic.

## Pergunta do Projeto

Uma carteira diversificada de ações da B3 compensou o risco em relação ao Ibovespa e à renda fixa?

## Dados

- Ações: PETR4, VALE3, ITUB4, WEGE3 e ABEV3.
- Fonte: preços de fechamento ajustados (dividendos e desdobramentos), obtidos pelo Yahoo Finance com a biblioteca yfinance.
- Referência: Ibovespa (^BVSP) e Selic fixa de 13,75% ao ano.
- Período: 01/12/2021 a 06/12/2026.

## Metodologia

1. Cálculo do retorno diário de cada ação e do Ibovespa.
2. Carteira de pesos iguais: média dos retornos diários das cinco ações.
3. Retorno acumulado, volatilidade anualizada (desvio padrão diário vezes a raiz de 252) e matriz de correlação.
4. Índice de Sharpe: (retorno anual menos Selic) dividido pela volatilidade anual.
5. Drawdown máximo: maior queda do pico até o fundo.

## Resultados

| Medida | Resultado |
| --- | --- |
| Ibovespa, retorno acumulado | 1,69 (alta de cerca de 69%) |
| Carteira de pesos iguais, retorno acumulado | cerca de 2,38 |
| Petrobras, retorno acumulado | 4,77 |
| Itaú, retorno acumulado | 2,82 |
| WEG, retorno acumulado | 1,70 |
| Ambev, retorno acumulado | 1,35 |
| Vale, retorno acumulado | 1,25 |
| Volatilidade anual da carteira | cerca de 16% |
| Retorno anual da carteira | cerca de 18% |
| Sharpe da carteira | 0,29 |
| Drawdown máximo da carteira | cerca de menos 17% |

Sharpe por ação: Petrobras 0,72, Itaú 0,41, WEG 0,05, Vale menos 0,17 e Ambev menos 0,22.

## Principais Conclusões

- A carteira de pesos iguais superou o Ibovespa, mas o resultado dependeu muito da Petrobras.
- Itaú e Ambev formaram o par mais correlacionado (0,40), e Petrobras e WEG o menos correlacionado (0,07), o que mostra o benefício da diversificação.
- A volatilidade da carteira (cerca de 16%) ficou abaixo da média das ações individuais.
- Vale e Ambev renderam menos que a Selic no período, então o risco não compensou.
- O Sharpe da carteira (0,29) é baixo: com a Selic alta, o retorno extra sobre a renda fixa foi pequeno para o risco assumido.

## Limitações

- A Selic foi tratada como taxa fixa, mas variou ao longo dos cinco anos.
- A carteira com média diária equivale a rebalancear todo dia, o que tende a inflar o retorno acumulado.
- Os ajustes de dividendos e desdobramentos vêm do Yahoo Finance e não foram conferidos manualmente.
- Cinco ações e cinco anos são uma amostra pequena.

Aviso: este estudo é educacional e não é recomendação de investimento. Desempenho passado não garante resultado futuro.
