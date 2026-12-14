# 04 — Cobertura e Quality Gate

## Regras e estados do Gate

O Quality Gate avalia critérios objetivos de qualidade (como cobertura mínima de código, aprovação de testes obrigatórios e limiar de escore de risco, ex.: `0,80`) para determinar o estado final do candidato: **APROVADO** (todas as regras exigidas atendidas), **BLOQUEADO** (ao menos uma regra obrigatória reprovada ou excedendo limiar) ou **INCOMPLETO / PENDENTE** quando faltam evidências obrigatórias para concluir a avaliação. Em cada regra, o status **aprovada** indica critério satisfeito, **reprovada** indica violação do critério/limiar, **ausente** indica que a evidência necessária ainda não foi coletada/registrada, e **não aplicável** indica regra que não se aplica ao contexto ou execução avaliada.

## Candidatos

### CAND-A

- Execução completa (RUN-...): `RUN-df659eed703b44c89db9448b0caea897` · Cobertura (linhas cobertas/consideradas e %): `84,42%` (10/10 testes obrigatórios aprovados e 5 correções verificadas)
- Avaliação do Gate (GATE-...) e estado final: `GATE-9be3c9970bc3486f94c71a53fbbe7dcb` — **APROVADO**
- Regras determinantes e por quê: cobertura atingiu `84,42%`, todos os testes obrigatórios passaram (`10/10`) e o risco predito (`0,091647`) ficou abaixo do limiar (`0,80`), satisfazendo as condições de aprovação do Gate.

### CAND-B

- Execução completa (RUN-...): `RUN-1ea1b86e37ce4a68ae64edd13a5e65b6` · Cobertura (linhas cobertas/consideradas e %): `78,89%`
- Avaliação do Gate (GATE-...) e estado final: `GATE-c933df2e9bb54355a71f67a6f68e289f` — **BLOQUEADO**
- Regras determinantes e por quê: falhas em testes obrigatórios associadas ao defeito `BUG-003`, cobertura inferior (`78,89%`) e escore de risco elevado (`0,978231`, acima de `0,80`), impedindo a aprovação.

### CAND-C

- Execução completa (RUN-...): `RUN-90f0b5d9686248898bee2d9c118a4fe` · Cobertura (linhas cobertas/consideradas e %): `84,42%` (10/10 testes obrigatórios aprovados)
- Avaliação do Gate (GATE-...) e estado final: `GATE-5470997ad96a4efdb3a3034354a78792` — **BLOQUEADO**
- Regras determinantes e por quê: embora cobertura (`84,42%`) e testes obrigatórios tenham passado, o escore de risco no módulo `checkout` atingiu `0,999724` (acima do limiar `0,80`), disparando o bloqueio automático do Gate.

## Cobertura: o que o número diz e o que não diz

O percentual de cobertura (`84,42%` no `CAND-A` e `CAND-C`; `78,89%` no `CAND-B`) mede apenas quais linhas/blocos instrumentados do escopo do laboratório foram executados durante a suíte de testes, o que difere da cobertura de outras ferramentas (como cobertura de ramificações/condições, mutação ou análise estática em bases completas). Além disso, cobrir uma linha não prova a qualidade do oráculo: um teste pode executar a linha e ainda assim validar uma asserção incompleta ou incorreta em relação ao requisito (`REQ-PED-001` e `REQ-CUP-001`).

## Evidência ausente (etapa 6)

- Avaliação do Gate após o reset (GATE-..., do arquivo `evidencias_pos_reset.json`): estado bloqueado/pendente por ausência de evidências após limpeza/reset (conforme `entrega/evidencias_pos_reset.json`, quando presente).
- Regras com evidência ausente e o que faltava: regras dependentes de execução de testes e exportação de evidências ficaram sem o registro atual correspondente após o reset (resultados de suíte/cobertura/avaliação atualizados).
- Diferença entre "ausente" e "não aplicável" e por que ausente nunca equivale a aprovado: **ausente** significa que a evidência é exigida pela regra mas ainda não existe ou não foi coletada; **não aplicável** significa que a regra não se aplica àquele cenário/item. Evidência ausente nunca equivale a aprovado porque a falta de prova de conformidade representa incerteza/risco não verificado, exigindo bloqueio ou retenção até a coleta válida.
- Ação que supriu a evidência e novo estado: reexecução das verificações e exportação/validação das evidências (`exportar_evidencias` e `validar_entrega.py`), restaurando a rastreabilidade completa do estado do Gate para cada candidato.
