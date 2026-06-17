# Hermes Restaurante by CCB

![Demonstração](docs/imagens/demo.gif)

> **Falta o GIF de demonstração.** Grave 15–30s mostrando você pedindo um post de um prato pelo Telegram
> e o agente respondendo um comentário/DM no Instagram. Exporte como GIF e salve em
> `docs/imagens/demo.gif` (ferramentas: QuickTime + Gifski, ScreenToGif, ou `asciinema`+`agg`).
> Passo a passo em [docs/imagens/COMO-GRAVAR-O-GIF.md](docs/imagens/COMO-GRAVAR-O-GIF.md).

## 1. O que é
Um agente que cuida do Instagram do seu **restaurante/delivery**: tira dúvidas de cardápio, horário e entrega, encaminha quem quer pedir para o seu canal oficial (WhatsApp/iFood/cardápio digital) e cria posts de pratos e promoções — tudo controlado pelo seu **Telegram**, sem você precisar mexer em código.

## 2. Benefícios
- **Responde na hora, mesmo na correria.** Aquele "vocês entregam aqui?" das 21h não fica sem resposta — e cliente com fome que espera, pede em outro lugar.
- **Menos celular na cozinha.** O agente responde o básico (cardápio, horário, área de entrega, pagamento) e só te chama no Telegram quando é alguém querendo pedir ou uma reclamação.
- **Encaminha pro lugar certo.** Quem quer pedir vai direto pro seu WhatsApp/iFood/cardápio — o agente nunca "fecha pedido" sozinho.
- **Posts que dão água na boca.** Peça uma foto de prato ou um anúncio de promoção e aprove antes de publicar.
- **Padroniza o atendimento.** Sempre simpático, sempre dentro das suas regras de horário, taxa e área de entrega.

## 3. Casos de uso reais
- **"Tem opção sem glúten?"** — o agente responde com base no seu cardápio e, se não souber, te avisa no Telegram em vez de chutar.
- **"Entregam no bairro X?"** — confere a área de entrega registrada, responde a taxa (se você permitir) e chama pro canal de pedido.
- **"Qual o valor do combo família?"** — informa o preço do cardápio (se você permitir) e encaminha pro WhatsApp/iFood pra fechar.
- **"Como faço pra pedir?"** — manda a pessoa direto pro seu canal oficial de pedidos e te avisa que tem cliente quente.
- **Comentário "melhor pizza da cidade! 🍕"** — responde simpático e animado em público, sem mandar DM, pra aquecer o engajamento.

Veja os roteiros completos em [docs/CASOS-DE-USO.md](docs/CASOS-DE-USO.md).

## 4. Pré-requisitos
1. Uma **VPS** com o **Hermes Agent já instalado** (Docker **ou** nativo). (Material da CCB.)
2. O Hermes com um **modelo de IA configurado** (`hermes setup`).
3. **Telegram** no celular.
4. Uma conta no **Zernio** (zernio.com) com o **Instagram do restaurante conectado**.

## 5. Como instalar (1 comando)
Conecte na sua VPS por SSH e cole:

```bash
curl -fsSL https://raw.githubusercontent.com/kleinelizeu/restaurante-ccb/main/install.sh | sudo bash
```

O assistente abre sozinho e te guia. Depois, a qualquer momento:

```bash
hermes-restaurante            # roda/continua o assistente
hermes-restaurante doctor     # confere tudo e corrige problemas comuns
hermes-restaurante info       # mostra endereço do webhook, chave e nome do bot
hermes-restaurante contexto   # mostra o texto do seu restaurante para colar no bot
```

## 6. Como usar no dia a dia
No Telegram do seu bot, é só pedir em português normal:
- "Crie um post da nossa pizza calabresa com uma foto apetitosa. Me mostra antes de publicar."
- "Faz um post anunciando o combo família de fim de semana com 15% off."
- "Responde quem perguntou se entregamos no Centro, falando a taxa e chamando pro WhatsApp."
- "Quantas pessoas me mandaram DM hoje perguntando do cardápio?"
- "Muda meu tom de voz pra mais animado e saboroso."

## 7. Perguntas frequentes + comandos
**Preciso saber programar?** Não. O assistente faz tudo e explica onde clicar.

**O agente vai fechar pedido e cobrar sozinho?** Não. Por padrão ele nunca confirma pedido nem pagamento: sempre encaminha pro seu canal oficial (WhatsApp/iFood/cardápio digital).

**Mexe no meu Hermes que já uso?** Cria um agente **separado** (`restaurante`), sem mexer no que você já tem.

**Onde ficam minhas senhas e chaves?** Só na **sua VPS**, em `/root/.restaurante-ccb/` (protegida).

**Testei do meu próprio Instagram e não respondeu.** Normal: o Zernio só dispara para **outra** pessoa.

**As respostas pararam.** Rode `hermes-restaurante doctor` — costuma detectar e corrigir.

Mais detalhes em [docs/COMO-FUNCIONA.md](docs/COMO-FUNCIONA.md), [docs/CASOS-DE-USO.md](docs/CASOS-DE-USO.md) e [docs/PROBLEMAS-COMUNS.md](docs/PROBLEMAS-COMUNS.md).
