# curiosidade-viral

[![Viral curiosity](https://linnoff88-dev.github.io/arckhe-curiosidade-viral/guia/)](https://linnoff88-dev.github.io/arckhe-curiosidade-viral/

**ðŸ‡§ðŸ‡· [Português](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [Espaê±ol](README.es.md)**

## What it is

curiosidade-viral is a kit (a "skill" for Claude Code or Codex) that makes vertical curiosity reels without anyone appearing on camera: a voice explains while the screen shows an everyday object up close. Itâ€™s for anyone who wants to create a short-form content account without filming or editing. The kit checks the hook before you spend, asks for your approval on a storyboard, records the voice on your computer, and assembles the video with code. It also includes two agents that read messages and ad metrics and only make recommendations. You need Node.js, ffmpeg, Python, and Claude Code or Codex.

ðŸ“– Full guide: **https://linnoff88-dev.github.io/arckhe-curiosidade-viral/

ðŸŽ¬ Video: **https://www.youtube.com/watch?v=TvcCIu0Rysk** Â· Short: https://youtube.com/shorts/bozJZre8N6U

**Faceless AI curiosity reels, and the model that turns views into results.**

A voice explains while the screen shows an everyday object (the refrigerator, the onion, the phone) large and textured, with the invisible drawn over it. You provide the question; AI researches the facts with sources, writes 4 hooks, assembles the storyboard for your approval, and only then records the voice (locally) and renders the video (in code, without video AI).

And since going viral is the easy part, the kit includes the rest of the model: **two agents that only make recommendations** (Curio takes care of the account, Clic takes care of the ads with 4 rules written in code) and the **link tagged for each reel**, so you can see what brought each person in.


## Whatâ€™s included

| Folder | What it is |
|---|---|
| `SKILL.md` | the skill (Claude Code / Codex): the full step-by-step |
| `metodo/` | the rules: `gancho.md` (5 tests, formats, prohibited elements), `roteiro.md` (curiosity loop, duration, JSON format), `imagem.md` (the object always on screen, the invisible drawn, movement, sound) |
| `ferramentas/` | `novo.py`, `gancho_check.py` (checker), `storyboard.py`, `voz.py` (local voice aligned to the word), `montar.py`, `mezcla.py`, `preparar.py` |
| `motor/` | render base (HyperFrames + Three.js), local fonts |
| `agentes/` | `curio.md` + `curio_triagem.py`, `clic.md` + `clic_regras.py`, `link.py`, examples |
| `exemplos/geladeira/` | the demo reel, from script to the reel page (MP4 in [Releases](https://github.com/linnoff88-dev/arckhe-curiosidade-viral/releases/tag/video-v1.0.0)) |
| `docs/caso-e-metodo.md` | the real case (one week, an account from scratch) and what it teaches |
| `testes/` | `python3 -m unittest discover -s testes` |

## The process, from start to finish

ðŸ§  = you (director) Â· ðŸ¤– = AI (Claude Code / Codex, via subscription) Â· âš™ï¸ = script

| # | Step | Who | Command |
|---|---|---|---|
| 1 | The reelâ€™s question and who watches | ðŸ§  | â€” |
| 2 | New folder | âš™ï¸ | `python3 ferramentas/novo.py <slug> "<pergunta>" --duracao 30` |
| 3 | Sourced facts (`fatos.md`) | ðŸ¤– | â€” |
| 4 | 4 hooks + script + scenes + post copy | ðŸ¤– | `exemplos/<slug>/roteiro.json`, `pie.txt` |
| 5 | Checker | âš™ï¸ | `python3 ferramentas/gancho_check.py exemplos/<slug>` |
| 6 | **Storyboard: the only approval checkpoint** | âš™ï¸ â†’ ðŸ§  | `python3 ferramentas/storyboard.py exemplos/<slug> --abrir` |
| 7 | Local voice | âš™ï¸ | `python3 ferramentas/voz.py --projeto exemplos/<slug> exemplos/<slug>/roteiro.json` |
| 8 | Object images (3â€“5 views of the same thing) | ðŸ¤– | Codex image_gen (subscription) or your own photos |
| 9 | Reel page | ðŸ¤– | `index.html` + `js/` (copy the refrigerator example) |
| 10 | Clock + music + prepare | âš™ï¸ | `montar.py` â†’ `mezcla.py` â†’ `preparar.py` (no GPU: `montar.py --sem-voz`) |
| 11 | Test + still frames | âš™ï¸ â†’ ðŸ§  | `npx hyperframes check` Â· `npx hyperframes snapshot` |
| 12 | Render | âš™ï¸ | `npx hyperframes render --output renders/<slug>.mp4` |
| 13 | Review the MP4 | ðŸ¤– + ðŸ§  | storyboard sheet + `checklists/antes-de-postar.md` |
| 14 | Tagged link | âš™ï¸ | `python3 agentes/link.py <url> --conta <conta> --onde reel --reel <slug>` |
| 15 | Post manually from your phone | ðŸ§  | â€” |
| 16 | Curio: sorts messages and suggests replies (4ê—/day) | âš™ï¸ â†’ ðŸ§  | `python3 agentes/curio_triagem.py mensagens.json --link <link> --estado estado.json` |
| 17 | Clic: suggests pausing/scaling ads within the 4 rules | âš™ï¸ â†’ ðŸ§  | `python3 agentes/clic_regras.py metricas.json` |

## Install

```bash
git clone https://github.com/linnoff88-dev/arckhe-curiosidade-viral.git
cd curiosidade-viral
bash instalar.sh
```

Requires Node.js 22+, ffmpeg, and Python 3 with numpy (Ubuntu/Debian: `sudo apt install python3-numpy`; Mac: `python3 -m pip install numpy`).

**Local voice (optional, requires an NVIDIA GPU):** `voz.py` uses Chatterbox (clones your voice from 10â€“20 seconds of audio) and Whisper (word-level timing). Point these to their locations: `CHATTERBOX_PYTHON` (Python interpreter in the Chatterbox environment), `ARCKHÉVOX_DIR` (folder containing the Whisper venv), and `VC_VOZ=/path/to/your-voice.wav`. Without a GPU, skip the voice: `montar.py --sem-voz` creates the reel with captions and music.

Nothing here calls a paid API.

## The 6 lessons from the case

1. Sell (or offer) what you already teach: the most common question was â€œhow do you do that?â€
2. Measure from the first minute: one day without tracking, 19 people opened the payment page and nobody bought.
3. Concentrate the budget: a few ads with budget returned about 2ê—; many with little budget returned about half.
4. Tag every link: a sale without a source canâ€™t be repeated.
5. Automate customer service, not decisions: the agents make recommendations; you decide.
6. Organic content sells too: the bio generated sales without any ads.

The case numbers are from one week and are not a promise of results.

MIT License Â· ARCKHÉ Â· https://ARCKHÉ AI