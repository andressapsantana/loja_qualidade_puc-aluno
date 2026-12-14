# 02 — Modelo de risco

## 1. Corte temporal

O modelo `risk-logreg-v1` (semente `20260615`, atributos `churn_lines`, `commit_frequency`, `size_loc` e `previous_defects`) utiliza divisão temporal estrita sobre as versões 1 a 20: versões **1 a 14** para treino, **15 a 17** para validação e **18 a 20** para teste final (`data_cut: 21`), com atributos disponíveis no fechamento da versão `v` e rótulo conhecido em `v+1`. Não se embaralha os registros aleatoriamente porque a ordem cronológica e evolutiva das versões define o comportamento real de degradação/manutenção, e informações de versões futuras (`v+1` ou posteriores ao corte de treino/validação) não podem entrar para evitar vazamento de dados (*data leakage*) e superestimação artificial de desempenho.

## 2. Métricas reportadas

| Conjunto | Matriz de confusão (TN, FP / FN, TP) | Precisão | Recall | F1 |
|---|---|---|---|---|
| Validação | TN=66, FP=42 / FN=15, TP=27 (n=150) | 0,3913 | 0,6429 | 0,4865 |
| Teste final | TN=75, FP=26 / FN=21, TP=28 (n=150) | 0,5185 | 0,5714 | 0,5437 |
| Linha de base (classe mais frequente) | TN=101, FP=0 / FN=49, TP=0 (n=150) | 0,0000 | 0,0000 | 0,0000 |

## 3. Interpretação das métricas

No teste final (`n=150`), o modelo obteve precisão de `0,5185` (cerca de 51,9% dos alertas positivos são positivos reais, com 26 falsos positivos e 28 verdadeiros positivos), recall de `0,5714` (captura 28 dos 49 casos positivos reais e deixa passar 21 falsos negativos) e F1 de `0,5437`, superando a validação (`F1 0,4865`, precisão `0,3913`, recall `0,6429`). A linha de base da classe mais frequente prevê apenas a classe majoritária negativa (`TN=101`, `FP=0`, `FN=49`, `TP=0`), resultando em precisão `0,0000` e recall `0,0000` para a classe positiva (nunca acerta um caso positivo). Os números do conjunto de teste (`18–20`) não foram usados para ajustar hiperparâmetros nem selecionar candidatos demonstrativos, preservando o teste como avaliação final não enviesada.

## 4. Escores dos candidatos: estimativa, não certeza nem culpa

| Candidato | Módulos alterados | Escore(s) | Acima do limiar 0,80? |
|---|---|---|---|
| CAND-A | Módulos do cenário beta (`cenario-beta`, incl. `estoque`/loja) | 0,091647 | Não |
| CAND-B | Módulos do cenário alfa (`cenario-alfa`, incl. `estoque`/loja) | 0,978231 | Sim |
| CAND-C | Módulos do cenário beta (`cenario-beta`, incl. `checkout`) | 0,999724 (em `checkout`) | Sim |

Os escores do `risk-logreg-v1` são estimativas estatísticas obtidas sobre dados sintéticos (`seed 20260615`), não representam probabilidade calibrada de defeito em produção nem provam relação de causalidade entre alterações e falhas. Um escore elevado (como `0,978231` no `CAND-B` ou `0,999724` em `checkout` no `CAND-C`) indica necessidade de priorizar inspeção, testes e revisão técnica daquele módulo/release, nunca certeza absoluta de falha nem julgamento ou avaliação individual sobre desenvolvedores.
