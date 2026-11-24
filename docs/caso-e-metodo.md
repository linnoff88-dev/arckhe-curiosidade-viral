# Curiosidade viral â€” o caso e o mÃ©todo (07/11/2026)

Base: um experimento real de um criador (uma semana, outubro de 2026), analisado pelo ARCKHÉ.
Os nÃºmeros sÃ£o dele, de uma semana, e nÃ£o sÃ£o promessa de renda.

## O que o caso mostra

1. **Formato repetÃ­vel â†’ skill.** Ele passou 3 a 5 reels de curiosidades ao Claude: "desmonta estrutura,
   ganchos, ritmo, cena a cena, e cria uma skill que faÃ§a tudo". SaÃ­ram reels sem rosto: uma voz explica
   e a tela mostra a coisa real (lava-louÃ§as, cebola, mel, juntas dos dedos).
2. **Resultado:** conta nova (18/10), 14 a 17 reels; o reel da lava-louÃ§as passou de 4,4 milhÃµes de views, 0 â†’ ~19 mil seguidores em uma semana.
3. **Ganho de alcance ao postar Ã  mÃ£o:** quando o agente passou a postar sozinho, as views caÃ­ram; voltou ao manual.
   (Ã‰ o que ele observou, sem teste controlado.)
4. **MonetizaÃ§Ã£o:** o produto Ã© a prÃ³pria skill (39 â‚¬, depois 59 â‚¬), com landing + Stripe + Meta Ads.
   Dois agentes de IA:
   - **Curio** (community manager): responde "como faz?" em DM e comentÃ¡rio e leva Ã  pÃ¡gina; cuida da bio;
     confere 4Ã—/dia e sÃ³ avisa se houver novidade; repassa queixas e reembolsos; lÃª as mÃ©tricas.
   - **Clic** (anÃºncios): Pixel + API de conversÃµes + Stripe (cada venda sabe de qual anÃºncio veio);
     120 $/dia em 4 campanhas; confere a cada 2 h; relatÃ³rio seg/sex; corta anÃºncio sem venda e propÃµe outro;
     sÃ³ sobe verba com ROAS â‰¥ 1,5, teto 150 $/dia; exclui quem jÃ¡ comprou.
   - **Regra de ouro:** "eles propÃµem, eu decido" (gastar, publicar, pausar).
5. **NÃºmeros em 26/10:** 25 cobranÃ§as (1.209 â‚¬ bruto), 505 $ em anÃºncios, ROAS â‰ˆ 1,5 (17 vendas por anÃºncio),
   7 vendas orgÃ¢nicas pela bio, 29,76 $ por venda. O que perdeu dinheiro: muitos anÃºncios com pouca verba (ROAS 0,53),
   EUA hispÃ¢nico (0 vendas), um dia sem Pixel (19 checkouts, 0 compras).
6. **6 liÃ§Ãµes:** venda o que vocÃª jÃ¡ ensina Â· meÃ§a desde o 1Âº minuto Â· concentre a verba Â· etiquete cada link Â·
   automatize o atendimento, nÃ£o as decisÃµes Â· o orgÃ¢nico tambÃ©m vende.

## As regras do kit que valem a pena (o mÃ©todo, reescrito por nÃ³s)

- **Gancho com 5 testes:** o estranho vem primeiro Â· Ã© algo do dia a dia de quem assiste ("seu", "vocÃª") Â·
  deixa uma pergunta sem responder Â· dÃ¡ pra entender de primeira, em voz alta Â· funciona sem som (quadro 0 mostra).
  Proibido: data/lugar na frente, "segundo um estudo", tom de notÃ­cia, "hoje vou te explicar", falar de si.
- **4 ganchos por reel, comparados de dois em dois** ("qual pararia mais gente que nÃ£o te segue?"), sem dar nota;
  3 ficam de reserva para versÃµes A/B.
- **Roteiro:** fala de amigo, entendÃ­vel por crianÃ§a de 10 anos, laÃ§o de curiosidade (cada frase responde a anterior
  e abre a prÃ³xima), uma coisa sÃ³, final que vira o gancho do avesso, ~2,7 palavras/s (30 s â‰ˆ 80 palavras).
