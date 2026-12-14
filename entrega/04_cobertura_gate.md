# 04 — Cobertura e Quality Gate

## Regras e estados do Gate

O Quality Gate avalia critérios objetivos de qualidade (cobertura mínima de código, aprovação de testes obrigatórios e limiar de escore de risco, ex.: `0,80`) para definir o estado final do candidato: **APROVADO** (todas as regras exigidas atendidas), **BLOQUEADO** (ao menos uma regra obrigatória reprovada ou acima do limiar) ou **INCOMPLETO / PENDENTE** quando faltam evidências obrigatórias. Os status de regra são **aprovada** (critério atendido), **reprovada** (critério/limiar violado), **ausente** (evidência exigida ainda não registrada) e **não aplicável** (regra fora do escopo do cenário/execução).

## Candidatos

### CAND-A

- Execução completa: RUN-df659eed703b44c89db9448b0caea897 · Cobertura: `84,42%` (10/10 testes obrigatórios aprovados e 5 correções verificadas)
- Avaliação do Gate e estado final: GATE-9be3c9970bc3486f94c71a53fbbe7dcb — **APROVADO**
- Regras determinantes e por quê: cobertura de `84,42%`, `10/10` testes obrigatórios aprovados e escore de risco `0,091647` (< `0,80`), atendendo aos critérios do Gate.

### CAND-B

- Execução completa: RUN-1ea1b86e37ce4a68ae64edd13a5e65b6 · Cobertura: `78,89%`
- Avaliação do Gate e estado final: GATE-c933df2e9bb54355a71f67a6f68e289f — **BLOQUEADO**
- Regras determinantes e por quê: falhas em testes obrigatórios ligadas ao defeito `BUG-003`, cobertura de `78,89%` e escore de risco `0,978231` (>= `0,80`), impedindo a aprovação.

### CAND-C

- Execução completa: RUN-90f0b5d9686248898bee2d9c118a4fe · Cobertura: `84,42%` (10/10 testes obrigatórios aprovados)
- Avaliação do Gate e estado final: GATE-5470997ad96a4efdb3a3034354a78792 — **BLOQUEADO**
- Regras determinantes e por quê: apesar da cobertura `84,42%` e dos testes obrigatórios aprovados em RUN-90f0b5d9686248898bee2d9c118a4fe, o escore de risco em `checkout` chegou a `0,999724` (>= `0,80`), acionando o bloqueio do Gate.

## Cobertura: o que o número diz e o que não diz

A cobertura (`84,42%` no `CAND-A` e `CAND-C`; `78,89%` no `CAND-B`) mede apenas as linhas instrumentadas percorridas no escopo do laboratório, diferindo de métricas de outras ferramentas (ramificações, mutação ou análise estática ampla). Cobrir linhas também não garante a qualidade do oráculo: um teste pode executar o código sem cobrir toda a regra de `REQ-PED-001` e `REQ-CUP-001`.

## Evidência ausente (etapa 6)

- Avaliação do Gate após o reset: estado bloqueado/pendente por ausência de evidência atualizada após reset (conforme `evidencias_pos_reset.json`, quando presente).
- Regras com evidência ausente e o que faltava: regras dependentes de execução e exportação de evidências ficaram sem o registro correspondente após o reset.
- Diferença entre "ausente" e "não aplicável" e por que ausente nunca equivale a aprovado: **ausente** indica evidência exigida ainda não coletada; **não aplicável** indica regra fora do contexto. Evidência ausente nunca equivale a aprovado porque falta prova de conformidade, exigindo retenção/bloqueio até a coleta válida.
- Ação que supriu a evidência e novo estado: reexecução das verificações e exportação/validação das evidências, restaurando a rastreabilidade do Gate.
