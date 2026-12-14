# 04 — Cobertura e Quality Gate

## Regras e estados do Gate

O Quality Gate avalia regras objetivas (Defeitos criticos, Testes obrigatorios, Cobertura com limiar `80.00%`, Correcoes declaradas, Risco predito com limiar `0.80` e Integridade das evidencias, `config_version: 1`) para definir o estado final: **APROVADO**, **BLOQUEADO** ou **INCOMPLETO / PENDENTE**. Os status de regra são **aprovada** (`pass`), **reprovada** (`fail`), **ausente** (evidência exigida ainda não registrada) e **não aplicável** (`na`, quando a regra não se aplica ao candidato, como correções declaradas sem correções declaradas).

## Candidatos

### CAND-A

Execução completa: RUN-df659eed703b44c89db9448b0caea897 · Cobertura: `84,42%` (`129/145` linhas, `10/10` testes obrigatórios aprovados).
Avaliação do Gate e estado final: GATE-9be3c9970bc3486f94c71a53fbbe7dcb — **APROVADO**.
Regras determinantes e por quê: nenhum defeito crítico aberto, `10/10` testes obrigatórios aprovados, cobertura `84.42% >= 80.00%`, 5 correções verificadas e risco predito `0.091647` (< `0.80`).

### CAND-B

Execuções completas: RUN-416b6d27f089452aafd4e1373c693965, RUN-1ea1b86e37ce4a68ae64edd13a5e65b6 e RUN-af0033fea8074c35a4e22a3aff161d43 · Cobertura: `78,89%` (`122/145` linhas).
Avaliação do Gate e estado final: GATE-c933df2e9bb54355a71f67a6f68e289f — **BLOQUEADO**.
Regras determinantes e por quê: defeito crítico aberto (`BUG-003`), testes obrigatórios reprovados (`T-CUP-EXPIRADO`, `T-CUP-PERCENTUAL`, `T-EST-LIMITE`, `T-PED-IDEMPOTENCIA`, `T-PED-RECALCULO`), cobertura `78.89% < 80.00%` e risco predito `0.978231` (>= `0.80`); correções declaradas ficaram `na`.

### CAND-C

Execução completa: RUN-90f0b5d96862488985bee2d9c118a4fe · Cobertura: `84,42%` (`129/145` linhas, `10/10` testes obrigatórios aprovados).
Avaliação do Gate e estado final: GATE-5470997ad96a4efdb3a3034354a78792 — **BLOQUEADO**.
Regras determinantes e por quê: apesar de defeitos críticos, testes obrigatórios (`10/10`), cobertura (`84.42% >= 80.00%`), correções declaradas e integridade das evidências estarem aprovados em RUN-90f0b5d96862488985bee2d9c118a4fe, o risco predito em `checkout` atingiu `0.999724` (>= `0.80`), bloqueando o Gate.

## Cobertura: o que o número diz e o que não diz

A cobertura (`84,42%`, `129/145` linhas no `CAND-A` e `CAND-C`; `78,89%`, `122/145` linhas no `CAND-B`) mede apenas as linhas instrumentadas em `loja.domain, loja.services` percorridas no laboratório, diferindo de outras métricas (ramificações, mutação ou análise estática ampla). Cobrir linhas não garante a qualidade do oráculo: um teste pode executar a linha sem cobrir toda a regra de `REQ-PED-001` e `REQ-CUP-001`.

## Evidência ausente (etapa 6)

- Avaliação do Gate após o reset: estado bloqueado/pendente por ausência de evidência atualizada após reset (conforme `evidencias_pos_reset.json`, quando presente).
- Regras com evidência ausente e o que faltava: regras dependentes de execução e exportação de evidências ficaram sem o registro correspondente após o reset.
- Diferença entre "ausente" e "não aplicável" e por que ausente nunca equivale a aprovado: **ausente** indica evidência exigida ainda não coletada; **não aplicável** indica regra fora do contexto. Evidência ausente nunca equivale a aprovado porque falta prova de conformidade, exigindo retenção/bloqueio até a coleta válida.
- Ação que supriu a evidência e novo estado: reexecução das verificações e exportação/validação das evidências, restaurando a rastreabilidade do Gate.
