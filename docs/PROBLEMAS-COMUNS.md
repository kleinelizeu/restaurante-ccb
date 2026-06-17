# Problemas comuns (e como resolver)

A maioria se resolve rodando:

```bash
hermes-restaurante doctor
```

---

### "Comentei/mandei DM e o agente não respondeu"
**Quase sempre não é bug.** O Zernio só dispara o webhook para interações de **outra** pessoa. Teste de **outra conta** do Instagram.

### "As respostas pararam de funcionar do nada" (instalação nativa)
O endereço do túnel (Cloudflare) provavelmente **mudou** (a VPS reiniciou). Rode `hermes-restaurante doctor`: ele mostra o **endereço novo**. Atualize no painel do Zernio em *Webhooks → seu webhook → Endpoint URL*.

### "O bot do Telegram não responde"
O token pode ter sido revogado no @BotFather. Rode `hermes-restaurante` de novo e cole o token atual.

### "O agente fechou um pedido / confirmou pagamento sozinho"
Não deveria. As regras do restaurante (nunca confirmar pedido ou pagamento, sempre encaminhar pro canal oficial) ficam no contexto do negócio. Rode `hermes-restaurante contexto`, confira o texto e cole de novo no bot pedindo "salve isso na sua memória". Se persistir, reforce a restrição rodando `hermes-restaurante` e ajustando a resposta sobre "o que o agente NUNCA deve fazer".

### "O agente prometeu um tempo de entrega ou uma taxa errada"
O horário, a área de entrega e a taxa vêm do contexto. Rode `hermes-restaurante contexto`, confira se essas informações estão escritas e atualizadas, ajuste e cole de novo no bot. O agente é orientado a não inventar e a avisar você quando não souber.

### "O agente responde 'qual contato? qual interação?'"
A rota do webhook está sem os dados do evento. O assistente cria a rota com o marcador `{__raw__}`. Rode `hermes-restaurante doctor` para recriar.

### "O Zernio mostra 200/sucesso, mas o agente não age"
A rota não pode ter **filtro de eventos**. O assistente cria a rota **sem filtro**. Rode `hermes-restaurante doctor`.

### "O Zernio mostra 401 (não autorizado)"
A **chave de segurança** (Signing Secret) no painel do Zernio difere da que está na VPS. Rode `hermes-restaurante info` para ver a chave certa e cole no Zernio.

### "Depois de atualizar o Hermes, parou" (instalação nativa)
Atualizar o Hermes apaga o ajuste da assinatura (`X-Zernio-Signature`). Rode `hermes-restaurante doctor` — ele reaplica.

### "Depois de um `docker compose down/up`, parou" (Docker)
O assistente já deixa um ajuste que reaplica sozinho a cada reinício do container. Se ainda falhar, rode `hermes-restaurante doctor`.

### "A resposta demora vários minutos"
Depende do modelo de IA configurado no seu Hermes. Modelos gratuitos costumam ser mais lentos. Configure um modelo mais rápido no perfil.

---

Se nada disso resolver, leve a saída do `hermes-restaurante doctor` para a comunidade.
