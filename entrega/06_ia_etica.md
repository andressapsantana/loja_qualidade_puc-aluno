# 06 — Uso responsável da IA e reflexão ética

### Declaração de uso de IA

- **Ferramenta e versão:** Gemini (assistente de IA conversacional via navegador, dezembro/2026) e o assistente local determinístico baseado em regras do laboratório (`/bot/`, sem modelo generativo).
- **Data e hora do uso:** 10/12/2026 a 14/12/2026 (sessões de investigação, geração/revisão dos casos JSON e consolidação do relatório).
- **Para que usei:** Gerar os dois casos de teste complementares no schema `1.0` (`TC-EST-REQ-PED-001-EXATO` e `TC-CUP-REQ-CUP-001-TETO`), estruturar a comparação entre candidatos e revisar a clareza textual dos artefatos de entrega.
- **Onde está o prompt completo e a resposta bruta:** `03_casos_ia/prompt_completo.txt` e `03_casos_ia/resposta_bruta.txt`
- **Usei IA em outras partes do trabalho?** Sim, para apoio na interpretação dos resultados das execuções (`RUN-*`), métricas do modelo `risk-logreg-v1` e redação técnica; todos os prompts e decisões relevantes estão documentados em `03_casos_ia/` e nas seções de evidências, sem alterar nenhum arquivo `.json` exportado pelo sistema.
- **Verificações humanas realizadas (lista):**
  1. Conferência manual dos requisitos (`REQ-PED-001` e `REQ-CUP-001`) e das regras de negócio em `docs/REQUISITOS.md` e `loja/domain.py`.
  2. Validação do esquema `schemas/test-package-v1.json` (operações permitidas `checkout` e `calculate_cart`, tipos inteiros e valores monetários em centavos).
  3. Recálculo aritmético independente dos resultados esperados (limite exato de estoque `5` unidades para `SKU-CAFE` e desconto percentual de `20%` com teto de `5000` centavos para `PUC20`).
  4. Execução real no adaptador fixo da Loja Qualidade (`RUN-df659eed703b44c89db9448b0caea897` no `CAND-A`, `RUN-1ea1b86e37ce4a68ae64edd13a5e65b6` no `CAND-B` e `RUN-90f0b5d9686248898bee2d9c118a4fe` no `CAND-C`).
  5. Auditoria cruzada entre cobertura (`84,42%` vs. `78,89%`), predição (`risk-logreg-v1`), Quality Gate (`GATE-*`) e respostas do `/bot/`.

## Perguntas críticas

### P1 — O que exatamente você enviou à IA (contexto, dados, requisitos)? Havia algum dado pessoal real ou sigiloso?

Enviei apenas o pacote curto de contexto fornecido pelo laboratório: o objetivo de gerar dois casos JSON no `schema_version: "1.0"` (um focado em risco e outro em fronteira/exceção/regressão), os identificadores fictícios dos candidatos (`CAND-A`, `CAND-B`, `CAND-C`) e cenários (`cenario-beta`, `cenario-alfa`), os requisitos atribuídos (`REQ-PED-001` e `REQ-CUP-001`), o módulo (`estoque`), a semente (`20260615`), as regras de negócio da loja e dados fictícios (`SKU-CAFE`, `PUC20`). Não havia nenhum dado pessoal real, credencial, chave privada ou informação sigilosa, pois toda a base (`seed 20260615`) é sintética.

### P2 — Quais afirmações da IA você verificou, como (requisito, conta, execução) e quais descartou ou corrigiu?

Verifiquei integralmente os dois casos sugeridos pela IA (`TC-EST-REQ-PED-001-EXATO` e `TC-CUP-REQ-CUP-001-TETO`): (1) conferi o alinhamento com `REQ-PED-001` e `REQ-CUP-001`; (2) recalculei manualmente os oráculos — confirmando que `5` unidades de `SKU-CAFE` (`10000` centavos cada) igualam o estoque disponível sem excedê-lo (`remaining_stock: 0`, `total_cents: 50000`), e que `20%` sobre `30000` centavos (`6000` centavos) é limitado ao teto de `5000` centavos, resultando em total líquido de `25000` centavos; e (3) executei os casos na suíte real. Descartei qualquer leitura que tratasse `84,42%` de cobertura ou aprovação dos testes obrigatórios do `CAND-C` como garantia de ausência de falhas em `checkout`.

### P3 — Cite um erro, omissão ou excesso de confiança da IA nesta atividade (ou explique por que não houve e como verificou isso).

Houve necessidade de revisão e contenção em dois pontos: primeiro, garantir aderência estrita aos campos e valores inteiros em centavos exigidos pelo `schemas/test-package-v1.json` antes da importação, derivando o esperado do requisito e não de suposições; segundo, ao interpretar o `CAND-C`, uma leitura apressada dos testes aprovados (`RUN-90f0b5d9686248898bee2d9c118a4fe`, `84,42%` de cobertura) tenderia a minimizar o alerta estatístico, quando na realidade o Quality Gate `GATE-5470997ad96a4efdb3a3034354a78792` bloqueou a release por `checkout=0.999724 >= 0.80` e o modelo `risk-logreg-v1` (`F1 0,5437`) possui limitações que exigem auditoria do oráculo.

