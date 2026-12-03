# Hunters Lab — Documentación de Integración Webhook API

Guía técnica completa para conectar **Agentes de IA**, **n8n**, **Make.com**, **Zapier** o scripts personalizados con el servidor API REST local de **Hunters Lab** (disponible en el plan **ELITE**).

---

## 1. Conexión y Autenticación

- **URL Base:** `http://127.0.0.1:8765` (o `http://<IP_LAN>:<PUERTO>` si escuchas en `0.0.0.0`, y `http://127.0.0.1:8765/v1` para cualquier SDK oficial de OpenAI).
- **Encabezados de Autenticación soportados:** todas las rutas protegidas aceptan indistintamente `Authorization: Bearer <TU_CLAVE_API>` o `X-API-Key: <TU_CLAVE_API>`:
  ```http
  Authorization: Bearer <TU_CLAVE_API>
  X-API-Key: <TU_CLAVE_API>
  Content-Type: application/json
  ```
- **Almacenamiento Local:** los resultados generados se guardan organizados automáticamente en `<output_dir>/<flow|gpt>/<image|video>` (por ejemplo `<output_dir>/flow/image/`, `<output_dir>/flow/video/`, `<output_dir>/gpt/image/`).

---

## 2. Dos Modos de Integración

### 2.1 Capa Compatible con SDK Oficial de OpenAI (`/v1/*`)
Cualquier librería oficial de OpenAI (Python, Node.js, LangChain, n8n OpenAI Node, Cursor) funciona apuntando `base_url` a `http://127.0.0.1:8765/v1` con `Authorization: Bearer <TU_CLAVE_API>`:
- **Catálogo de modelos:** `GET /v1/models` (y `GET /api/models`) lista todos los modelos activos (`flow/nano_banana_2`, `flow/nano_banana_pro`, `flow/nano_banana_2_lite`, `flow/omni_flash_12`, `flow/veo_31_lite`, `flow/veo_31_lite_relaxed`, `openai/gpt-6-luna`, `openai/gpt-6-sol`, `openai/gpt-6-astra`).
- **Imágenes síncronas:** `POST /v1/images/generations` y `POST /v1/images/edits` (JSON o `multipart/form-data`) esperan a que finalice la tarea y responden directamente con `{"created": ..., "data": [{"url": ...} | {"b64_json": ...}]}`.
- **Vídeos OpenAI:** `POST /v1/videos` crea el vídeo y devuelve el objeto `{"id", "object": "video", "status", ...}`; consulta el avance en `GET /v1/videos/{id}`, descarga el MP4 binario en `GET /v1/videos/{id}/content` y detén o elimina la tarea con `DELETE /v1/videos/{id}`.

### 2.2 Flujo Asíncrono Nativo (`/api/*`)
Para colas de producción sin mantener abierta la conexión HTTP:
1. **Enviar tarea (`POST`):** envía el JSON a `/api/image/generate`, `/api/video/generate` o `/api/openai/generate`.
2. **Recibir `task_id` (`202 Accepted`):** el servidor responde inmediatamente con `{"task_id": "...", "status": "pending", "poll_url": "/api/status/..."}`.
3. **Consultar estado (`GET /api/status/{task_id}`):** sondea cada `2–4` segundos mientras `status` sea `"pending"` o `"running"`.
4. **Obtener archivos (`status == "completed"`):**
   - `results`: URLs HTTP directas (`http://127.0.0.1:8765/api/files/<archivo>`) listas para descargar sin cabecera de autenticación.
   - `local_paths`: rutas absolutas guardadas en disco dentro de `<output_dir>/<flow|gpt>/<image|video>`.
   - Si `auto_fix_prompt` reescribió un prompt bloqueado por políticas, la respuesta incluye `original_prompt`, `final_prompt` y `prompt_rewrites` (entero).

---

## 3. Resumen Completo de Endpoints

