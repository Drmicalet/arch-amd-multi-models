# Multi-Model Server

Servidor multi-modelo de IA con soporte nativo para GPU AMD ROCm. Ejecuta Ollama, llama.cpp y vLLM en un único contenedor optimizado.

## ⚠️ Importante: Modelos NO incluidos

**Esta imagen NO incluye los modelos LLM**. Debes proporcionar tus propios modelos montando un volumen.

### Recomendación: Usar contenedor de datos

Recomendamos montar los modelos desde un contenedor de datos dedicado:

```bash
docker pull ghcr.io/drmicalet/arch-amd-models-data:latest
```

## Características

| Motor | Puerto | Descripción |
|-------|--------|-------------|
| **Ollama** | 11434 | API REST compatible con OpenAI |
| **llama.cpp** | 8080 | Servidor HTTP para inferencia GGUF |
| **vLLM** | 8000 | Inferencia de alto rendimiento |
| **MLflow** | 5000 | Tracking de experimentos |

## Requisitos

- **GPU AMD** RDNA2/RDNA3
- **VRAM**: 16GB+ recomendado
- **ROCm 6.x**

```bash
# RX 6900 XT / 6950 XT
export HSA_OVERRIDE_GFX_VERSION=10.3.0

# RX 7900 XT / XTX
export HSA_OVERRIDE_GFX_VERSION=11.0.0
```

## Uso Rápido

```bash
docker run -d \
  --name multi-models \
  --device /dev/kfd \
  --device /dev/dri \
  -e HSA_OVERRIDE_GFX_VERSION=10.3.0 \
  -v ~/models:/data/models:ro \
  -p 11434:11434 \
  ghcr.io/drmicalet/arch-amd-multi-models:latest
```

## Descarga

```bash
docker pull ghcr.io/drmicalet/arch-amd-multi-models:latest
```

## Licencia

GPL-3.0

## Autor

**Drmicalet** - [GitHub](https://github.com/Drmicalet)
