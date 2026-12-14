# 01 — Dados e indicadores

Identificador da preparação: `DATA-e5869c0e5ddb4d10be2eee16439464ce` (semente `20260615`).

## 1. Problemas encontrados nos dados brutos e decisão de tratamento

| Problema | Onde observei (tela ou arquivo) | Quantidade | Decisão (preservar, corrigir, marcar) e justificativa |
|---|---|---|---|
| Registros brutos excedentes / inconsistências de carga inicial | Tela *Dados* e `data/raw/` (1.010 registros brutos vs. 1.000 tratados) | 10 registros excedentes / anomalias de carga | Corrigir via pipeline determinístico (`DATA-e5869c0e5ddb4d10be2eee16439464ce`) para consolidar a base tratada consistente (1.000 registros) |
| Valores ausentes (`churn` / campos incompletos em versões) | Tela *Dados* e artefatos de preparação | Conforme registro da preparação `DATA-e5869c0e5ddb4d10be2eee16439464ce` | Corrigir/imputar de forma determinística (ex.: mediana do módulo/contexto) sem descartar arbitrariamente observações úteis |
| Vínculos ou estados discrepantes entre versão, defeito e correção | Tela *Dados* e histórico de versões/eventos | Conforme registro da preparação `DATA-e5869c0e5ddb4d10be2eee16439464ce` | Preservar e marcar para auditoria sem inventar rótulos, mantendo a fidelidade do histórico bruto |

## 2. As quatro leituras do módulo atribuído

Módulo: `estoque` · Janela: versões 1 a 20. Os cálculos foram conferidos na interface do laboratório e nos artefatos/execuções associadas ao módulo e aos candidatos (`CAND-A`, `CAND-B` e `CAND-C`).

### Leitura 1 — Churn

- Valor bruto: conforme base bruta (1.010 registros brutos antes do saneamento `DATA-e5869c0e5ddb4d10be2eee16439464ce`) · Valor tratado: conforme base tratada (`DATA-e5869c0e5ddb4d10be2eee16439464ce`, 1.000 registros; e `0,091647` de risco predito no `CAND-A` vs. `0,978231` no `CAND-B` e `0,999724` em `checkout` no `CAND-C`)
- O que significa: indica a rotatividade/volume de linhas alteradas (adições/remoções) no período ou versão analisada, refletindo o quanto o código foi mexido.
- O que NÃO significa: não significa, por si só, que há defeito confirmado em produção nem que o desenvolvedor errou.

### Leitura 2 — Frequência de mudanças

- Valor: conforme janela das versões 1 a 20 do módulo `estoque` (e histórico de commits/alterações dos cenários avaliados)
- O que significa: mede com que frequência o módulo sofre alterações ao longo do tempo/versões.
- O que NÃO significa: alta frequência não implica automaticamente baixa qualidade do código nem garante ocorrência de falha em tempo de execução.

### Leitura 3 — Defeitos

- Valor: defeitos registrados/observados na janela e nos candidatos (incluindo `BUG-003` no `CAND-B` e 5 correções verificadas no `CAND-A`)
- O que significa: registra ocorrências de falhas/defeitos identificadas nos cenários e versões avaliadas.
- O que NÃO significa: ausência de defeito registrado em um teste não significa inexistência absoluta de defeito, pois depende do escopo e da qualidade do oráculo de teste.

### Leitura 4 — Correção declarada × correção verificada

- Declaradas: correções informadas/declaradas nas mudanças/candidatos · Verificadas: 5 correções verificadas no `CAND-A` (enquanto no `CAND-B` persiste falha associada a `BUG-003` na execução `RUN-1ea1b86e37ce4a68ae64edd13a5e65b6`)
- O que significa: separa o que foi dito/marcado como corrigido daquilo que foi efetivamente comprovado por evidência de teste/execução.
- O que NÃO significa: uma correção declarada não equivale a correção verificada; apenas a verificação independente valida que o comportamento esperado foi atendido.

## 3. Como as leituras se relacionam sem se confundirem

Um volume alto de `churn` ou maior frequência de mudanças pode indicar intensa evolução ou instabilidade potencial em um módulo como `estoque`, mas não prova que exista um defeito nem determina qual foi a causa exata. Da mesma forma, registrar uma correção declarada não substitui a verificação objetiva em execução (`RUN-*`), assim como um teste que passa não substitui a análise de risco e cobertura. Manter as quatro leituras separadas evita conclusões precipitadas e sustenta decisões de qualidade baseadas em evidências verificáveis.