- **Imagem:** a coisa do gancho aparece grande em quase todas as cenas Â· primeiro como a pessoa conhece, depois por dentro Â·
  o invisÃ­vel desenhado por cima numa cor sÃ³ Â· o errado em vermelho Â· fonte da cifra em cinza pequeno Â·
  nada de Ã­cone/emoji/slide Â· legenda em cima, nada embaixo dos botÃµes da rede.
- **Fecho que se vÃª:** a cÃ¢mera recua atÃ© o reel virar um celular e um dedo toca "Seguir" / "Enviar".
- **Uma Ãºnica parada: o storyboard** (uma ficha por cena com quadro de amostra) antes de gastar voz e render.
- **"A IA nÃ£o sabe prever viral"** (no teste deles acertou igual cara ou coroa) â†’ comparar e olhar, nÃ£o dar nota.

## O que jÃ¡ temos Ã— o que falta

| JÃ¡ temos | Falta (o que este caso traz de novo) |
|---|---|
| reel-ciencia-3d (3D "E seâ€¦?", fonte por nÃºmero, voz local) | formato **curiosidade do dia a dia** (objeto de casa como protagonista) |
| video-codigo (vÃ­deo em cÃ³digo, voz presa Ã  palavra) | **portÃ£o do gancho** (5 testes + 4 ganchos comparados) e **storyboard** antes do render |
| r7ex / explicavideo / yt-pubx / metritds | **conta-experimento** medida do zero (seguidores, views, manual Ã— automÃ¡tico) |
| atende-leads (WhatsApp â†’ Telegram), grokbot-7-agentes | agentes **Curio** (atendimento da conta) e **Clic** (anÃºncios sÃ³ propondo) com as regras acima |

## Proposta: projeto `curiosidade-viral` (nome provisÃ³rio)

**Fase 1 â€” kit/skill (local, sem custo)**
- Skill nossa: idea â†’ `fatos.md` (fonte por dado) â†’ 4 ganchos â†’ `gancho-check.py` (os 5 testes automatizÃ¡veis:
  comeÃ§a com data/lugar/"segundo", tom de notÃ­cia, "eu/meu canal") â†’ storyboard HTML â†’ voz local do Nei â†’ cenas
  (motor do reel-ciencia-3d) â†’ revisÃ£o por quadros â†’ entrega com legenda do post.
- PT de origem; guia PT/EN/ES em `guia/` (projetos-landing-guia); README com "O processo, do inÃ­cio ao fim".
- 3 demos de objeto de casa (ex.: geladeira, chuveiro, celular) â†’ lives3 + metritds.

**Fase 2 â€” experimento de conta (decisÃ£o do Nei)**
- Uma conta nova (IG + TikTok) sÃ³ de curiosidades, ou usar uma marca jÃ¡ existente no metritds.
- Planilha de mediÃ§Ã£o diÃ¡ria: views, seguidores, salvamentos, envios; comparar post manual Ã— agendado.

**Fase 3 â€” os dois agentes (kit `conta-viral-agentes`)**
- **Curio:** responde "como faz?" levando ao guia/ARCKHÉ AI, resumo 4Ã—/dia no v3, repassa queixas.
- **Clic:** sÃ³ lÃª mÃ©tricas e **propÃµe** (cortar, subir, trocar), com as 4 regras escritas no cÃ³digo
  (sem OK nÃ£o gasta, teto diÃ¡rio, sÃ³ sobe com ROAS â‰¥ 1,5, corta rÃ¡pido). Sem API de anÃºncios atÃ© o Nei autorizar.
- Funil ARCKHÉ: o conteÃºdo Ã© grÃ¡tis â†’ o "produto" Ã© a entrada no ARCKHÉ AI / Telegram (link etiquetado por reel,
  para saber qual vÃ­deo trouxe a pessoa).

**Fase 4 â€” conteÃºdo sobre o caso**
- Explicavideo "Uma conta do zero a 4 milhÃµes de views com IA â€” e o que dÃ¡ dinheiro" (sem citar a fonte) + r7ex.
- Portal + tÃ³pico ARCKHÉ.VIDEOS.

## Travas
- Voz local, nÃ£o ElevenLabs. Meta Ads / API do Instagram para responder DM = API nÃ£o autorizada â†’ sÃ³ com OK explÃ­cito.
- NÃºmeros do caso sÃ£o dele, de uma semana, "nÃ£o Ã© promessa de renda": dizer isso se usar no vÃ­deo.
