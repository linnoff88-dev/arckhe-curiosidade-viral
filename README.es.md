# curiosidade-viral

[![Curiosidad viral](guia/assets/capa/capa.png)](https://linnoff88-dev.github.io/arckhe-curiosidade-viral/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## QuêÂ© es

curiosidade-viral es un kit (una "skill" para Claude Code o Codex) que crea reels verticales de curiosidades sin que nadie aparezca: una voz explica y la pantalla muestra de cerca un objeto cotidiano. Sirve para quien quiere crear una cuenta de contenido corto sin grabar ni editar. El kit verifica el gancho antes de gastar, pide tu aprobaciêÂ³n para un storyboard, graba la voz en tu computadora y monta el video con cêÂ³digo. TambiêÂ©n incluye dos agentes que leen mensajes y cifras de anuncios y solo proponen. Necesitas Node.js, ffmpeg, Python y Claude Code o Codex.

ê°Å¸ââ GuêÂ­a completa: **https://linnoff88-dev.github.io/arckhe-curiosidade-viral/

ê°Å¸Å½Â¬ Video: **https://www.youtube.com/watch?v=TvcCIu0Rysk** êÂ· Short: https://youtube.com/shorts/bozJZre8N6U

**Reels de curiosidades sin mostrar el rostro, hechos con IA, y el modelo que convierte las visualizaciones en resultados.**

Una voz explica y la pantalla muestra, en grande y con textura, algo cotidiano (el refrigerador, la cebolla, el celular), con lo invisible dibujado encima. TêÂº haces la pregunta; la IA investiga los datos con fuentes, escribe 4 ganchos, prepara el storyboard para que lo apruebes y solo entonces graba la voz (local) y renderiza el video (con cêÂ³digo, sin IA de video).

Y como viralizar es la parte fêÂ¡cil, el kit incluye el resto del modelo: **dos agentes que solo proponen** (Curio se ocupa de la cuenta, Clic se ocupa de los anuncios con 4 reglas escritas en cêÂ³digo) y el **enlace etiquetado por reel**, para saber quêÂ© atrajo a cada persona.


## QuêÂ© hay aquêÂ­

| Carpeta | QuêÂ© es |
|---|---|
| `SKILL.md` | la skill (Claude Code / Codex): el proceso completo paso a paso |
| `metodo/` | las reglas: `gancho.md` (5 pruebas, formatos, prohibiciones), `roteiro.md` (bucle de curiosidad, duraciêÂ³n, formato del JSON), `imagem.md` (el objeto siempre en pantalla, lo invisible dibujado, movimiento, sonido) |
| `ferramentas/` | `novo.py`, `gancho_check.py` (verificador), `storyboard.py`, `voz.py` (voz local sincronizada con la palabra), `montar.py`, `mezcla.py`, `preparar.py` |
| `motor/` | base del renderizado (HyperFrames + Three.js), fuentes locales |
| `agentes/` | `curio.md` + `curio_triagem.py`, `clic.md` + `clic_regras.py`, `link.py`, ejemplos |
| `exemplos/geladeira/` | el reel de demostraciêÂ³n, del guion a la pêÂ¡gina del reel (MP4 en [Releases](https://github.com/linnoff88-dev/arckhe-curiosidade-viral/releases/tag/video-v1.0.0)) |
| `docs/caso-e-metodo.md` | el caso real (una semana, cuenta desde cero) y lo que enseêÂ±a |
| `testes/` | `python3 -m unittest discover -s testes` |

## El proceso, de principio a fin

ê°Å¸Â§Â  = têÂº (director) êÂ· ê°Å¸Â¤â = la IA (Claude Code / Codex, con suscripciêÂ³n) êÂ· ê¢Å¡â¢ê¯Â¸Â = script

| # | Paso | QuiêÂ©n | Comando |
|---|---|---|---|
| 1 | La pregunta del reel y quiêÂ©n lo ve | ê°Å¸Â§Â  | ê¢â¬â |
| 2 | Carpeta nueva | ê¢Å¡â¢ê¯Â¸Â | `python3 ferramentas/novo.py <slug> "<pergunta>" --duracao 30` |
| 3 | Datos con fuentes (`fatos.md`) | ê°Å¸Â¤â | ê¢â¬â |
| 4 | 4 ganchos + guion + escenas + texto de la publicaciêÂ³n | ê°Å¸Â¤â | `exemplos/<slug>/roteiro.json`, `pie.txt` |
| 5 | Verificador | ê¢Å¡â¢ê¯Â¸Â | `python3 ferramentas/gancho_check.py exemplos/<slug>` |
| 6 | **Storyboard: la êÂºnica instancia de aprobaciêÂ³n** | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `python3 ferramentas/storyboard.py exemplos/<slug> --abrir` |
| 7 | Voz local | ê¢Å¡â¢ê¯Â¸Â | `python3 ferramentas/voz.py --projeto exemplos/<slug> exemplos/<slug>/roteiro.json` |
| 8 | ImêÂ¡genes del objeto (3ê¢â¬â5 vistas de lo mismo) | ê°Å¸Â¤â | Codex image_gen (suscripciêÂ³n) o tus fotos |
| 9 | PêÂ¡gina del reel | ê°Å¸Â¤â | `index.html` + `js/` (copia el ejemplo del refrigerador) |
| 10 | Reloj + mêÂºsica + preparar | ê¢Å¡â¢ê¯Â¸Â | `montar.py` ê¢â â `mezcla.py` ê¢â â `preparar.py` (sin GPU: `montar.py --sem-voz`) |
| 11 | Prueba + fotogramas estêÂ¡ticos | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `npx hyperframes check` êÂ· `npx hyperframes snapshot` |
| 12 | Renderizado | ê¢Å¡â¢ê¯Â¸Â | `npx hyperframes render --output renders/<slug>.mp4` |
| 13 | Revisar el MP4 | ê°Å¸Â¤â + ê°Å¸Â§Â  | hoja de fotogramas + `checklists/antes-de-postar.md` |
| 14 | Enlace etiquetado | ê¢Å¡â¢ê¯Â¸Â | `python3 agentes/link.py <url> --conta <conta> --onde reel --reel <slug>` |
| 15 | Publicar manualmente desde el celular | ê°Å¸Â§Â  | ê¢â¬â |
| 16 | Curio: separa mensajes y propone respuestas (4 veces al dêÂ­a) | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `python3 agentes/curio_triagem.py mensagens.json --link <link> --estado estado.json` |
| 17 | Clic: propone reducir o aumentar anuncios segêÂºn las 4 reglas | ê¢Å¡â¢ê¯Â¸Â ê¢â â ê°Å¸Â§Â  | `python3 agentes/clic_regras.py metricas.json` |

## Instalar

```bash
git clone https://github.com/linnoff88-dev/arckhe-curiosidade-viral.git
cd curiosidade-viral
bash instalar.sh
```

Necesita Node.js 22+, ffmpeg y Python 3 con numpy (Ubuntu/Debian: `sudo apt install python3-numpy`; Mac: `python3 -m pip install numpy`).

**Voz local (opcional, requiere GPU NVIDIA):** `voz.py` usa Chatterbox (clona tu voz a partir de 10ê¢â¬â20 s de audio) y Whisper (mide el tiempo de cada palabra). Indica dêÂ³nde estêÂ¡n: `CHATTERBOX_PYTHON` (python del entorno de Chatterbox), `ARCKHêVOX_DIR`
(carpeta con el venv de Whisper) y `VC_VOZ=/caminho/tu-voz.wav`. Sin GPU, omite la voz: `montar.py --sem-voz` crea el reel con subtêÂ­tulos y mêÂºsica.

Nada de esto llama a una API de pago.

## Las 6 lecciones del caso

1. Vende (u ofrece) lo que ya enseêÂ±as: la pregunta mêÂ¡s comêÂºn era êÂ«êÂ¿cêÂ³mo haces eso?êÂ».
2. Mide desde el primer minuto: un dêÂ­a sin medir, 19 personas abrieron la pêÂ¡gina de pago y nadie comprêÂ³.
3. Concentra el presupuesto: unos pocos anuncios con presupuesto devolvieron cerca de 2 veces; muchos con poco presupuesto, cerca de la mitad.
4. Etiqueta cada enlace: una venta sin origen no se puede repetir.
5. Automatiza la atenciêÂ³n, no las decisiones: los agentes proponen, têÂº decides.
6. El contenido orgêÂ¡nico tambiêÂ©n vende: la bio vendiêÂ³ sin ningêÂºn anuncio.

Las cifras del caso corresponden a una semana y no son una promesa de resultados.

Licencia MIT êÂ· ARCKHê êÂ· https://ARCKHê AI