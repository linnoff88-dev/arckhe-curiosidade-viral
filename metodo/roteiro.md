# O roteiro: fazer a pessoa ficar atêÂ© o fim

O Instagram e o TikTok mostram o reel para mais gente quando ele êÂ© visto **inteiro** e quando êÂ© **enviado** a alguêÂ©m.
O roteiro existe para isso.

## Antes de escrever, 4 linhas

1. **Quem assiste** e o que essa pessoa usa ou jêÂ¡ viu que o tema toca.
2. **O puxêÂ£o**: o que torna o tema quase inacreditêÂ¡vel para essa pessoa. Um sêÂ³.
3. **A pergunta** que o gancho deixa. SêÂ³ êÂ© respondida inteira no fim.
4. **A prova**: os fatos do `fatos.md` que respondem, cada um com nêÂºmero ou coisa com nome e a fonte.

## As regras

- **Fala de amigo.** Frases com cola ("entêÂ£o", "por isso", "sêÂ³ que"), nada de frase de livro.
- **Uma crianêÂ§a de 10 anos entende** de primeira, sem voltar o vêÂ­deo.
- **LaêÂ§o de curiosidade:** cada frase responde o que a anterior deixou e abre a prêÂ³xima pergunta.
- **Uma coisa sêÂ³:** o vêÂ­deo inteiro conta o que o gancho abriu.
- **Nenhuma frase sobra:** se tirar e nada se perde, tire.
- **O concreto ganha:** coisa com nome, nêÂºmero que dêÂ¡ para sentir, cena que a pessoa jêÂ¡ viveu.
- **O fim vira o gancho do avesso:** a êÂºltima frase antes do fecho responde a pergunta e mostra a coisa de sempre de outro jeito.
- **Fato com fonte ou fora.** Cada nêÂºmero no `fatos.md` com link e a frase exata, conferido no dia.
- **Escreva o fim logo depois do gancho.** O meio êÂ© o caminho de um atêÂ© o outro.

## DuraêÂ§êÂ£o

Cerca de **2,7 palavras por segundo**: 15 s ê¢â°Ë 40 palavras, 30 s ê¢â°Ë 80, 45 s ê¢â°Ë 120, 60 s ê¢â°Ë 160.
Curiosidade: ~30 s. Produto ou serviêÂ§o: 20ê¢â¬â35 s. NêÂ£o estique para caber no tempo.

## Fecho

O fecho êÂ© sempre o mesmo da conta (fica em `preferencias.md`). No ARCKHê:
"Manda para quem sempre te pergunta isso." ou "Tem mais no ARCKHê AI."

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
              "imagem": "geladeira de perto, grade de trêÂ¡s vermelha soltando ondas de calor"},
  "reserva": [
    {"texto": "ê¢â¬Â¦", "forma": "numero", "imagem": "ê¢â¬Â¦"},
    {"texto": "ê¢â¬Â¦", "forma": "objeto", "imagem": "ê¢â¬Â¦"},
    {"texto": "ê¢â¬Â¦", "forma": "pergunta", "imagem": "ê¢â¬Â¦"}
  ],
  "fecho": "Manda para quem deixa a porta aberta.",
  "blocos": [
    {"id": "b0", "cena": "gancho", "frases": [{"id": "g", "texto": "Sua geladeira esquenta a sua cozinha.", "chave": "esquenta"}]},
    {"id": "b1", "cena": "porta", "frases": [{"id": "f1", "texto": "E nêÂ£o, nêÂ£o êÂ© por causa da luz.", "chave": "luz"}]}
  ],
  "cenas": {
    "gancho": {"entrada": "corte", "que": "geladeira cheia na tela, grade de trêÂ¡s acende vermelha",
               "boceto": {"tipo": "objeto", "texto": "ESQUENTA"}, "som": ""},
    "porta":  {"entrada": "corte", "que": "ê¢â¬Â¦", "boceto": {"tipo": "cifra", "texto": "35 êÂ°C", "detalhe": "atrêÂ¡s da geladeira"}}
  }
}
```

- `blocos[0]` êÂ© o gancho escolhido (a mesma frase de `gancho.texto`).
- `chave`: a palavra da frase que vai destacada. Uma por frase, no mêÂ¡ximo. Lidas em sequêÂªncia, as chaves contam o vêÂ­deo.
- `cenas.<nome>.boceto.tipo`: `objeto`, `cifra`, `comparar` ("Antes|Depois"), `lista` ("Um|Dois|TrêÂªs"), `dentro`
  (a coisa por dentro), `celular` (o fecho no celular). O storyboard desenha cada um.
- `pie.txt` (ao lado): o texto do post. Primeira linha engancha; sem hashtag; sem travessêÂ£o longo.
