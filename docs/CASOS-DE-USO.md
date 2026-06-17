# Casos de uso — Hermes Restaurante by CCB

Exemplos reais do dia a dia: o que o cliente manda no Instagram e como o agente responde,
seguindo as regras do contexto do seu restaurante.

## Caso 1 — Dúvida de cardápio
**Cliente (comentário/DM):** "Tem opção sem glúten?"
**Agente:** Responde com base no cardápio registrado no contexto ("temos sim, a marmita X e a salada Y são sem glúten 🙌"). Se a informação não estiver no contexto, NÃO chuta: diz que vai confirmar e **avisa o dono no Telegram** para responder.

## Caso 2 — Área de entrega
**Cliente (DM):** "Entregam no bairro Jardim das Flores?"
**Agente:** Confere a área de entrega que está no contexto. Se atende, responde a taxa (se você permitir informar preço) e chama pro canal de pedido. Se não tiver certeza de que atende, avisa o dono no Telegram em vez de prometer.

## Caso 3 — Preço de combo (lead quente)
**Cliente (comentário):** "Qual o valor do combo família?"
**Agente:** Conforme a sua regra de preço: informa o valor do cardápio e chama pro WhatsApp/iFood pra fechar, OU só encaminha pro canal de pedido. Manda uma DM e **avisa o dono no Telegram**: "Cliente quente: @fulano perguntou o combo família — encaminhei pro WhatsApp."

## Caso 4 — Como pedir
**Cliente (DM):** "Como faço pra pedir?"
**Agente:** Manda a pessoa direto pro canal oficial de pedidos (WhatsApp/iFood/cardápio digital) com o link/contato. NÃO tenta anotar o pedido nem confirmar nada — só encaminha — e avisa o dono no Telegram.

## Caso 5 — Elogio público
**Cliente (comentário):** "Melhor pizza da cidade! 🍕"
**Agente:** Responde simpático e animado em público para aquecer o engajamento ("aííí que alegria ler isso! 🍕 já garantiu a sua de hoje?") — sem mandar DM.

## Caso 6 — Reclamação
**Cliente (comentário):** "Pedi e chegou frio e atrasado."
**Agente:** Responde em público com educação e cuidado, pede desculpas sem brigar nem expor o cliente, chama pro privado para resolver e **avisa o dono no Telegram na hora**.

---
Quer mudar como o agente responde nesses casos? Rode `hermes-restaurante` de novo e ajuste as
respostas do questionário, ou edite o contexto e cole de novo no bot (`hermes-restaurante contexto`).
