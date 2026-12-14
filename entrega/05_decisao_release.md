# 05 — Decisão de release

## Recomendação

| Candidato | Recomendação (liberar / bloquear / liberar com condições) | Evidência principal (ID) |
|---|---|---|
| CAND-A | liberar com condições | GATE-9be3c9970bc3486f94c71a53fbbe7dcb / RUN-df659eed703b44c89db9448b0caea897 |
| CAND-B | bloquear | GATE-c933df2e9bb54355a71f67a6f68e289f / RUN-1ea1b86e37ce4a68ae64edd13a5e65b6 |
| CAND-C | bloquear | GATE-5470997ad96a4efdb3a3034354a78792 / RUN-90f0b5d9686248898bee2d9c118a4fe |

**Candidato recomendado para a release (ou "nenhum"):** CAND-A (sujeito às condições e pendências pré-release listadas abaixo).

## Justificativa baseada em evidências

O **CAND-A** (`cenario-beta`, semente `20260615`, base tratada `DATA-e5869c0e5ddb4d10be2eee16439464ce`) atingiu estado **APROVADO** no Quality Gate (`GATE-9be3c9970bc3486f94c71a53fbbe7dcb`), obteve **84,42%** de cobertura na execução `RUN-df659eed703b44c89db9448b0caea897`, aprovou **10/10** testes obrigatórios e apresentou predição de risco abaixo do limiar (`0,091647` < `0,80`), além de 5 correções verificadas.

Já o **CAND-B** (`cenario-alfa`, semente `20260615`) obteve estado **BLOQUEADO** (`GATE-c933df2e9bb54355a71f67a6f68e289f`), com cobertura de **78,89%** em `RUN-1ea1b86e37ce4a68ae64edd13a5e65b6`, falhas em testes obrigatórios associadas ao defeito `BUG-003` e escore de risco elevado (`0,978231`). O **CAND-C** (`cenario-beta`, semente `20260615`), embora tenha atingido **84,42%** de cobertura em `RUN-90f0b5d9686248898bee2d9c118a4fe` e aprovado os testes obrigatórios, teve estado **BLOQUEADO** (`GATE-5470997ad96a4efdb3a3034354a78792`) porque o escore de risco no módulo `checkout` alcançou `0,999724` (acima do limiar `0,80`).

## Riscos residuais

Mesmo no **CAND-A** (`GATE-9be3c9970bc3486f94c71a53fbbe7dcb`), **15,58%** das linhas consideradas não foram cobertas na execução `RUN-df659eed703b44c89db9448b0caea897`, e o modelo `risk-logreg-v1` apresenta desempenho moderado (`F1 0,544`, precisão `0,519`, recall `0,571`). No **CAND-C** (`GATE-5470997ad96a4efdb3a3034354a78792`), há risco estatístico/técnico relevante em `checkout` (`0,999724`) que exige investigação aprofundada de casos de borda, concorrência e idempotência antes de qualquer cogitação de liberação. No **CAND-B** (`GATE-c933df2e9bb54355a71f67a6f68e289f`), o defeito `BUG-003` e a cobertura abaixo da meta impedem a liberação.

## Limitações da análise

A avaliação utiliza dados sintéticos gerados com a semente `20260615` (`DATA-e5869c0e5ddb4d10be2eee16439464ce`), o modelo `risk-logreg-v1` treinado com corte temporal (versões 1–14 treino, 15–17 validação, 18–20 teste) não estabelece causalidade nem substitui auditoria de oráculo, e a cobertura de linha (`84,42%` / `78,89%`) mede apenas o escopo instrumentado do laboratório em ambiente local/Codespaces, sem cobrir carga real, integrações externas ou regressões não testadas.

## Pendências antes de uma release real

Antes de uma release real, é necessário: (1) confirmar os critérios completos da política de Quality Gate (`v1`) e as evidências exportadas em `entrega/evidencias/evidencias.json`; (2) resolver o defeito `BUG-003` e reexecutar a suíte completa no **CAND-B** até obter `APROVADO` no Gate; (3) investigar e mitigar o alerta de risco `0,999724` em `checkout` no **CAND-C** com cenários adicionais de borda e exceção; e (4) ampliar a cobertura dos caminhos críticos não exercitados além dos `84,42%` atuais no **CAND-A** com revisão humana formal dos oráculos.
