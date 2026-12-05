# Entorno

Datos de Ollama en **win1**. Instantánea del 12-11-2026, revisada el 5-12-2026. Sin IPs: se usa el nombre `win1`.

- **Máquina:** win1 (Windows, GTX 1060 de 6 GB). El Acer no tiene Ollama.
- **Versión:** 0.40.16 (`ollama version is 0.40.16`).
- **API local:** `http://127.0.0.1:11434`.
- **Desde el Acer (comprobado el 5-12-2026):** `curl http://win1:11434/api/version` y `curl http://win1:11434/api/tags` responden.
- **Controlador NVIDIA:** 582.78 (5-12-2026). El 12-11-2026 era 560.94, CUDA 12.6 (`docs/nvidia-smi-2026-11-12.txt`). Ese día `qwen3:4b` corría al 100 % en la GPU.
- **Heimdall** (cuando se instale en win1) debe usar `http://localhost:11434` en `HEIMDALL_OLLAMA_URL`, no el nombre `win1`.

La lista de modelos está en [modelos.md](modelos.md).
