<p align="center">
  <img src="assets/logo.jpg" width="160" alt="Hunters Lab — Digital Hunters">
</p>

<h1 align="center">Hunters Lab</h1>

<p align="center"><b>Automatización de la generación de imágenes, videos y voz mediante IA para creadores.</b></p>
<p align="center">Producción y escalado masivo por lotes con <b>Pool Hunters</b>, <b>Hunters Audio (100,000 créditos mensuales incluidos en Plan PRIME)</b>, <b>Google Flow (Veo 3.1, Omni Flash 1.2, Nano Banana 3, Nano Banana 2 y Nano Banana 2 Lite)</b>, <b>Google Vids</b>, <b>ChatGPT Imagen (GPT-6 Luna, Sol y Astra)</b> y <b>API + Servidor MCP para Agentes IA</b> desde una única aplicación de escritorio para <b>Windows</b> y <b>macOS</b>.</p>

<p align="center">
  <a href="https://github.com/stev12O/Hunters-Lab/releases/latest/download/HuntersLab_Setup_v1.5.0.exe"><img alt="Descargar para Windows" src="https://img.shields.io/badge/DESCARGAR%20WINDOWS-0078D6?style=for-the-badge&logo=windows&logoColor=white"></a>&nbsp;
  <a href="https://github.com/stev12O/Hunters-Lab/releases/latest/download/HuntersLab-mac-arm64.dmg"><img alt="Descargar para macOS Apple Silicon" src="https://img.shields.io/badge/DESCARGAR%20MACOS-APPLE%20SILICON-000000?style=for-the-badge&logo=apple&logoColor=white"></a>&nbsp;
  <a href="https://github.com/stev12O/Hunters-Lab/releases/latest/download/HuntersLab-mac-intel.dmg"><img alt="Descargar para macOS Intel" src="https://img.shields.io/badge/DESCARGAR%20MACOS-INTEL-555555?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://digitalhunterflow.online"><img alt="Sitio Web Oficial" src="https://img.shields.io/badge/Sitio%20Web-Visitar-2563EB?style=flat-square&logo=googlechrome&logoColor=white"></a>&nbsp;
  <a href="https://chat.whatsapp.com/D43zvYG30gj3YhH0WWkD38"><img alt="Comunidad de WhatsApp" src="https://img.shields.io/badge/WhatsApp-Unirse%20a%20la%20Comunidad-25D366?style=flat-square&logo=whatsapp&logoColor=white"></a>&nbsp;
  <a href="WEBHOOK_INTEGRATION.md"><img alt="Documentación API Webhook" src="https://img.shields.io/badge/API%20%26%20MCP-Documentaci%C3%B3n-111111?style=flat-square&logo=fastapi&logoColor=CCFF00"></a>&nbsp;
  <a href="https://github.com/stev12O/Hunters-Lab/releases/latest"><img alt="Última Versión" src="https://img.shields.io/github/v/release/stev12O/Hunters-Lab?style=flat-square&label=Versi%C3%B3n&color=CCFF00"></a>
</p>

---

## ¿Qué es Hunters Lab?

**Hunters Lab** es una aplicación de escritorio para **Windows** y **macOS** que convierte la producción de imágenes, videos y locuciones con IA en un flujo por lotes repetible y automatizado. Empieza a crear al instante con **Pool Hunters** y **Hunters Audio**, o conecta tus propias cuentas ilimitadas: pega tu lista de indicaciones (o importa archivos `.txt`, `.xlsx` o `.json`), elige un modelo y pulsa **Generar**. La aplicación coordina las solicitudes en paralelo, renueva sesiones automáticamente, elimina marcas de agua cuando lo prefieres, genera subtítulos `.SRT` sincronizados, reintenta tareas ante fallos temporales y entrega todos tus archivos ordenados en tu equipo, con interfaz adaptable en **modo oscuro y modo claro**.

Diseñado para quienes producen contenido a gran escala: creadores digitales, operadores de canales automatizados, estudios creativos de publicidad y agencias multimedia.

---

## Características