| Método | Endpoint | Auth | Descripción |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/health` | No | Estado del servidor, tiempo activo y conteo de cola |
| `GET` | `/api/status` | Sí | Resumen general del servidor, tareas, cuentas activas y endpoints |
| `GET` | `/api/models` | Sí | Catálogo unificado de modelos y capacidades (formato OpenAI) |
| `GET` | `/v1/models` | Bearer | Compatible con SDK OpenAI: listar modelos (`GET /v1/models/{id}` para uno) |
| `POST` | `/v1/images/generations` | Bearer | Compatible con SDK OpenAI: generar imagen (`url` o `b64_json`) |
| `POST` | `/v1/images/edits` | Bearer | Compatible con SDK OpenAI: editar imagen con referencias (JSON o `multipart/form-data`) |
| `POST` | `/v1/videos` | Bearer | Compatible con SDK OpenAI: crear tarea de vídeo y devolver objeto `video` |
| `GET` | `/v1/videos` | Bearer | Compatible con SDK OpenAI: listar vídeos recientes |
| `GET` | `/v1/videos/{id}` | Bearer | Compatible con SDK OpenAI: consultar estado y progreso del vídeo |
| `GET` | `/v1/videos/{id}/content` | Bearer | Compatible con SDK OpenAI: descargar el archivo binario MP4 (`video/mp4`) |
| `DELETE` | `/v1/videos/{id}` | Bearer | Compatible con SDK OpenAI: detener si está activo y eliminar vídeo |
| `POST` | `/api/image/generate` | Sí | Generar imagen con **Flow Imagen** (`nano_banana_2`, `nano_banana_pro`, `nano_banana_2_lite`) |
| `POST` | `/api/openai/generate` | Sí | Generar imagen con **ChatGPT Imagen** (`gpt-6-luna`, `gpt-6-sol`, `gpt-6-astra`) |
| `POST` | `/api/video/generate` | Sí | Generar vídeo con **Flow Vídeo** (`omni_flash_12`, `veo_31_lite`, `veo_31_lite_relaxed`, `veo_31_fast`, `veo_31_quality`, `omni_flash`) |
| `GET` | `/api/status/{task_id}` | Sí | Consultar estado (`pending`, `running`, `completed`, `failed`), progreso y resultados |
| `GET` | `/api/result/{task_id}` | Sí | Obtener URLs de descarga y rutas locales de una tarea finalizada |
| `GET` | `/api/files/{filename}` | No | Descargar el archivo generado (PNG / JPG / MP4) |
| `GET` | `/api/tasks` | Sí | Listar las 50 tareas más recientes |
| `GET` | `/api/accounts` | Sí | Consultar cuentas activas, tope (`5` trabajos/cuenta), `running` y `free_slots` (alias: `GET /v1/accounts`) |
| `POST` | `/api/stop` | Sí | Detener todas las tareas activas, o una específica enviando `{"task_id": "..."}` (`499`) |
| `POST` | `/api/stop/{task_id}` | Sí | Cancelar una tarea específica por ID (`499 STOPPED_BY_CLIENT`) |
| `GET` | `/api/characters` | Sí | Listar los personajes de la biblioteca |
| `GET` | `/api/characters/{name}` | Sí | Obtener los datos de un personaje por nombre |
| `GET` | `/api/characters/{name}/image` | Sí | Descargar la imagen de referencia de un personaje |
| `POST` | `/api/characters` | Sí | Crear un personaje en la biblioteca (nombre, imagen, voz predefinida, notas) |
| `PUT` / `PATCH` | `/api/characters/{name}` | Sí | Actualizar un personaje: renombrar (`new_name`), nueva imagen, voz o notas |
| `DELETE` | `/api/characters/{name}` | Sí | Eliminar un personaje y su imagen |
| `POST` | `/api/characters/preupload` | Sí | Pre-subir imágenes de personajes a tus cuentas activas de Flow |
| `POST` | `/api/preupload` | Sí | Pre-subir imágenes de referencia arbitrarias a tus cuentas activas de Flow |
| `GET` | `/api/preupload/{task_id}` | Sí | Consultar el estado y progreso de una tarea de pre-subida |
| `DELETE` | `/api/preupload/{task_id}` | Sí | Cancelar una tarea de pre-subida en curso |

---

## 4. Modelos Disponibles y Reglas de Capacidad

### 4.1 Flow Imagen (`POST /api/image/generate`)
| Valor `model` | Nombre | Relaciones de aspecto (`aspect_ratio`) | Opciones clave |
| :--- | :--- | :--- | :--- |
| `nano_banana_2` | Nano Banana 2.1 (Rápido / Estándar) | `16:9`, `9:16`, `1:1`, `4:3`, `3:4` | Hasta 10 refs, `thinking_level` (`low`/`medium`/`high`) |
| `nano_banana_pro` | Nano Banana Pro (Máxima Calidad) | `16:9`, `9:16`, `1:1`, `4:3`, `3:4` | Hasta 10 refs |
| `nano_banana_2_lite` | Nano Banana 2 Lite (Ultra Rápido) *(alias: `nano_banana_lite`)* | `16:9`, `9:16`, `1:1`, `4:3`, `3:4` | Hasta 10 refs |

### 4.2 ChatGPT Imagen (`POST /api/openai/generate`)
| Valor `model` | Nombre | Relaciones de aspecto (`aspect_ratio`) | Referencias máx. |
| :--- | :--- | :--- | :---: |
| `gpt-6-luna` | GPT-6 Luna | `16:9`, `9:16`, `1:1`, `3:2`, `2:3`, `4:3`, `3:4`, `4:5`, `21:9`, `custom` | Hasta 15 |
| `gpt-6-sol` | GPT-6 Sol (Plus/Pro) | `16:9`, `9:16`, `1:1`, `3:2`, `2:3`, `4:3`, `3:4`, `4:5`, `21:9`, `custom` | Hasta 15 |
| `gpt-6-astra` | GPT-6 Astra (Plus/Pro) | `16:9`, `9:16`, `1:1`, `3:2`, `2:3`, `4:3`, `3:4`, `4:5`, `21:9`, `custom` | Hasta 15 |

### 4.3 Flow Vídeo (`POST /api/video/generate`)
| Valor `model` | Nombre | Relaciones de aspecto | Duración (`video_length`) |
| :--- | :--- | :--- | :--- |
| `omni_flash_12` | Omni Flash 1.2 *(reemplaza a `omni_flash` desde `2026-12-05`)* | `16:9`, `9:16` | `3` a `15` seg (`11–15s` requieren PRO/ULTRA; `start_end_image` <= `10s`) |
| `veo_31_lite` | Veo 3.1 - Lite *(reemplaza a `veo_31_fast` y `veo_31_quality` desde `2026-12-05`)* | `16:9`, `9:16` | `4`, `6`, `8` seg |
| `veo_31_lite_relaxed` | Veo 3.1 - Lower (ULTRA 0 créditos) | `16:9`, `9:16` | `4`, `6`, `8` seg |
| `veo_31_fast` | Veo 3.1 - Fast *(retiro `2026-12-05` -> usar `veo_31_lite`)* | `16:9`, `9:16` | `4`, `6`, `8` seg |
| `veo_31_quality` | Veo 3.1 - Quality *(retiro `2026-12-05` -> usar `veo_31_lite`)* | `16:9`, `9:16` | `4`, `6`, `8` seg |
| `omni_flash` | Omni Flash 1.1 *(retiro `2026-12-05` -> usar `omni_flash_12`)* | `16:9`, `9:16` | `4`, `6`, `8`, `10` seg |

### 4.4 Capacidad, Espera entre Peticiones y Cuotas
- **Tope estricto por cuenta:** máximo **5** trabajos simultáneos por cuenta (`per_account_limit: 5`). Consulta `GET /api/accounts` para ver `free_slots` en vivo por proveedor (`flow_image`, `flow_video`, `openai_image`). Si todas las cuentas están al tope, la tarea espera en cola o devuelve `503 NO_FREE_SLOT`.
- **Espera entre peticiones (`delays`):** configurable desde la interfaz de Webhook para cada plataforma (`flow_image`, `flow_video`, `openai_image`) con los presets `"2-3"` (Inmediatamente), `"5-10"`, `"10-20"`, `"20-30"`, `"30-60"`, `"60-90"` y `"90-120"`.
- **Requisito 4K -> ULTRA:** tanto `upscale: ["4K"]` en Flow Imagen como `resolution: ["4K"]` en Flow Vídeo requieren al menos una cuenta Google **ULTRA** activa (`1080p` y `2K` funcionan en cualquier plan habilitado).
- **Retiro `2026-12-05`:** a partir del `2026-12-05`, `veo_31_fast` y `veo_31_quality` se sustituyen por `veo_31_lite`, y `omni_flash` por `omni_flash_12`.

---

## 5. Esquemas de Solicitud (Payloads JSON)

### 5.1 Imagen con Flow — `POST /api/image/generate`
```json
{
  "prompt": "un retrato cinematográfico en estudio con luz dramática",
  "model": "nano_banana_2",
  "aspect_ratio": "16:9",
  "thinking_level": "high",
  "reference_images": [
    "C:/ruta/local/referencia.png",
    { "data": "data:image/png;base64,iVBORw0KGgo...", "name": "luna" }
  ],
  "upscale": ["2K"],
  "use_characters": true,
  "auto_fix_prompt": true,
  "remove_logo": true
}
```
- **`prompt`** *(string, obligatorio)*: descripción de la imagen. Soporta menciones de personaje de tu biblioteca.
- **`thinking_level`** *(string, opcional)*: `"low"`, `"medium"` o `"high"` (predeterminado `"high"`, solo para `nano_banana_2`).
- **`reference_images`** *(array, opcional)*: hasta 10 imágenes (ruta local absoluta, Data URI Base64 u objeto `{"data" | "path", "name"}`).
- **`upscale`** *(array, opcional)*: `[]` (1K), `["2K"]` o `["4K"]` (`4K` requiere cuenta Google **ULTRA**).
- **`use_characters`** *(boolean, opcional)*: `true` (predeterminado) o `false`.
- **`auto_fix_prompt`** *(boolean, opcional)*: `true` (predeterminado) o `false`. Reescribe automáticamente el prompt si es bloqueado por políticas y reintenta sin fallar la tarea.
- **`remove_logo`** *(boolean, opcional)*: `true` o `false`. Por defecto respeta la preferencia global de marca de agua en la app.

### 5.2 Imagen con ChatGPT — `POST /api/openai/generate`
```json
{
  "prompt": "retrato editorial en una cafetería minimalista al amanecer",
  "model": "gpt-6-luna",
  "aspect_ratio": "landscape_16_9",
  "quality": "high",
  "prompt_mode": "auto",
  "reasoning": "none",
  "web_search": false,
  "reference_images": [
    "C:/ruta/local/referencia.png"
  ],
  "use_characters": true
}
```
- **`model`** *(string, opcional)*: `"gpt-6-luna"` (predeterminado), `"gpt-6-sol"` o `"gpt-6-astra"`.
- **`aspect_ratio`** *(string, opcional)*: `"square"` (`"1:1"`), `"landscape_16_9"` (`"16:9"`), `"portrait_9_16"` (`"9:16"`), `"landscape_3_2"`, `"portrait_2_3"`, `"landscape_4_3"`, `"portrait_3_4"`, `"portrait_4_5"`, `"landscape_21_9"` o `"custom"`.
- **`quality`** *(string, opcional)*: `"high"` (predeterminado), `"medium"` o `"low"`.
- **`prompt_mode`** *(string, opcional)*: `"auto"` (Planner IA) o `"direct"` (sin alterar).
- **`reasoning`** *(string, opcional)*: `"none"`, `"low"`, `"medium"`, `"high"`, `"xhigh"` (`gpt-6-astra` usa mínimo `"low"`).
- **`web_search`** *(boolean, opcional)*: `true` o `false` (solo con `prompt_mode: "auto"`).
- **`reference_images`** *(array, opcional)*: hasta **15** imágenes de referencia.

### 5.3 Vídeo con Flow — `POST /api/video/generate`
```json
{
  "prompt": "cámara en movimiento por una avenida iluminada con neón bajo la lluvia",
  "model": "omni_flash_12",
  "mode": "text_to_video",
  "aspect_ratio": "16:9",
  "resolution": ["720p", "1080p"],
  "video_length": 8,
  "reference_images": [
    { "data": "data:image/png;base64,iVBORw0KGgo...", "name": "luna" }
  ],
  "reference_video": "data:video/mp4;base64,...",
  "start_image": "C:/ruta/inicio.png",
  "end_image": "C:/ruta/fin.png",
  "seed": 12345,
  "voice": "aoede",
  "use_characters": true,
  "auto_fix_prompt": true,
  "remove_logo": true
}
```
- **`mode`** *(string, opcional)*:
  - `"text_to_video"` (0 imágenes de referencia)
  - `"start_image"` (1 imagen de fotograma inicial)
  - `"start_end_image"` (2 imágenes: inicio y fin; en `omni_flash_12` soporta `3` a `10` seg; si pides `11–15s`, usa automáticamente solo inicio)
  - `"components"` (1 a 3 refs en Veo / hasta 7 en Omni Flash; soporta hasta 3 personajes de biblioteca, `voice` y `reference_video`)
- **`reference_video`** *(string | object, opcional)*: exclusivo de `omni_flash_12` / `omni_flash` con `mode: "components"` (máx. `15s` en `omni_flash_12`, `10s` en `omni_flash`; combinable con hasta 5 `reference_images`).
- **`resolution`** *(array, opcional)*: `["720p"]`, `["1080p"]` o `["4K"]` (`4K` requiere **ULTRA**; Omni Flash también acepta `["360p"]` o `["360p", "720p"]`).
- **`video_length`** *(number, opcional — alias: `duration`)*: `3..15` en `omni_flash_12`, `4/6/8` en `veo_31_*`, `4/6/8/10` en `omni_flash`.
- **`start_image` / `end_image`** *(string | object, opcional)*: alternativa explícita a `reference_images` para indicar fotograma inicial y final.
- **`seed`** *(number, opcional)*: semilla numérica para reproducibilidad.
- **`auto_fix_prompt`** / **`remove_logo`** *(boolean, opcional)*: auto-reescritura ante bloqueo por políticas y eliminación automática de marca de agua.

### 5.4 Biblioteca de Personajes — `/api/characters`
```json
{
  "name": "Luna",
  "image": "data:image/png;base64,iVBORw0KGgo...",
  "voice_preset_id": "kore",
  "personality_notes": "valiente, curiosa",
  "new_name": "Selene"
}
```
- Crear: `POST /api/characters` (`201 Created`).
- Actualizar o renombrar: `PUT` / `PATCH /api/characters/{name}`.
- Listar, consultar imagen o eliminar: `GET /api/characters`, `GET /api/characters/{name}`, `GET /api/characters/{name}/image`, `DELETE /api/characters/{name}`.

### 5.5 Pre-subida de Referencias — `/api/characters/preupload` · `/api/preupload`
```json
{
  "names": ["Luna", "Grandpa"],
  "images": [{ "path": "C:/ruta/local/referencia.png" }],
  "providers": ["flow"],
  "raw_network": false
}
```
- Sondear progreso: `GET /api/preupload/{task_id}` (o `GET /api/status/{task_id}`).
- Cancelar pre-subida: `DELETE /api/preupload/{task_id}`.

### 5.6 Capa Compatible con SDK de OpenAI — `/v1/*`
```json
{
  "model": "flow/nano_banana_2",
  "prompt": "un estudio arquitectónico minimalista al atardecer",
  "n": 1,
  "size": "1536x1024",
  "quality": "high",
  "response_format": "url"
}
```
- En `POST /v1/images/edits`, envía `image` (Data URI, ruta local o archivo `multipart/form-data`).
- En `POST /v1/videos`, envía `model`, `prompt`, `seconds` y `size` (`1280x720`, `720x1280`, `1920x1080`, `1080x1920`).

---

## 6. Respuestas y Códigos de Error

### 6.1 Tarea completada (`GET /api/status/{task_id}` -> `200 OK`)
```json
{
  "task_id": "a1b2c3d4",
  "type": "image",
  "status": "completed",
  "prompt": "un retrato cinematográfico en estudio",
  "original_prompt": "un retrato cinematográfico en estudio",
  "final_prompt": "un retrato artístico en estudio con iluminación suave",
  "prompt_rewrites": 1,
  "results": [
    "http://127.0.0.1:8765/api/files/flow/image/wh_img_a1b2c3d4.png"
  ],
  "local_paths": [
    "C:/Users/Usuario/Documents/Hunters Lab/output/webhook/flow/image/wh_img_a1b2c3d4.png"
  ],
  "completed_at": 1761852000.0
}
```

### 6.2 Capacidad en vivo (`GET /api/accounts` o `GET /v1/accounts` -> `200 OK`)
```json
{
  "per_account_limit": 5,
  "threads_per_account": 5,
  "active_accounts": 3,
  "usable_accounts": 3,
  "tasks_running": 1,
  "tasks_pending": 0,
  "free_slots": {
    "flow_image": 10,
    "flow_video": 9,
    "openai_image": 5
  },
  "flow_image": { "provider": "flow", "accounts": 2, "total_accounts": 2, "max_concurrent": 10, "running": 0, "free_slots": 10, "list": [] },
  "flow_video": { "provider": "flow", "accounts": 2, "total_accounts": 2, "max_concurrent": 10, "running": 1, "free_slots": 9, "list": [] },
  "openai_image": { "provider": "openai", "accounts": 1, "total_accounts": 1, "max_concurrent": 5, "running": 0, "free_slots": 5, "list": [] }
}
```

### 6.3 Detener tareas (`POST /api/stop` o `POST /api/stop/{task_id}` -> `200 OK`)
```json
{
  "stopped": ["a1b2c3d4"],
  "skipped": [],
  "count": 1
}
```

### 6.4 Tabla de `error_code` en tareas (`GET /api/status/{task_id}`)
| `error_code` | Significado | Valor típico de `error` | Acción recomendada |
| :---: | :--- | :--- | :--- |
| `429` | Cuota agotada / límite de tasa | `RESOURCE_EXHAUSTED` | Esperar enfriamiento o rotar cuenta |
| `403` | Permiso denegado / verificación | `PERMISSION_DENIED` / `UNUSUAL_ACTIVITY` | Verificar sesión de cuenta en la app |
| `400` | Parámetro inválido o filtro de contenido | `INVALID_ARGUMENT` / `CONTENT_POLICY` | Activar `auto_fix_prompt: true` o ajustar prompt |
| `499` | Cancelada por el cliente | `STOPPED_BY_CLIENT` | No reintentar salvo orden nueva |
| `503` | Sin cupos libres (tope 5 trabajos/cuenta) | `NO_FREE_SLOT` | Consultar `GET /api/accounts` y reintentar |
| `500` | Error temporal del proveedor | `INTERNAL` / `HTTP_500` | Reintentar con backoff exponencial |
| `0` | Error de entorno local o validación | `No active accounts available`, `Timeout` | Revisar cuentas habilitadas en la app |

---

## 7. Ejemplos Rápidos (cURL, Python y Node.js)

### 7.1 cURL
```bash
# Consultar cuentas activas y cupos libres
curl http://127.0.0.1:8765/api/accounts \
  -H "X-API-Key: <TU_CLAVE_API>"

# Generar imagen con Flow Imagen (asíncrono)
curl -X POST http://127.0.0.1:8765/api/image/generate \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <TU_CLAVE_API>" \
  -d '{"prompt": "un retrato editorial con iluminación cálida", "model": "nano_banana_2", "aspect_ratio": "16:9", "upscale": ["2K"], "remove_logo": true}'

# Generar vídeo con Omni Flash 1.2 (12s)
curl -X POST http://127.0.0.1:8765/api/video/generate \
  -H "Content-Type: application/json" \
  -H "X-API-Key: <TU_CLAVE_API>" \
  -d '{"prompt": "olas rompiendo al amanecer en cámara lenta", "model": "omni_flash_12", "mode": "text_to_video", "aspect_ratio": "16:9", "resolution": ["720p", "1080p"], "video_length": 12}'

# Detener una tarea específica o toda la cola
curl -X POST http://127.0.0.1:8765/api/stop/TASK_ID -H "X-API-Key: <TU_CLAVE_API>"
curl -X POST http://127.0.0.1:8765/api/stop -H "X-API-Key: <TU_CLAVE_API>"
```

### 7.2 Python (SDK OpenAI + Cola Asíncrona)
```python
import time
import requests
from openai import OpenAI

BASE_URL = "http://127.0.0.1:8765"
API_KEY = "<TU_CLAVE_API>"

# Opción A: SDK oficial de OpenAI (/v1/*)
client = OpenAI(base_url=f"{BASE_URL}/v1", api_key=API_KEY)
img = client.images.generate(
    model="flow/nano_banana_2",
    prompt="arquitectura minimalista al atardecer, fotografía editorial",
    size="1536x1024",
    response_format="url",
)
print("Imagen lista:", img.data[0].url)

# Opción B: Cola asíncrona nativa (/api/*)
HEADERS = {"Content-Type": "application/json", "X-API-Key": API_KEY}
resp = requests.post(
    f"{BASE_URL}/api/video/generate",
    headers=HEADERS,
    json={
        "prompt": "ciudad futurista bajo lluvia nocturna, 35mm",
        "model": "omni_flash_12",
        "mode": "text_to_video",
        "aspect_ratio": "16:9",
        "resolution": ["720p", "1080p"],
        "video_length": 8,
        "auto_fix_prompt": True,
        "remove_logo": True,
    },
).json()

task_id = resp["task_id"]
while True:
    st = requests.get(f"{BASE_URL}/api/status/{task_id}", headers=HEADERS).json()
    if st["status"] == "completed":
        print("URLs:", st["results"], "Rutas:", st.get("local_paths", []))
        break
    if st["status"] == "failed":
        raise RuntimeError(f"[{st.get('error_code')}] {st.get('error_detail')}")
    time.sleep(3)
```

### 7.3 Node.js (`fetch`)
```js
const BASE = "http://127.0.0.1:8765";
const HEADERS = { "X-API-Key": "<TU_CLAVE_API>", "Content-Type": "application/json" };

async function generate(endpoint, body, { poll = 3000, timeout = 900000 } = {}) {
  const r = await fetch(`${BASE}/api/${endpoint}/generate`, {
    method: "POST",
    headers: HEADERS,
    body: JSON.stringify(body),
  });
  if (!r.ok) throw new Error(`HTTP ${r.status}`);
  const { task_id } = await r.json();

  const end = Date.now() + timeout;
  while (Date.now() < end) {
    const st = await (await fetch(`${BASE}/api/status/${task_id}`, { headers: HEADERS })).json();
    if (st.status === "completed") return st.results;
    if (st.status === "failed") throw new Error(`[${st.error_code}] ${st.error_detail || st.error}`);
    await new Promise((res) => setTimeout(res, poll));
  }
  throw new Error(`Timeout en tarea ${task_id}`);
}
```