### P4 — Que decisões foram exclusivamente suas e por que não poderiam ser delegadas à IA?

Foram exclusivamente minhas: (1) a decisão determinística de saneamento dos dados (`DATA-e5869c0e5ddb4d10be2eee16439464ce`); (2) a definição e aprovação final dos oráculos de teste, pois o esperado deve vir do requisito humano, nunca de IA; (3) o acionamento e acatamento do Quality Gate (`APROVADO` apenas para `CAND-A` em `GATE-9be3c9970bc3486f94c71a53fbbe7dcb`; `BLOQUEADO` para `CAND-B` em `GATE-c933df2e9bb54355a71f67a6f68e289f` e `CAND-C` em `GATE-5470997ad96a4efdb3a3034354a78792`); e (4) a recomendação final de release e pendências, por envolver responsabilidade técnica e julgamento de risco.

### P5 — Se estes dados fossem reais (clientes, pedidos), que riscos de LGPD surgiriam? Aponte ao menos três (ex.: finalidade, minimização, base legal, compartilhamento com terceiro ou transferência internacional, retenção, direitos do titular) e uma medida para cada.

1. **Compartilhamento com terceiros e transferência internacional:** enviar registros reais de clientes, pedidos ou autores de commits a uma IA externa configuraria tratamento e possível transferência internacional sem salvaguardas. *Medida:* anonimizar ou pseudonimizar identificadores antes de qualquer uso e priorizar modelos locais/on-premise aprovados.
2. **Minimização e finalidade:** exportar bases completas de pedidos, pagamentos ou históricos individuais para análise exploratória violaria a coleta mínima necessária. *Medida:* extrair apenas atributos técnicos agregados (contagens, métricas por módulo) sem dados pessoais ou financeiros identificáveis.
3. **Retenção e direitos do titular:** manter dumps de dados reais em pastas de trabalho, logs ou repositórios Git impediria exclusão, correção ou revogação pelo titular. *Medida:* aplicar políticas de expurgo automático, controle de acesso restrito e proibição de versionamento de dados reais.

### P6 — O escore de risco poderia prejudicar pessoas (por exemplo, se usado para avaliar desenvolvedores)? Qual é o limite ético de uso do escore?

Sim. Se o escore do `risk-logreg-v1` (como `0,999724` em `checkout` no `CAND-C` ou `0,978231` no `CAND-B`) fosse usado para punir, ranquear ou avaliar desenvolvedores, produziria injustiça grave: o modelo utiliza dados históricos sintéticos, mede associação estatística (não causalidade), tem desempenho moderado (`F1 0,5437`, precisão `0,5185`, recall `0,5714`) e penalizaria quem atua em módulos complexos ou críticos. O limite ético do escore é servir **exclusivamente para priorização técnica de verificação, revisão e testes** em nível de módulo/release, jamais para avaliação individual de desempenho humano.

### P7 — Se a release recomendada falhar em produção, quem responde: a IA, o Gate ou você? Justifique.

Respondo **eu** (junto à equipe de engenharia responsável pela decisão de liberação). A IA é apenas ferramenta auxiliar sem personalidade jurídica nem responsabilidade técnica; o Quality Gate é um motor determinístico que verifica critérios mínimos configurados, mas não garante ausência total de defeitos nem substitui a qualidade do oráculo de teste. Ao recomendar o `CAND-A` com condições (ou bloquear `CAND-B` e `CAND-C`), assumo a responsabilidade profissional pelas premissas, verificações e limitações documentadas.

### P8 — O que você faria diferente para reduzir viés e alucinação da IA na geração de casos de teste?

Aplicaria quatro controles mais rígidos: (1) fornecer apenas o contrato formal do requisito (`REQ-PED-001`, `REQ-CUP-001`) e o `schema` JSON, omitindo detalhes da implementação para evitar que a IA copie o comportamento do código em vez da regra de negócio; (2) exigir rastreabilidade explícita de cada entrada e assertiva a uma cláusula do requisito antes de importar; (3) realizar testes de mutação ou injeção controlada de falhas para comprovar que os casos gerados realmente falham quando o requisito é violado; e (4) ampliar a geração para cenários negativos compostos (concorrência, limites monetários e combinações de cupom/estoque).

### LGPD — síntese aplicável a dados reais

Embora o laboratório opere com dados fictícios e casos de teste sintéticos, em dados reais o mesmo raciocínio de rastreabilidade, minimização e verificação humana se aplica diretamente à conformidade com a LGPD, sobretudo se houver registros de clientes, pedidos, pagamentos ou históricos de colaboradores. Em um contexto real, eu mudaria o processo para: (1) remover ou anonimizar/pseudonimizar dados pessoais antes de qualquer envio a ferramentas de IA ou análises exploratórias, respeitando finalidade e necessidade; (2) restringir bases e artefatos a ambientes controlados e auditáveis, sem exportar dados sensíveis ou identificáveis para prompts ou repositórios abertos; e (3) manter registro de revisão humana, retenção e controle de acesso antes de qualquer decisão ou liberação.
