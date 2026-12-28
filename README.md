# IA_Engineer_CoderHouse

Repositorio con las entregas del curso **IA Engineer** de Coderhouse. Cada entrega está en su propia carpeta.

| Carpeta | Contenido |
|---|---|
| [IA-Engineer-Pre-entrega-1](IA-Engineer-Pre-entrega-1/) | Cliente de LLM multi-proveedor (OpenAI, Anthropic y mock) con streaming y reintentos |

---

## Pre-entrega 1: cliente de LLM multi-proveedor

Un programa en Python que le hace la misma pregunta ("¿Qué es la entropía?") a un modelo de lenguaje de dos formas: esperando la respuesta completa y en **streaming**, pedazo a pedazo. El proveedor se elige en el archivo `.env`, sin tocar el código.

### Cómo está armado

| Archivo | Qué hace |
|---|---|
| `main.py` | Punto de entrada: crea el cliente y pide la respuesta en modo normal y en streaming |
| `fabrica.py` | **Patrón Factory**: elige el cliente según `LLM_PROVIDER`; reintentos con timeout de 30 s y espera exponencial (2 s, 4 s…) ante errores temporales (429, red, timeout) |
| `base.py` | Clase abstracta `BaseLLMClient`: el contrato `generate()` / `stream()` que cumplen todos los clientes |
| `cliente_openai.py` | Cliente real de OpenAI (SDK asíncrono) |
| `cliente_anthropic.py` | Cliente real de Anthropic / Claude (SDK asíncrono) |
| `cliente_mock.py` | Cliente falso: no llama a ninguna API, sirve para probar sin internet y sin gastar |
| `schemas.py` | Modelos Pydantic: `ChatMessage`, `GenerationParams`, `ModelResponse` |
| `config.py` | Lee el `.env` con `pydantic-settings`; las API keys se guardan como `SecretStr` |

### Requisitos

- Python **3.12** (como mínimo 3.11, porque se usa `asyncio.timeout`)
- Dependencias con versión fija en [`requirements.txt`](IA-Engineer-Pre-entrega-1/requirements.txt)

### Cómo correrlo (resumen)

```powershell
cd IA-Engineer-Pre-entrega-1
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

copy .env.example .env   # y completar las keys si se usa openai o anthropic
python main.py
```

Guía completa paso a paso (entorno, dependencias, variables y ejecución): [IA-Engineer-Pre-entrega-1/README.md](IA-Engineer-Pre-entrega-1/README.md).

### Configuración (`.env`)

```env
LLM_PROVIDER=mock            # openai | anthropic | mock (mock no necesita key)
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-6-luna
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-haiku-5-5
```

Para usar otro proveedor, basta con cambiar `LLM_PROVIDER` y volver a correr el programa; `main.py` no se modifica.

> El archivo `.env` con las keys reales **no se sube** al repositorio (está en `.gitignore`). Solo se sube `.env.example`.
