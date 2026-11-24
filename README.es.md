# curiosidade-viral

[![Curiosidad viral](guia/assets/banner-es.jpg)](https://linnoff88-dev.github.io/

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## QuÃ© es

curiosidade-viral es un kit (una "skill" para Claude Code o Codex) que crea reels verticales de curiosidades sin que nadie aparezca: una voz explica y la pantalla muestra de cerca un objeto cotidiano. Sirve para quien quiere crear una cuenta de contenido corto sin grabar ni editar. El kit verifica el gancho antes de gastar, pide tu aprobaciÃ³n para un storyboard, graba la voz en tu computadora y monta el video con cÃ³digo. TambiÃ©n incluye dos agentes que leen mensajes y cifras de anuncios y solo proponen. Necesitas Node.js, ffmpeg, Python y Claude Code o Codex.

ðŸ“– GuÃ­a completa: **https://linnoff88-dev.github.io/

ðŸŽ¬ Video: **https://www.youtube.com/watch?v=TvcCIu0Rysk** Â· Short: https://youtube.com/shorts/bozJZre8N6U

**Reels de curiosidades sin mostrar el rostro, hechos con IA, y el modelo que convierte las visualizaciones en resultados.**

Una voz explica y la pantalla muestra, en grande y con textura, algo cotidiano (el refrigerador, la cebolla, el celular), con lo invisible dibujado encima. TÃº haces la pregunta; la IA investiga los datos con fuentes, escribe 4 ganchos, prepara el storyboard para que lo apruebes y solo entonces graba la voz (local) y renderiza el video (con cÃ³digo, sin IA de video).

Y como viralizar es la parte fÃ¡cil, el kit incluye el resto del modelo: **dos agentes que solo proponen** (Curio se ocupa de la cuenta, Clic se ocupa de los anuncios con 4 reglas escritas en cÃ³digo) y el **enlace etiquetado por reel**, para saber quÃ© atrajo a cada persona.


## QuÃ© hay aquÃ­

| Carpeta | QuÃ© es |
|---|---|
| `SKILL.md` | la skill (Claude Code / Codex): el proceso completo paso a paso |
| `metodo/` | las reglas: `gancho.md` (5 pruebas, formatos, prohibiciones), `roteiro.md` (bucle de curiosidad, duraciÃ³n, formato del JSON), `imagem.md` (el objeto siempre en pantalla, lo invisible dibujado, movimiento, sonido) |
| `ferramentas/` | `novo.py`, `gancho_check.py` (verificador), `storyboard.py`, `voz.py` (voz local sincronizada con la palabra), `montar.py`, `mezcla.py`, `preparar.py` |
| `motor/` | base del renderizado (HyperFrames + Three.js), fuentes locales |
| `agentes/` | `curio.md` + `curio_triagem.py`, `clic.md` + `clic_regras.py`, `link.py`, ejemplos |
| `exemplos/geladeira/` | el reel de demostraciÃ³n, del guion a la pÃ¡gina del reel (MP4 en [Releases](https://github.com/linnoff88-dev/curiosidade-viral/releases/tag/video-v1.0.0)) |
| `docs/caso-e-metodo.md` | el caso real (una semana, cuenta desde cero) y lo que enseÃ±a |
| `testes/` | `python3 -m unittest discover -s testes` |

## El proceso, de principio a fin

ðŸ§  = tÃº (director) Â· ðŸ¤– = la IA (Claude Code / Codex, con suscripciÃ³n) Â· âš™ï¸ = script

| # | Paso | QuiÃ©n | Comando |
|---|---|---|---|
| 1 | La pregunta del reel y quiÃ©n lo ve | ðŸ§  | â€” |
| 2 | Carpeta nueva | âš™ï¸ | `python3 ferramentas/novo.py <slug> "<pergunta>" --duracao 30` |
| 3 | Datos con fuentes (`fatos.md`) | ðŸ¤– | â€” |
| 4 | 4 ganchos + guion + escenas + texto de la publicaciÃ³n | ðŸ¤– | `exemplos/<slug>/roteiro.json`, `pie.txt` |
| 5 | Verificador | âš™ï¸ | `python3 ferramentas/gancho_check.py exemplos/<slug>` |
| 6 | **Storyboard: la Ãºnica instancia de aprobaciÃ³n** | âš™ï¸ â†’ ðŸ§  | `python3 ferramentas/storyboard.py exemplos/<slug> --abrir` |
| 7 | Voz local | âš™ï¸ | `python3 ferramentas/voz.py --projeto exemplos/<slug> exemplos/<slug>/roteiro.json` |
| 8 | ImÃ¡genes del objeto (3â€“5 vistas de lo mismo) | ðŸ¤– | Codex image_gen (suscripciÃ³n) o tus fotos |
| 9 | PÃ¡gina del reel | ðŸ¤– | `index.html` + `js/` (copia el ejemplo del refrigerador) |
| 10 | Reloj + mÃºsica + preparar | âš™ï¸ | `montar.py` â†’ `mezcla.py` â†’ `preparar.py` (sin GPU: `montar.py --sem-voz`) |
| 11 | Prueba + fotogramas estÃ¡ticos | âš™ï¸ â†’ ðŸ§  | `npx hyperframes check` Â· `npx hyperframes snapshot` |
| 12 | Renderizado | âš™ï¸ | `npx hyperframes render --output renders/<slug>.mp4` |
| 13 | Revisar el MP4 | ðŸ¤– + ðŸ§  | hoja de fotogramas + `checklists/antes-de-postar.md` |
| 14 | Enlace etiquetado | âš™ï¸ | `python3 agentes/link.py <url> --conta <conta> --onde reel --reel <slug>` |
| 15 | Publicar manualmente desde el celular | ðŸ§  | â€” |
| 16 | Curio: separa mensajes y propone respuestas (4 veces al dÃ­a) | âš™ï¸ â†’ ðŸ§  | `python3 agentes/curio_triagem.py mensagens.json --link <link> --estado estado.json` |
| 17 | Clic: propone reducir o aumentar anuncios segÃºn las 4 reglas | âš™ï¸ â†’ ðŸ§  | `python3 agentes/clic_regras.py metricas.json` |

## Instalar

```bash
git clone https://github.com/linnoff88-dev/curiosidade-viral.git
cd curiosidade-viral
bash instalar.sh
```

Necesita Node.js 22+, ffmpeg y Python 3 con numpy (Ubuntu/Debian: `sudo apt install python3-numpy`; Mac: `python3 -m pip install numpy`).

**Voz local (opcional, requiere GPU NVIDIA):** `voz.py` usa Chatterbox (clona tu voz a partir de 10â€“20 s de audio) y Whisper (mide el tiempo de cada palabra). Indica dÃ³nde estÃ¡n: `CHATTERBOX_PYTHON` (python del entorno de Chatterbox), `ARCKHÉVOX_DIR`
(carpeta con el venv de Whisper) y `VC_VOZ=/caminho/tu-voz.wav`. Sin GPU, omite la voz: `montar.py --sem-voz` crea el reel con subtÃ­tulos y mÃºsica.

Nada de esto llama a una API de pago.

## Las 6 lecciones del caso

1. Vende (u ofrece) lo que ya enseÃ±as: la pregunta mÃ¡s comÃºn era Â«Â¿cÃ³mo haces eso?Â».
2. Mide desde el primer minuto: un dÃ­a sin medir, 19 personas abrieron la pÃ¡gina de pago y nadie comprÃ³.
3. Concentra el presupuesto: unos pocos anuncios con presupuesto devolvieron cerca de 2 veces; muchos con poco presupuesto, cerca de la mitad.
4. Etiqueta cada enlace: una venta sin origen no se puede repetir.
5. Automatiza la atenciÃ³n, no las decisiones: los agentes proponen, tÃº decides.
6. El contenido orgÃ¡nico tambiÃ©n vende: la bio vendiÃ³ sin ningÃºn anuncio.

Las cifras del caso corresponden a una semana y no son una promesa de resultados.

Licencia MIT Â· ARCKHÉ Â· https://ARCKHÉ AI