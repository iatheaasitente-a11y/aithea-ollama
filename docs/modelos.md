# Modelos

Lista de **win1**, tomada de `ollama list` el **12-11-2026** (`docs/ollama-list-2026-11-12.txt`). El 5-12-2026 seguían los 11 de base. Tamaño = lo que ocupa en disco. Con 6 GB de VRAM cabe **un modelo de unos 4B a la vez**; Ollama los intercambia.

## Base (ya en win1)

| Modelo | Tamaño | Para qué |
|---|---|---|
| `qwen3:4b` | 2,5 GB | Texto de Heimdall (el principal) |
| `qwen3:4b-instruct-2507-q4_K_M` | 2,5 GB | Variante instruct |
| `qwen3.5:4b` | 3,3 GB | Texto |
| `gemma3:4b` | 3,4 GB | Texto |
| `phi4-mini` | 2,5 GB | Texto |
| `llama3.2:3b` | 2,0 GB | Tareas ligeras |
| `llama3.2:1b` | 1,3 GB | Clasificar cosas sencillas |
| `qwen2.5:1.5b` | 986 MB | Muy rápido |
| `qwen3-vl:2b` | 1,9 GB | Imagen |
| `moondream` | 1,7 GB | Imagen |
| `glm-ocr` | 2,7 GB | OCR |

Para ver la lista real: `ollama list` en win1, o `curl http://win1:11434/api/tags` desde el Acer.

## Extra y opcional (aún no en win1)

Propuestos en el plan de la oficina (`aithea`, `infra/maquinas/win1/modelos.txt`). No se bajan solos.

| Modelo | Tamaño | Nivel |
|---|---|---|
| `nomic-embed-text` | 274 MB | extra (memoria / búsqueda) |
| `qwen2.5-coder:3b` | 1,9 GB | extra (código sencillo) |
| `qwen2.5-coder:7b` | 4,7 GB | opcional (justo en 6 GB) |

## win2 (si Thea lo pide)

Solo modelos **pequeños**, pensados para CPU o una GPU modesta. Lista: `infra/maquinas/win2/modelos.txt` en `aithea` (base: `llama3.2:1b`, `qwen2.5:1.5b`, `nomic-embed-text`). Aún no está instalado.

Sin resultados de velocidad validados más allá de que `qwen3:4b` en win1 corría al 100 % en la GPU el 5-12-2026. Se miden con `ollama run` cuando Thea lo pida.