| Espacio de trabajo | Lo que hace |
| :--- | :--- |
| **Hunters Audio (con 100,000 créditos mensuales en Plan PRIME)** | Estudio integrado de voz y narración profesional con **100,000 créditos mensuales incluidos en el Plan PRIME**. Reúne voces de **ElevenLabs**, **MiniMax**, **Fish Audio** y **Microsoft Edge**, **clonación de voz propia** y generación automática de subtítulos **`.SRT` sincronizados** listos para tus editores de vídeo. |
| **Pool Hunters** | Capacidad integrada lista para usar desde el primer instante para generar vídeos en **Veo 3.1 Low Priority (1080p)** e imágenes de hasta **8K** sin configuración previa, combinable libremente con tus propias cuentas ilimitadas de Google y ChatGPT. |
| **Flow Imagen** | Conversión masiva por lotes de texto a imagen e imagen a imagen en Google Flow: **Nano Banana 3** (escalado hasta **8K**), **Nano Banana 2.1** (con control de razonamiento `low`/`medium`/`high`) y **Nano Banana 2 Lite**. Soporta de 1 a 4 salidas por prompt, 5 relaciones de aspecto (`16:9`, `9:16`, `4:3`, `3:4`, `1:1`), hasta 10 imágenes de referencia y escalado nativo a **1K, 2K, 4K y 8K**. |
| **Flow Vídeo — Texto / Fotograma a Vídeo** | Generación de video por lotes con **Omni Flash 1.2** (`3s` a `15s`), **Veo 3.1 Lite**, **Veo 3.1 Lower** y familias Veo. Soporta Texto a Vídeo (T2V), Imagen inicial (I2V), Interpolación Inicial + Final (con emparejamiento automático *Solo imagen inicial*, *1 Inicio - N Fin*, *N Inicio - 1 Fin*, *Cadena* y *Pares*) y escalado nativo a **720p, 1080p y 4K**. |
| **Flow Vídeo — Ingredientes y Cadena de Escenas** | Coherencia de personajes, objetos y voces mediante ingredientes combinados (incluyendo vídeo de referencia en Omni Flash 1.2), más **Cadena de Escenas** que enlaza automáticamente el último fotograma renderizado de cada clip con el siguiente. |
| **Google Vids** | Generación masiva de clips por lotes en Google Vids con emparejamiento flexible de fotogramas, duración variable y escalado automático a **1080p** con limpieza integrada de marca de agua. |
| **ChatGPT Imagen** | Generación de imágenes por lotes con **GPT-6 Luna**, **GPT-6 Sol** y **GPT-6 Astra**, soporte de hasta 15 referencias, 10 relaciones de aspecto, niveles de calidad, modo directo o refinado IA y búsqueda web opcional. |
| **API y Servidor MCP para Agentes IA** | API REST local compatible con el estándar de OpenAI (`/v1/*`), cola asíncrona (`/api/*`) y **Servidor MCP integrado para Agentes IA** listos para automatizar imagen, vídeo y voz desde **n8n**, **Make**, **Zapier**, **Cursor**, **Claude Desktop** o tus propios asistentes inteligentes. Ver **[Guía completa de integración Webhook](WEBHOOK_INTEGRATION.md)**. |
| **Limpieza Automática de Marca de Agua y Auto-Fix IA** | Eliminación opcional de marca de agua en imágenes y vídeos (`720p`/`1080p`) y reescritura automática inteligente de prompts rechazados por políticas de contenido preservando tus etiquetas de personaje. |
| **Biblioteca de Personajes** | Conecta tu carpeta de imágenes de referencia y llama a cualquier personaje directamente en tus prompts con etiquetas de personaje, resaltado en vivo, 30 voces predefinidas y caché inteligente en 2 niveles. |
| **Multi-Cuenta, 2FA, Proxys y Respaldo ZIP** | Combina **Pool Hunters** con múltiples cuentas propias ilimitadas (Free, Pro, Ultra y ChatGPT) con rotación inteligente, enfriamiento exponencial anti-saturación, inicio de sesión en lote con 2FA, biblioteca de proxys HTTP/SOCKS5 con coherencia geográfica y respaldo/restauración completa en ZIP. |

---

## Instalación

### Paso 1 — Elige la versión correcta para tu equipo

