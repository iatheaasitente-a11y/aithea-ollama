# aithea-ollama

Configuración y pruebas manuales de Ollama.

## Estado (5 de diciembre de 2026)

- **Dónde corre:** en **win1** (Windows con una GTX 1060 de 6 GB). El Acer no lleva Ollama: le habla por la red. En **win2** Ollama es opcional y solo para modelos pequeños (el plan de la oficina lo instala con `-ConOllama` si Thea lo pide).
- **Versión en win1:** 0.40.16 (anotada el 12-11-2026 y confirmada el 5-12-2026). Hay 11 modelos base. Desde el Acer, Ollama **responde**: `curl http://win1:11434/api/version`.
- **GPU:** con 6 GB de VRAM cabe **un modelo de unos 4B a la vez**. El 5-12-2026, `qwen3:4b` corría al 100 % en la GPU (controlador NVIDIA 582.78).
- La lista de modelos, tamaños y extras está en [docs/modelos.md](docs/modelos.md). El entorno, en [docs/entorno.md](docs/entorno.md).

El plan de descargas de la oficina (qué instalar en cada máquina, modelos extra, scripts) está en el repo privado [aithea](https://github.com/iatheaasitente-a11y/aithea), rama `grok/plan-descargas` (`docs/trabajo/plan-descargas.md` e `infra/maquinas/win1/modelos.txt`).
