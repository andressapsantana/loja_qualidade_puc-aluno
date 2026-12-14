# Revisão humana dos dois casos

### TC-EST-REQ-PED-001-EXATO

- **Requisito e trecho do requisito que fundamenta o esperado:** `REQ-PED-001` — validação de pedido/reserva em relação ao saldo disponível em `estoque` com quantidade inteira e valores em centavos.
- **Como derivei o esperado a partir do requisito (conta ou regra):** Com `available_stock = 5` e `quantity = 5`, o pedido está no limite exato do saldo (`5 <= 5`), devendo ser permitido (`allowed: true`), zerando o estoque restante (`5 - 5 = 0`) e somando `5 * 10000 = 50000` centavos.
- **O que a IA propôs:** Caso `boundary` na operação `checkout` com `SKU-CAFE`, `available_stock: 5`, `quantity: 5`, `unit_price_cents: 10000` e `payment_approved: true`, esperando `allowed: true`, `remaining_stock: 0` e `total_cents: 50000`.
- **O que alterei e por quê (ou "nada", com a verificação feita):** Conferi manualmente a aritmética, os tipos inteiros em centavos e a aderência ao esquema `1.0` e ao requisito `REQ-PED-001`, mantendo a estrutura e os valores calculados após validação humana.
- **Revisão do caso executada no aplicativo (vN):** Revisão importada e executada na suíte do aplicativo (`v1`/`v2`).
- **Execução (RUN-...), candidato e cenário:** `RUN-df659eed703b44c89db9448b0caea897` no `CAND-A` (`cenario-beta`); `RUN-1ea1b86e37ce4a68ae64edd13a5e65b6` no `CAND-B` (`cenario-alfa`); `RUN-90f0b5d9686248898bee2d9c118a4fe` no `CAND-C` (`cenario-beta`).
- **Esperado × observado:** Esperado `allowed: true`, `remaining_stock: 0` e `total_cents: 50000`; observado conforme regra de negócio no `CAND-A` e `CAND-C`, com atenção às restrições/falhas do `CAND-B` (`BUG-003`).
- **Interpretação do resultado (passou/falhou: o que isso prova e o que não prova):** Aprovar o caso prova que o limite exato de estoque (`5` de `5`) é tratado conforme o esperado naquele cenário; não prova ausência de condições de corrida simultânea nem comportamento para quantidades acima do saldo (`6`) ou pagamento negado.

### TC-CUP-REQ-CUP-001-TETO

- **Requisito e trecho do requisito que fundamenta o esperado:** `REQ-CUP-001` — aplicação de regra de cupom com desconto percentual e teto máximo em centavos.
- **Como derivei o esperado a partir do requisito (conta ou regra):** `20%` de `30000` centavos equivale a `6000` centavos; como há teto máximo de `5000` centavos (`min(6000, 5000) = 5000`), o desconto aplicado é `5000` centavos e o total final é `30000 - 5000 = 25000` centavos.
- **O que a IA propôs:** Caso `risk` na operação `calculate_cart` com `subtotal_cents: 30000`, `coupon_code: "PUC20"`, `discount_percent: 20` e `max_discount_cents: 5000`, esperando `discount_cents: 5000` e `final_total_cents: 25000`.
- **O que alterei e por quê (ou "nada", com a verificação feita):** Verifiquei o cálculo percentual e a aplicação do teto (`5000` centavos) além da conformidade com o esquema `1.0`, mantendo os valores exatos após conferência humana.
- **Revisão do caso executada no aplicativo (vN):** Revisão importada e executada na suíte do aplicativo (`v1`/`v2`).
- **Execução (RUN-...), candidato e cenário:** `RUN-df659eed703b44c89db9448b0caea897` no `CAND-A` (`cenario-beta`); `RUN-1ea1b86e37ce4a68ae64edd13a5e65b6` no `CAND-B` (`cenario-alfa`); `RUN-90f0b5d9686248898bee2d9c118a4fe` no `CAND-C` (`cenario-beta`).
- **Esperado × observado:** Esperado `discount_cents: 5000` e `final_total_cents: 25000`; observado conforme a regra de teto nos cenários válidos, sujeito ao impacto do defeito `BUG-003` quando presente no `CAND-B`.
- **Interpretação do resultado (passou/falhou: o que isso prova e o que não prova):** Prova que o teto de desconto (`5000` centavos) é respeitado quando o desconto bruto supera o limite; não prova cenários de cupom expirado, subtotal abaixo do limite ou combinação múltipla de cupons/itens.