Descarga la última versión desde **[Releases](https://github.com/stev12O/Hunters-Lab/releases/latest)** o directamente desde la siguiente tabla según tu sistema operativo:

| Tu equipo | Descarga Directa | Notas |
| :--- | :--- | :--- |
| **Windows 10 / 11 (64-bit)** | [**Descargar Windows (.exe)**](https://github.com/stev12O/Hunters-Lab/releases/latest/download/HuntersLab_Setup_v1.5.0.exe) | Para cualquier PC con Windows 10 u 11 |
| **Mac con chip Apple (M1 / M2 / M3 / M4)** | [**Descargar macOS ARM (.dmg)**](https://github.com/stev12O/Hunters-Lab/releases/latest/download/HuntersLab-mac-arm64.dmg) | Macs con chip Apple Silicon (finales de 2020 en adelante) |
| **Mac con chip Intel** | [**Descargar macOS Intel (.dmg)**](https://github.com/stev12O/Hunters-Lab/releases/latest/download/HuntersLab-mac-intel.dmg) | Macs con procesador Intel (anteriores a 2020) |

**¿No sabes qué chip tiene tu Mac?** Haz clic en el menú de Apple (arriba a la izquierda) → **Acerca de este Mac (About This Mac)**:
- Si aparece **Chip: Apple M1 / M2 / M3 / M4** → descarga la versión **macOS ARM (`arm64`)**.
- Si aparece **Procesador: Intel** → descarga la versión **macOS Intel (`intel`)**.

---

### Paso 2 — Instalar

<details open>
<summary><b>En Windows</b></summary>

1. Abre el instalador descargado **`HuntersLab_Setup_v1.5.0.exe`**.
2. Si aparece la ventana de Windows SmartScreen (*"Windows protegió su PC"*): haz clic en **Más información** → **Ejecutar de todas formas**. *(La aplicación aún no cuenta con firma comercial de Microsoft, por lo que Windows muestra este aviso preventivo).*
3. Acepta los permisos de administrador y sigue el asistente de instalación hasta finalizar.
4. Abre **Hunters Lab** desde el **Menú Inicio** o el acceso directo en tu **Escritorio**.

</details>

<details open>
<summary><b>En macOS</b></summary>

1. Abre el archivo **`.dmg`** descargado y **arrastra el icono de Hunters Lab a la carpeta Applications**.
2. Ve a la carpeta **Applications**, haz **clic derecho** (o mantén presionado `Control` + clic) sobre **Hunters Lab** → selecciona **Abrir (Open)** → confirma **Abrir**.
3. Si macOS muestra un aviso indicando que la aplicación no se puede abrir o está dañada, abre la aplicación **Terminal**, pega el siguiente comando y presiona `Enter`:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/Hunters Lab.app"
   ```
   Después de ejecutarlo la primera vez, **Hunters Lab** abrirá normalmente como cualquier otra aplicación.

</details>

---

### Paso 3 — Inicia sesión y elige un plan

1. **Inicio de sesión con Google o con tu cuenta de Digital Hunters**: accede con un clic mediante Google o ingresa directamente con el correo y contraseña de tu cuenta de Digital Hunters.
2. En la barra superior verás la insignia de tu plan activo (**BASIC / PRIME / ELITE**), junto al selector de **modo oscuro o claro**. Puedes gestionar o mejorar tu suscripción directamente desde la aplicación (**PayPal / Tarjeta, Binance Pay o WhatsApp**) o desde nuestro sitio oficial **[digitalhunterflow.online](https://digitalhunterflow.online)**.
3. **Actualización automática integrada**: Cada vez que se publica una nueva versión en GitHub Releases, la aplicación te avisa en la esquina superior derecha para descargarla e instalarla con un solo clic.

---

## Primer uso

1. **Abre Hunters Lab e inicia sesión con Google o con tu cuenta de Digital Hunters.**
2. **Usa Pool Hunters al instante o conecta tus cuentas propias**:
   - Empieza de inmediato con **Pool Hunters** y **Hunters Audio**, o haz clic en **Cuentas** (en la barra superior) para sumar tus propias cuentas ilimitadas de Google y ChatGPT.
   - Pulsa **Agregar cuenta** para iniciar sesión en el navegador, usa **Agregar en lote (2FA)** o restaura un respaldo ZIP.
   - El encabezado te mostrará en vivo tus canales activos y créditos disponibles.
3. **Elige tu espacio de trabajo (`Flow Imagen`, `Flow Vídeo`, `Hunters Audio`, `ChatGPT Imagen` o `API / MCP`)**:
   - Escribe o pega tus guiones y prompts (o impórtalos desde `.txt`, `.xlsx` o `.json`), selecciona el modelo, voz o resolución, y pulsa **Generar** o **Añadir a la cola**.
   - Si deseas automatizar imagen, vídeo y voz desde herramientas externas (n8n, Make, Zapier o agentes de IA con MCP), consulta la **[Documentación de Integración Webhook API](WEBHOOK_INTEGRATION.md)**.

---

## Dónde se guardan tus archivos

| Contenido | Windows | macOS |
| :--- | :--- | :--- |
| **Resultados (imágenes, videos y audios)** | `%USERPROFILE%\Documents\Hunters Lab\output` | `~/Documents/Hunters Lab/output` |
| **Referencias / Biblioteca de personajes** | `%USERPROFILE%\Documents\Hunters Lab\reference_image` | `~/Documents/Hunters Lab/reference_image` |
| **Configuración, sesiones y cuentas** | `%APPDATA%\Hunters Lab` | `~/Library/Application Support/Hunters Lab` |

Cada lote o tarea en cola crea su propia subcarpeta ordenada dentro de `output` (puedes cambiar la carpeta de salida en cualquier momento desde Configuración). Tus ajustes, listas de prompts, sesiones y cuentas se guardan automáticamente y se restauran la próxima vez que abras la aplicación.

---

## Solución de problemas

- **Aparece `"0 cuentas activas"` al intentar generar con cuentas propias**: Activa **Pool Hunters** para generar al instante o entra a **Configuración → Gestor de Cuentas**, verifica que al menos una cuenta tenga activada la casilla de **Imagen** o **Vídeo**, o pulsa **Actualizar todo** para renovar las sesiones expiradas.
- **Windows bloquea el instalador con *"Windows protegió su PC"***: Haz clic en **Más información → Ejecutar de todas formas**.
- **macOS indica que la aplicación *"no se puede abrir"* o *"está dañada"***: Abre la **Terminal** y ejecuta `xattr -dr com.apple.quarantine "/Applications/Hunters Lab.app"`.
- **¿Necesitas ayuda o soporte directo?**: Únete a nuestra **[Comunidad Oficial de WhatsApp](https://chat.whatsapp.com/D43zvYG30gj3YhH0WWkD38)** o visita **[digitalhunterflow.online](https://digitalhunterflow.online)**.
