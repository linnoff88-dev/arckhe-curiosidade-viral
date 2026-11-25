# curiosidade-viral

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![Curiosidade viral](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O curiosidade-viral êÂ© um kit (uma "skill" para o Claude Code ou o Codex) que faz reels verticais de curiosidade sem aparecer ninguêÂ©m: uma voz explica e a tela mostra, de perto, um objeto do dia a dia. Serve para quem quer criar uma conta de conteêÂºdo curto sem gravar e sem editar. O kit confere o gancho antes de gastar, pede a sua aprovaêÂ§êÂ£o num storyboard, grava a voz no seu computador e monta o vêÂ­deo em cêÂ³digo. Traz tambêÂ©m dois agentes que leem mensagens e nêÂºmeros de anêÂºncios e sêÂ³ propêÂµem. Precisa de Node.js, ffmpeg, Python e o Claude Code ou o Codex.

ê°Å¸ââ Guia completo: **https://linnoff88-dev.github.io/

ê°Å¸Å½Â¬ VêÂ­deo: **https://www.youtube.com/watch?v=TvcCIu0Rysk** êÂ· Short: https://youtube.com/shorts/bozJZre8N6U

**Reels de curiosidade sem rosto feitos por IA, e o modelo que transforma views em resultado.**

Uma voz explica e a tela mostra, grande e com textura, a coisa do dia a dia (a geladeira, a cebola, o celular), com o
invisêÂ­vel desenhado por cima. VocêÂª dêÂ¡ a pergunta; a IA pesquisa os fatos com fonte, escreve 4 ganchos, monta o
storyboard para vocêÂª aprovar e sêÂ³ entêÂ£o grava a voz (local) e renderiza o vêÂ­deo (em cêÂ³digo, sem IA de vêÂ­deo).

E como viralizar êÂ© a parte fêÂ¡cil, o kit traz o resto do modelo: **dois agentes que sêÂ³ propêÂµem** (Curio cuida da conta,
Clic cuida dos anêÂºncios com 4 regras escritas em cêÂ³digo) e o **link etiquetado por reel**, para saber o que trouxe cada pessoa.


## O que tem aqui

| Pasta | O que êÂ© |
|---|---|
| `SKILL.md` | a skill (Claude Code / Codex): o passo a passo inteiro |
| `metodo/` | as regras: `gancho.md` (5 testes, formas, proibidos), `roteiro.md` (laêÂ§o de curiosidade, duraêÂ§êÂ£o, formato do JSON), `imagem.md` (a coisa sempre na tela, o invisêÂ­vel desenhado, movimento, som) |
| `ferramentas/` | `novo.py`, `gancho_check.py` (verificador), `storyboard.py`, `voz.py` (voz local presa êÂ  palavra), `montar.py`, `mezcla.py`, `preparar.py` |
| `motor/` | base do render (HyperFrames + Three.js), fontes locais |
| `agentes/` | `curio.md` + `curio_triagem.py`, `clic.md` + `clic_regras.py`, `link.py`, exemplos |
| `exemplos/geladeira/` | o reel de demonstraêÂ§êÂ£o, do roteiro êÂ  pêÂ¡gina do reel (MP4 em [Releases](https://github.com/linnoff88-dev/curiosidade-viral/releases/tag/video-v1.0.0)) |
| `docs/caso-e-metodo.md` | o caso real (uma semana, conta do zero) e o que ele ensina |
| `testes/` | `python3 -m unittest discover -s testes` |

## O processo, do inêÂ­cio ao fim

ê°Å¸Â§Â  = vocêÂª (diretor) êÂ· ê°Å¸Â¤â = a IA (Claude Code / Codex, pela assinatura) êÂ· ê¢Å¡â¢ê¯Â¸Â = script

| # | Passo | Quem | Comando |
|---|---|---|---|
| 1 | A pergunta do reel e quem assiste | ê°Å¸Â§Â  | ê¢â¬â |
| 2 | Pasta nova | ê¢Å¡â¢ê¯Â¸Â | `python3 ferramentas/novo.py <slug> "<pergunta>" --duracao 30` |
| 3 | Fatos com fonte (`fatos.md`) | ê°Å¸Â¤â | ê¢â¬â |
| 4 | 4 ganchos + roteiro + cenas + texto do post | ê°Å¸Â¤â | `exemplos/<slug>/roteiro.json`, `pie.txt` |
| 5 | Verificador | ê¢Å¡â¢ê¯Â¸Â | `python3 ferramentas/gancho_check.py exemplos/<slug>` |
| 6 | **Storyboard: a êÂºnica parada para aprovar** | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `python3 ferramentas/storyboard.py exemplos/<slug> --abrir` |
| 7 | Voz local | ê¢Å¡â¢ê¯Â¸Â | `python3 ferramentas/voz.py --projeto exemplos/<slug> exemplos/<slug>/roteiro.json` |
| 8 | Imagens do objeto (3ê¢â¬â5 vistas da mesma coisa) | ê°Å¸Â¤â | Codex image_gen (assinatura) ou fotos suas |
| 9 | PêÂ¡gina do reel | ê°Å¸Â¤â | `index.html` + `js/` (copie o exemplo da geladeira) |
| 10 | RelêÂ³gio + mêÂºsica + preparar | ê¢Å¡â¢ê¯Â¸Â | `montar.py` ê¢â â `mezcla.py` ê¢â â `preparar.py` (sem GPU: `montar.py --sem-voz`) |
| 11 | Teste + quadros parados | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `npx hyperframes check` êÂ· `npx hyperframes snapshot` |
| 12 | Render | ê¢Å¡â¢ê¯Â¸Â | `npx hyperframes render --output renders/<slug>.mp4` |
| 13 | Conferir o MP4 | ê°Å¸Â¤â + ê°Å¸Â§Â  | folha de quadros + `checklists/antes-de-postar.md` |
| 14 | Link etiquetado | ê¢Å¡â¢ê¯Â¸Â | `python3 agentes/link.py <url> --conta <conta> --onde reel --reel <slug>` |
| 15 | Postar êÂ  mêÂ£o, pelo celular | ê°Å¸Â§Â  | ê¢â¬â |
| 16 | Curio: separa mensagens e propêÂµe respostas (4êâ/dia) | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `python3 agentes/curio_triagem.py mensagens.json --link <link> --estado estado.json` |
| 17 | Clic: propêÂµe cortar/subir anêÂºncios dentro das 4 regras | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `python3 agentes/clic_regras.py metricas.json` |

## Instalar

```bash
git clone https://github.com/linnoff88-dev/curiosidade-viral.git
cd curiosidade-viral
bash instalar.sh
```

Precisa de Node.js 22+, ffmpeg e Python 3 com numpy (Ubuntu/Debian: `sudo apt install python3-numpy`; Mac: `python3 -m pip install numpy`).

**Voz local (opcional, precisa de GPU NVIDIA):** o `voz.py` usa o Chatterbox (clona a sua voz a partir de 10ê¢â¬â20 s de êÂ¡udio) e o
Whisper (tempo de cada palavra). Aponte onde estêÂ£o: `CHATTERBOX_PYTHON` (python do ambiente do Chatterbox), `ARCKHêVOX_DIR`
(pasta com o venv do Whisper) e `VC_VOZ=/caminho/sua-voz.wav`. Sem GPU, pule a voz: `montar.py --sem-voz` faz o reel com legenda e mêÂºsica.

Nada aqui chama API paga.

## As 6 liêÂ§êÂµes do caso

1. Venda (ou ofereêÂ§a) o que vocêÂª jêÂ¡ ensina: a pergunta mais comum era "como vocêÂª faz isso?".
2. MeêÂ§a desde o primeiro minuto: um dia sem medir, 19 abriram o pagamento e ninguêÂ©m comprou.
3. Concentre a verba: poucos anêÂºncios com verba devolveram cerca de 2 vezes; muitos com pouca, cerca de metade.
4. Etiquete cada link: venda sem origem nêÂ£o se repete.
5. Automatize o atendimento, nêÂ£o as decisêÂµes: os agentes propêÂµem, vocêÂª decide.
6. O orgêÂ¢nico tambêÂ©m vende: a bio vendeu sem anêÂºncio nenhum.

Os nêÂºmeros do caso sêÂ£o de uma semana e nêÂ£o sêÂ£o promessa de resultado.

LicenêÂ§a MIT êÂ· ARCKHê êÂ· https://ARCKHê AI

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>