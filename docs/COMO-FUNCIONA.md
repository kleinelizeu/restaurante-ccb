# Como funciona (em linguagem simples)

O Hermes Restaurante by CCB liga três coisas: o **Instagram** do seu restaurante, o **Zernio** e o seu **agente Hermes**, com o **Telegram** como seu "painel de controle".

## As duas demonstrações

### Demo 1 — Posts com imagem
Você pede um post pelo Telegram (ex.: "crie um post da nossa pizza calabresa com uma foto apetitosa"). O agente escreve a legenda, gera a imagem e mostra para você aprovar. Aprovou, ele publica no Instagram pelo Zernio.

### Demo 2 — Respostas automáticas
Quando alguém comenta ou manda DM no Instagram do restaurante, o Zernio avisa o seu agente na hora (*webhook*). O agente lê, responde seguindo as regras do seu restaurante (tira dúvida de cardápio/horário/entrega, encaminha quem quer pedir pro canal oficial) e te manda um resumo no Telegram.

```
Comentário/DM no Instagram
        │
        ▼
     Zernio  ──(internet, HTTPS)──►  seu agente Hermes
        ▲                                  │
        │                                  ├─ responde no Instagram
        └────────── publica posts ◄────────┤
                                           └─ te avisa no Telegram
```

## Por que precisa de "endereço HTTPS"
Para o Zernio falar com o seu agente pela internet, o agente precisa de um endereço seguro (https).

- **Docker:** o Traefik do seu Hermes cria esse endereço automaticamente (estável).
- **Nativo:** usamos o **Cloudflare Tunnel** (cloudflared). Esse endereço pode mudar se a VPS reiniciar — por isso existe o `hermes-restaurante doctor`, que detecta o novo e te avisa para atualizar no Zernio.

## Onde ficam suas informações
Tudo que você digita (tokens, chave do Zernio, dados do restaurante) fica só na sua VPS, em `/root/.restaurante-ccb/`, com acesso restrito. As "instruções de trabalho" do agente você mesmo cola no bot do Telegram para ele guardar na memória.

## O agente nunca fecha pedido sozinho
Por padrão, o agente é configurado para **nunca** confirmar um pedido como fechado nem confirmar pagamento por conta própria. O papel dele é tirar dúvidas (cardápio, horário, área e taxa de entrega, formas de pagamento) e **encaminhar** quem quer pedir para o seu canal oficial — WhatsApp, iFood ou cardápio digital. Ele também nunca promete um tempo de entrega que não esteja combinado.
