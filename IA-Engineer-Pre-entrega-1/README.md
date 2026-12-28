# Pre-entrega 1 · Cliente de LLM multi-proveedor

Programa en Python que le hace la misma pregunta ("¿Qué es la entropía?") a un modelo de lenguaje de dos formas: esperando la respuesta completa y en **streaming**, pedazo a pedazo. El proveedor (OpenAI, Anthropic o un mock local) se elige desde el `.env`, sin tocar el código.

## Estructura

| Archivo | Qué hace |
|---|---|
| `main.py` | Punto de entrada: crea el cliente y pide la respuesta en modo normal y en streaming |
| `fabrica.py` | Patrón Factory: elige el cliente según `LLM_PROVIDER`; reintentos con timeout de 30 s y espera exponencial (2 s, 4 s) ante errores temporales (429, red, timeout) |
| `base.py` | Clase abstracta `BaseLLMClient`: el contrato `generate()` / `stream()` |
| `cliente_openai.py` | Cliente real de OpenAI (SDK asíncrono) |
| `cliente_anthropic.py` | Cliente real de Anthropic / Claude (SDK asíncrono) |
| `cliente_mock.py` | Cliente falso: no llama a ninguna API (sin internet ni costo) |
| `schemas.py` | Modelos Pydantic: `ChatMessage`, `GenerationParams`, `ModelResponse` |
| `config.py` | Lee el `.env` con `pydantic-settings`; las keys se guardan como `SecretStr` |
| `requirements.txt` | Dependencias con versión fija |
| `.env.example` | Plantilla de variables de entorno |

## Requisitos

- **Python 3.12** (se usa `asyncio.timeout`, disponible desde 3.11)
- Una API key de OpenAI o de Anthropic, solo si querés usar un proveedor real. Con `mock` no hace falta ninguna.

## 1. Crear el entorno virtual (Python 3.12)

Desde esta carpeta (`IA-Engineer-Pre-entrega-1`):

**Windows (PowerShell)**
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```
> Si PowerShell bloquea el script: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
> Si `py -3.12` dice que no está instalado: `winget install Python.Python.3.12`.

**macOS / Linux**
```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Comprobá la versión con `python --version` (debe decir `Python 3.12.x`).

## 2. Instalar las dependencias

```bash
pip install -r requirements.txt
```

## 3. Configurar las variables de entorno

Copiá la plantilla y editá el `.env`:

```bash
copy .env.example .env      # Windows
cp .env.example .env        # macOS / Linux
```

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `LLM_PROVIDER` | Proveedor activo: `openai`, `anthropic` o `mock` | `mock` |
| `OPENAI_API_KEY` | API key de OpenAI (solo si `LLM_PROVIDER=openai`) | — |
| `OPENAI_MODEL` | Modelo de OpenAI a usar | `gpt-6-luna` |
| `ANTHROPIC_API_KEY` | API key de Anthropic (solo si `LLM_PROVIDER=anthropic`) | — |
| `ANTHROPIC_MODEL` | Modelo de Anthropic a usar | `claude-haiku-5-5` |

Ejemplo para usar Claude:

```env
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-haiku-5-5
```

> El `.env` contiene secretos y **no se sube** al repositorio (está en `.gitignore`). Nunca subas tus keys.

## 4. Ejecutar

```bash
python main.py
```

Salida esperada con `LLM_PROVIDER=mock`:

```
--- Modo normal ---
[mock] La entropía mide el desorden de un sistema. Cuanto más desordenado está, mayor es su entropía.

--- Modo streaming ---
La entropía mide el desorden de un sistema. Cuanto más desordenado está, mayor es su entropía.
```

Para cambiar de proveedor, modificá `LLM_PROVIDER` en el `.env` y volvé a ejecutar; `main.py` no cambia.

## Manejo de errores

- Falta la API key del proveedor elegido: se muestra un mensaje claro y el programa termina sin traceback.
- Error temporal (429, red, timeout de 30 s): hasta 3 intentos, esperando el doble entre cada uno.
- Error sin arreglo (por ejemplo, key inválida): se avisa y el programa continúa sin caerse.
