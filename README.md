# LightGBM vale a pena em risco de crédito?

Em 29 mil empréstimos reais, LightGBM e XGBoost ganharam da regressão logística na validação e empataram com ela no ano seguinte.

![Resultado](images/hero.png)

## Problema
É comum trocar a regressão logística por um modelo de boosting porque ele pontua melhor na validação. **A vantagem sobrevive ao ano seguinte, e vale dinheiro?**

## Dados
29.096 empréstimos reais da LendingClub, de 36 meses, concedidos entre 2007 e 2011, todos encerrados (dados públicos, baixados pelo notebook). Os modelos aprendem com 2007–2010 e são testados em 2011. Entra só o que se sabe no dia do pedido.

## Resultados
| Modelo | AUC validação | AUC 2011 | KS 2011 | Inadimplência aprovando 77% | Retorno por US$ 100 |
|---|---|---|---|---|---|
| Regressão logística | 0,673 | **0,675** | 0,255 | **7,9%** | **9,20** |
| LightGBM | **0,686** | 0,675 | 0,259 | 8,2% | 9,02 |
| XGBoost | 0,685 | 0,674 | **0,260** | 8,3% | 8,96 |

- O LightGBM rende US$ 0,18 a menos que a logística a cada US$ 100 emprestados (intervalo bootstrap de 95%: −0,36 a −0,01).
- 48 configurações de LightGBM testadas: 43 ganhavam da logística em 2010 e só 2 em 2011, por no máximo 0,0003.
- Os três modelos previram 9,5% de inadimplência e a taxa real foi 10,6%: ordenam bem, mas precisam de recalibração antes de serem lidos como probabilidade.

## Conclusão
Nesta carteira eu manteria a regressão logística: mesmo resultado e mais fácil de explicar num comitê de crédito. Deixaria o LightGBM rodando ao lado e só trocaria se ele ganhasse por mais de um ano seguido.

## Limitações
Um só credor, um ano de teste, poucas variáveis. Com mais dados ou variáveis mais ricas, o boosting pode ganhar. Só os empréstimos aprovados são visíveis. Valores nominais, sem custo de captação.

## Tecnologias
Python · LightGBM · XGBoost · scikit-learn · pandas

## Como rodar
Abra `credit_boosting_vs_logistic.ipynb` no Google Colab e clique em "Executar tudo" (`pip install lightgbm xgboost` se precisar).

---
*Construído com apoio de IA; a pergunta de negócio, as decisões e as conclusões são minhas.*
