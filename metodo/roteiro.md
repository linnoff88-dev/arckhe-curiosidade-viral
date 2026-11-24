# O roteiro: fazer a pessoa ficar atÃ© o fim

O Instagram e o TikTok mostram o reel para mais gente quando ele Ã© visto **inteiro** e quando Ã© **enviado** a alguÃ©m.
O roteiro existe para isso.

## Antes de escrever, 4 linhas

1. **Quem assiste** e o que essa pessoa usa ou jÃ¡ viu que o tema toca.
2. **O puxÃ£o**: o que torna o tema quase inacreditÃ¡vel para essa pessoa. Um sÃ³.
3. **A pergunta** que o gancho deixa. SÃ³ Ã© respondida inteira no fim.
4. **A prova**: os fatos do `fatos.md` que respondem, cada um com nÃºmero ou coisa com nome e a fonte.

## As regras

- **Fala de amigo.** Frases com cola ("entÃ£o", "por isso", "sÃ³ que"), nada de frase de livro.
- **Uma crianÃ§a de 10 anos entende** de primeira, sem voltar o vÃ­deo.
- **LaÃ§o de curiosidade:** cada frase responde o que a anterior deixou e abre a prÃ³xima pergunta.
- **Uma coisa sÃ³:** o vÃ­deo inteiro conta o que o gancho abriu.
- **Nenhuma frase sobra:** se tirar e nada se perde, tire.
- **O concreto ganha:** coisa com nome, nÃºmero que dÃ¡ para sentir, cena que a pessoa jÃ¡ viveu.
- **O fim vira o gancho do avesso:** a Ãºltima frase antes do fecho responde a pergunta e mostra a coisa de sempre de outro jeito.
- **Fato com fonte ou fora.** Cada nÃºmero no `fatos.md` com link e a frase exata, conferido no dia.
- **Escreva o fim logo depois do gancho.** O meio Ã© o caminho de um atÃ© o outro.

## DuraÃ§Ã£o

Cerca de **2,7 palavras por segundo**: 15 s â‰ˆ 40 palavras, 30 s â‰ˆ 80, 45 s â‰ˆ 120, 60 s â‰ˆ 160.
Curiosidade: ~30 s. Produto ou serviÃ§o: 20â€“35 s. NÃ£o estique para caber no tempo.

## Fecho

O fecho Ã© sempre o mesmo da conta (fica em `preferencias.md`). No ARCKHÉ:
"Manda para quem sempre te pergunta isso." ou "Tem mais no ARCKHÉ AI."

## roteiro.json

O mesmo formato do reel-ciencia-3d (blocos e frases, que o `voz.py` e o `montar.py` leem), com quatro campos a mais:

```json
{
  "id": "geladeira",
  "voz": "nei",
  "duracao": 30,
  "publico": "adulto que tem geladeira em casa",
  "pergunta": "por que a geladeira esquenta a cozinha?",
  "gancho":  {"texto": "Sua geladeira esquenta a sua cozinha.", "forma": "contrario",
              "imagem": "geladeira de perto, grade de trÃ¡s vermelha soltando ondas de calor"},
  "reserva": [
    {"texto": "â€¦", "forma": "numero", "imagem": "â€¦"},
    {"texto": "â€¦", "forma": "objeto", "imagem": "â€¦"},
    {"texto": "â€¦", "forma": "pergunta", "imagem": "â€¦"}
  ],
  "fecho": "Manda para quem deixa a porta aberta.",
  "blocos": [
    {"id": "b0", "cena": "gancho", "frases": [{"id": "g", "texto": "Sua geladeira esquenta a sua cozinha.", "chave": "esquenta"}]},
    {"id": "b1", "cena": "porta", "frases": [{"id": "f1", "texto": "E nÃ£o, nÃ£o Ã© por causa da luz.", "chave": "luz"}]}
  ],
  "cenas": {
    "gancho": {"entrada": "corte", "que": "geladeira cheia na tela, grade de trÃ¡s acende vermelha",
               "boceto": {"tipo": "objeto", "texto": "ESQUENTA"}, "som": ""},
    "porta":  {"entrada": "corte", "que": "â€¦", "boceto": {"tipo": "cifra", "texto": "35 Â°C", "detalhe": "atrÃ¡s da geladeira"}}
  }
}
```

- `blocos[0]` Ã© o gancho escolhido (a mesma frase de `gancho.texto`).
- `chave`: a palavra da frase que vai destacada. Uma por frase, no mÃ¡ximo. Lidas em sequÃªncia, as chaves contam o vÃ­deo.
- `cenas.<nome>.boceto.tipo`: `objeto`, `cifra`, `comparar` ("Antes|Depois"), `lista` ("Um|Dois|TrÃªs"), `dentro`
  (a coisa por dentro), `celular` (o fecho no celular). O storyboard desenha cada um.
- `pie.txt` (ao lado): o texto do post. Primeira linha engancha; sem hashtag; sem travessÃ£o longo.
