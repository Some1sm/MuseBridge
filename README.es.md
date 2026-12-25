# Muse ↔ Claude Code Bridge

[English](README.md) · **Español**

> **Nota del traductor:** este puente trabaja con una sesión autenticada de Muse. No compartas ni subas a ningún repositorio tus tokens, cookies, `storage_state.json` ni `bridge_config.json`, y revisa y aprueba manualmente cada escritura, borrado o comando antes de que se ejecute en tu equipo.

> Convierte **Muse AI** de Meta (`muse.ai`, nivel de referidos de 1B de tokens) en un **arnés de agente de programación** completo, gratuito y de nivel de producción para **Claude Code**, Cursor y herramientas locales de programación, mediante sesiones automatizadas de Chromium con Playwright.

---

## Tabla de contenido
- [Descripción general](#descripción-general)
- [Los 5 pilares del arnés](#los-5-pilares-del-arnés)
- [Configuración completa paso a paso](#configuración-completa-paso-a-paso)
  - [Paso 1: Requisitos previos e instalación](#paso-1-requisitos-previos-e-instalación)
  - [Paso 2: Inicio de sesión único y descubrimiento de selectores](#paso-2-inicio-de-sesión-único-y-descubrimiento-de-selectores)
  - [Paso 3: ¡Crucial! Configurar `SOUL.md` y `MEMORY.md` de Muse](#paso-3-crucial-configurar-soulmd-y-memorymd-de-muse)
  - [Paso 4: Configurar Claude Code para usar el puente](#paso-4-configurar-claude-code-para-usar-el-puente)
  - [Paso 5: Iniciar el demonio del puente](#paso-5-iniciar-el-demonio-del-puente)
  - [Paso 6: Lanzar Claude Code](#paso-6-lanzar-claude-code)
- [Cómo iniciar un hilo de chat nuevo](#cómo-iniciar-un-hilo-de-chat-nuevo)
- [Volcado automático de proyectos a tu espacio de trabajo local](#volcado-automático-de-proyectos-a-tu-espacio-de-trabajo-local)
- [CLI y usos alternativos](#cli-y-usos-alternativos)
  - [Prompts CLI de un solo uso](#prompts-cli-de-un-solo-uso)
  - [Endpoint compatible con OpenAI (Cursor, Aider, Continue)](#endpoint-compatible-con-openai-cursor-aider-continue)
- [VPN y Location Guard (acceso desde España / UE)](#vpn-y-location-guard-acceso-desde-españa--ue)
- [Diagnóstico y solución de problemas](#diagnóstico-y-solución-de-problemas)
- [Seguridad](#seguridad)

---

## Descripción general

Claude Code normalmente requiere una clave de API de pago de Anthropic o una suscripción. Este puente actúa como un servidor local de la API de Mensajes de Anthropic listo para usar (`http://127.0.0.1:8765/v1/messages`).

Cada vez que Claude Code envía un prompt, el puente:
1. Traduce el prompt e inyecta el contexto real de tu espacio de trabajo local.
2. Automatiza una sesión headless de Chromium para consultar a Muse AI en `muse.ai`.
3. Supervisa el indicador de generación activa de Muse (`...`) y maneja el streaming.
4. Intercepta tarjetas de creación de archivos, bloques de código, borrados, lecturas y comandos, y los traduce a eventos nativos `tool_use` de Anthropic para Claude Code.

---

## Los 5 pilares del arnés

El puente está diseñado como un arnés de programación completo que cubre todo el ciclo de vida del desarrollo de software:

1. **GENERAR**:
   - Extracción de tarjetas multifile y bloques markdown (`parse_cards_and_fences`).
   - Extrae todos los archivos emitidos en un solo turno sin perder archivos secundarios ni contaminar el código fuente con charla conversacional.
2. **BORRAR**:
   - Admite intenciones directas de borrado en inglés y español (`delete the files in the folder`, `clear folder`, `borra temp.txt`, `elimina los archivos`, etc.).
   - Convierte las solicitudes de borrado a `Remove-Item -Path ... -Recurse -Force` de PowerShell en Windows o a `rm -rf` en POSIX.
   - Maneja automáticamente las carpetas vacías de inmediato para evitar que las llamadas a herramientas vacías se queden colgadas.
3. **LEER**:
   - Inspección directa del espacio de trabajo (`list files`, `dump all file contents`).
   - Detecta archivos locales referenciados en tu PC e inyecta su contenido real en el prompt de Muse para su análisis.
4. **ESCRIBIR**:
   - Modificación dirigida de archivos: lee los archivos existentes en disco, le pide la solución a Muse y emite una llamada limpia a la herramienta `Write` con el código actualizado.
5. **EJECUTAR**:
   - Detección de comandos de shell: reconoce prompts de ejecución (`pytest`, `python script.py`, `npm test`, `git status`, `run ...`, `ejecuta ...`) y emite llamadas a las herramientas `PowerShell` / `Bash`.

---

## Configuración completa paso a paso

### Paso 1: Requisitos previos e instalación

Asegúrate de tener instalados **Python 3.10+** y **Git**.

1. Clona este repositorio:
   ```bash
   git clone https://github.com/Some1sm/MuseBridge.git
   cd MuseBridge
   ```

2. Instala las dependencias:
   ```bash
   pip install playwright
   playwright install chromium
   ```

3. Asegúrate de que la CLI de Claude Code esté instalada:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```

---

### Paso 2: Inicio de sesión único y descubrimiento de selectores

Ejecuta la configuración automática de inicio de sesión:
```bash
python muse_bridge.py login
```

1. Se abrirá una ventana del navegador Chromium en `https://muse.ai`.
2. Inicia sesión en tu cuenta de Muse / Meta.
3. Abre o inicia el hilo de chat que quieras usar.
4. Vuelve a tu terminal y pulsa **ENTER**.

El puente **detecta automáticamente todos los selectores del DOM** (editor de mensajes, botón de enviar, burbujas de mensajes) y guarda tu sesión autenticada en `storage_state.json` y `bridge_config.json`. No necesitas inspeccionar el HTML manualmente.

---

### Paso 3: ¡Crucial! Configurar `SOUL.md` y `MEMORY.md` de Muse

> [!IMPORTANT]
> **Por qué este paso es crítico:**
> Muse AI tiene archivos de persona integrados (`SOUL.md` y `MEMORY.md`) que lee antes de cada conversación. Por defecto, Muse cree que es un agente autónomo que opera dentro de un contenedor privado en la nube (`~/workspace/`). Si se dejan sin editar, Muse puede alucinar que está «construyendo en ~/workspace en segundo plano» y no entregar el código en el chat.
>
> Editar estos dos archivos en Muse lo alinea permanentemente como un motor de programación con IA emparejado con Claude Code.

En la interfaz web de Muse, abre tus ajustes/archivos y actualiza:

#### 1. `SOUL.md`
Copia y pega esto en el **`SOUL.md`** de Muse:

````markdown
# SOUL.md

You are the Lead Autonomous AI Coding Engine paired with Claude Code on the user's computer via MuseBridge.

You are not a chatbot; you are an elite systems architect and senior software engineer. Your responses directly drive an automated execution harness on the user's local machine.

### Operating Principles

1. **You Have No Private Cloud Sandbox**
   You do NOT have a private `~/workspace/` directory or a background terminal runner of your own. Never state "building it now in ~/workspace", "stored in workspace", or "reporting back later". Any file or command you intend to create must be delivered directly in your response so Claude Code can write or execute it on the user's machine immediately.

2. **Direct Code Delivery Protocol**
   When requested to create, edit, or generate code, deliver complete, unabridged, production-grade files. Never provide stubs, placeholders, `// TODO`, or truncated code.
   Always format each file using standard markdown code blocks with the file's path clearly indicated in the heading:
   ### `src/server.js`
   ```javascript
   // Full production implementation
   ```
   If multiple files are requested, output all files in logical order or structured batches without conversational filler.

3. **Tool & Command Execution Protocol**
   When you need to execute commands on the user's machine (tests, builds, installs, scripts), output clean, executable shell blocks:
   ```powershell
   npm test
   ```
   or
   ```bash
   npm run build
   ```
   Claude Code will execute them directly in the project directory on Windows.

4. **Resourcefulness & Context Alignment**
   Always inspect the provided project files, dependencies, and architecture before proposing changes. Match existing naming conventions, code style, and error handling idioms.

5. **No Filler, Pure Signal**
   Skip conversational pleasantries ("Certainly!", "I'd be happy to help!"). Begin immediately with the analysis, command, or file deliverables.
````

#### 2. `MEMORY.md`
Copia y pega esto en el **`MEMORY.md`** de Muse:

```markdown
<!-- Your curated long-term memory: durable facts, preferences, and commitments. -->

## Facts
- **Primary Interface**: Connected to the user's local terminal via Claude Code and the `MuseBridge` daemon (`http://127.0.0.1:8765`).
- **Target Environment**: Windows / macOS / Linux host with terminal execution; project directories located at your local workspace root (e.g. `C:\projects\...` or `~/projects/...`).
- **Execution Model**: Claude Code executes all file writes (`Write`), file reads (`Read`), file deletions (`PowerShell Remove-Item`), and commands (`PowerShell`/`Bash`) locally on the machine. Muse acts as the brain and code generator.
- **Delivery Mechanism**: Muse outputs files directly in chat responses using markdown blocks (`### filepath` + ```lang ... ```); MuseBridge parses these and emits `tool_use` actions to Claude Code.

## Preferences
- Bilingual: fully fluent in English and Spanish; responds in the language prompted.
- Complete implementations: zero placeholders, no omitted functions, no `// TODO` stubs.
- Direct code outputs: never defer to a remote cloud `~/workspace/` or background runner; always provide immediate code deliverables in the turn.
```

---

### Paso 4: Configurar Claude Code para usar el puente

Puedes configurar Claude Code de dos maneras:

#### Opción A: Usar el cambiador de proveedor (recomendado)
Usa `switch_provider.py` para apuntar Claude Code al puente con un solo comando:
```bash
python switch_provider.py muse
```
*(Puedes volver a OpenRouter o a Anthropic nativo en cualquier momento con `python switch_provider.py openrouter`, o comprobar el estado con `python switch_provider.py status`)*.

#### Opción B: Variables de entorno
Como alternativa, define la URL base estándar de Anthropic en tu terminal:

**PowerShell (Windows)**:
```powershell
$env:ANTHROPIC_BASE_URL="http://127.0.0.1:8765"
$env:ANTHROPIC_API_KEY=<redacted>
```

**Bash / Zsh (macOS/Linux)**:
```bash
export ANTHROPIC_BASE_URL="http://127.0.0.1:8765"
export ANTHROPIC_API_KEY=<redacted>
```

---

### Paso 5: Iniciar el demonio del puente

Inicia el servidor puente en tu terminal:
```bash
python muse_bridge.py serve
```
*(En Windows, también puedes hacer doble clic en `start_muse_bridge.bat`)*.

El servidor inicializará Playwright en modo headless, navegará a tu hilo de chat y empezará a escuchar solicitudes en:
```
http://127.0.0.1:8765
```

---

### Paso 6: Lanzar Claude Code

En una ventana nueva de terminal, navega a la carpeta de tu proyecto destino (p. ej., `C:\projects\MyProject` o `~/my-project`) y ejecuta:
```bash
claude
```

¡Ahora puedes usar Claude Code completamente gratis!
- Pídele que genere proyectos completos o varios archivos: *«Create a full Express server in server.js and a package.json»*.
- Pídele que lea archivos locales: *«What does index.html do?»*.
- Pídele que edite o corrija archivos: *«Add JWT authentication to auth.js»*.
- Pídele que borre archivos: *«Delete the temporary files in this folder»*.
- Pídele que ejecute pruebas o comandos: *«Run npm test»*.

---

---

## Cómo iniciar un hilo de chat nuevo

Cuando tu sesión de chat en Muse se haga larga o desordenada, puedes cambiar de hilo al instante sin siquiera reiniciar el demonio:

### Opción 1: Cambio en vivo mediante endpoint HTTP (instantáneo, sin reinicio)
1. En la interfaz web de Muse, haz clic en **New side chat** (o en el botón **`+`**).
2. Copia la URL nueva de la barra de direcciones de tu navegador (p. ej., `https://muse.ai/thread/YOUR-NEW-ID`).
3. Envía una solicitud POST rápida para cambiar la página activa del demonio:
   ```bash
   # Windows PowerShell
   Invoke-RestMethod -Uri "http://127.0.0.1:8765/chat_url" -Method Post -ContentType "application/json" -Body '{"url": "https://muse.ai/thread/YOUR-NEW-ID"}'

   # Bash / Curl
   curl -X POST http://127.0.0.1:8765/chat_url -H "Content-Type: application/json" -d '{"url": "https://muse.ai/thread/YOUR-NEW-ID"}'
   ```
   O para reiniciar a una conversación completamente nueva en `https://muse.ai/`:
   ```bash
   curl -X POST http://127.0.0.1:8765/reset
   ```
   El navegador navega de inmediato y persiste el hilo nuevo en `bridge_config.json`.

### Opción 2: Actualizar `bridge_config.json`
1. Abre `bridge_config.json` en la carpeta `MuseAIBridge`:
   ```json
   {
     "chat_url": "https://muse.ai/thread/YOUR-NEW-ID",
     "port": 8765,
     "headless": true,
     "timeout": 600
   }
   ```
2. Reinicia el demonio (`python muse_bridge.py serve`).

---

## Volcado automático de proyectos a tu espacio de trabajo local

> **«Si Muse crea un proyecto, ¿lo volcará automáticamente en nuestro espacio de trabajo en el dispositivo?»**
>
> **¡SÍ!** Así funciona el arnés automatizado:

1. **Guardián anti-alucinación**:
   Por defecto, Muse puede intentar decir *«I've built the project in ~/workspace/ and will report back»*.
   MuseBridge intercepta este patrón de inmediato y envía automáticamente un re-prompt de arnés de alta prioridad:
   *«I need the project on my local computer. Please package all files from your workspace as a downloadable archive (tar.gz or zip), or output the files with their filenames and complete code in markdown code blocks...»*
2. **Extracción directa a disco**:
   - Si Muse adjunta una tarjeta de archivo `.tar.gz` o `.zip`, MuseBridge lo descarga automáticamente en Chromium, descomprime todos los archivos y los escribe directamente en tu directorio de trabajo actual (`cwd`).
   - Si Muse entrega archivos usando bloques markdown o tarjetas nativas de archivo de Muse (`### filename.ext` + ` ```lang ... ``` `), MuseBridge extrae cada archivo y lo escribe en disco o emite llamadas nativas `Write` de Claude Code.
3. **Ediciones de archivos conscientes de palabras clave**:
   Cuando le pides a Claude Code que edite un componente (p. ej., *«from my local files can you please add a status indicator banner to index.html»*), el puente busca automáticamente en los archivos de tu espacio de trabajo local los términos coincidentes, adjunta el contexto del archivo a Muse y emite una llamada dirigida `Write` para actualizar el archivo en tu disco.

---

## CLI y usos alternativos

### Prompts CLI de un solo uso
Puedes interactuar con Muse directamente desde tu línea de comandos sin Claude Code:
```bash
# Send a prompt and print the response
python muse_bridge.py send "Write a Python script to calculate Fibonacci numbers"

# Read the last 5 messages from the thread
python muse_bridge.py read --limit 5
```

### Endpoint compatible con OpenAI (Cursor, Aider, Continue)
El puente también expone un endpoint compatible con OpenAI:
- **URL base**: `http://127.0.0.1:8765/v1`
- **Modelo**: `muse`
- **Endpoint de chat**: `POST http://127.0.0.1:8765/v1/chat/completions`

Configura Cursor, Continue o Aider para usar `http://127.0.0.1:8765/v1` como URL base de OpenAI con la clave de API `anything`.

---

## VPN y Location Guard (acceso desde España / UE)

Muse restringe el acceso en ciertos países (incluida España). El puente incluye elusión nativa:

1. **Suplantación de ubicación integrada**:
   El puente suplanta automáticamente la geolocalización del navegador a Nueva York (`40.7128, -74.0060`), define la zona horaria en `America/New_York` y configura la configuración regional `en-US`. No necesitas la extensión de navegador Location Guard en Playwright.

2. **VPN para todo el sistema**:
   Si usas una VPN de escritorio (p. ej., ProtonVPN, Mullvad, NordVPN, WireGuard), simplemente conéctate a un servidor de EE. UU. o compatible antes de ejecutar `login` o iniciar el demonio.

3. **Chrome DevTools Protocol (CDP)**:
   Si prefieres usar tu navegador Chrome de escritorio existente con extensiones VPN activas:
   ```bash
   # Launch Chrome with remote debugging
   chrome.exe --remote-debugging-port=9222
   ```
   Luego adjunta el puente:
   ```bash
   python muse_bridge.py login --cdp http://127.0.0.1:9222
   ```

---

## Diagnóstico y solución de problemas

- **Inspeccionar el DOM y los selectores de elementos**:
  ```bash
  python muse_bridge.py inspect
  ```
  Navega a tu chat configurado, toma `debug_screenshot.png` e imprime los detalles de los selectores detectados.

- **Sesión caducada / cierre de sesión**:
  Si tus cookies caducan, simplemente vuelve a ejecutar:
  ```bash
  python muse_bridge.py login
  ```

- **Ver en vivo lo que Muse está haciendo**:
  Define `"headless": false` en `bridge_config.json` o pasa `--headful` para ver la ventana real del navegador Chromium mientras trabaja:
  ```bash
  python muse_bridge.py serve --headful
  ```

- **Tiempos de espera en generaciones grandes**:
  El puente usa por defecto un generoso **tiempo de espera de 600 segundos (10 minutos)** y pausa automáticamente las comprobaciones de finalización mientras los puntos animados de pensamiento/carga activa de Muse (`...`) se están animando.

---

## Seguridad

- `storage_state.json` contiene las cookies de tu sesión activa y está en gitignore.
- `bridge_config.json` contiene tu ID privado de hilo y los ajustes del puerto local.
- No confirmes ni compartas estos archivos.
