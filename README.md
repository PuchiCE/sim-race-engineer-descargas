### https://simraceengineer.com/

```markdown
# Sim Race Engineer Local

Aplicación **local-first**, modular y multi-simulador de **ingeniero de carrera, coach por curva, overlays en vivo, radio por voz con IA, bitácora de setups y modo equipo** para sim-racing en Windows 11.

Diseñada bajo un principio clave: **determinismo numérico primero (Python + NumPy)** y **LLM opcional solo para redacción/interacción por radio acotada al JSON real**.

## Estado de simuladores

| Simulador | Estado | Notas |
| --- | --- | --- |
| **Automobilista 2 (AMS2)** | Activo | Lectura en vivo por memoria compartida (`$pcars2$`). En el juego: *Opciones → Sistema → Memoria compartida: Project CARS 2*. |
| **Mock Replay** | Incluido | Generador sintético a 60 Hz (y replay `.json`/`.csv`) para probar toda la app sin abrir ningún juego. |
| **Le Mans Ultimate (LMU)** | En desarrollo | Esqueleto inicial (`rF2 SMMP` + Virtual Energy), sin probar y fuera de la app instalada. |

## Características principales

### Motor de análisis y setup
- **Segmentación y deltas en tiempo real:** `CornerSegmenter` (frenada, ápice, salida y severidad por distancia) y `DeltaEngine` (remuestreo espacial con NumPy para delta en vivo, vuelta proyectada, sectores y referencia fantasma).
- **Diagnóstico determinista:** detección de frenada tardía/temprana, bloqueos, *trail braking* deficiente, subviraje, patinaje/TC, desgaste asimétrico, sobrecalentamiento, combustible/energía virtual e informe **«Top 3 curvas»**.
- **Setup coach y cuaderno por coche/circuito:** conversación guiada por evidencia real de cada vuelta (lo que AMS2 no publica se pregunta al piloto). Propone un solo cambio pequeño por tanda, se compara tras tres vueltas y no requiere IA.
- **Biblioteca y fichas de coches:** 286 coches con sus ayudas (ABS, TC), ajustes disponibles desde el volante o en boxes, entrevista guiada, pruebas de marcha por curva (`gear_trials.py`) y verificación automática de respuestas de IA para no proponer ajustes inexistentes.

### Entrenamientos, retos y modo Amigos
- **Retos guiados por radio:** persecución con hándicap, adelantar sin toques, consistencia, vuelta lanzada y gestión de combustible/neumáticos, con historial en SQLite y progresión de dificultad (niveles 1 a 5).
- **Servidor dedicado de AMS2 integrado:** arranque automático del servidor dedicado gratuito de Steam, conexión directa con `-connect`, gestión de práctica corta para un jugador y cierre automático al salir del juego.
- **Compartir sin servidor (códigos `SRE1`):** intercambia carreras y mejores vueltas por Discord o WhatsApp usando códigos de texto compactos con detección de errores (`R` para carrera, `L` para vuelta).

### Radio de carrera, voz y overlays
- **Ingeniero de carrera y spotter:** cálculo de combustible y paradas, diferencias reales con la IA, avisos de coches en paralelo/detrás, banderas, resumen post-carrera y respuestas instantáneas sin IA a preguntas frecuentes (gasolina, neumáticos, tiempos, clima).
- **Pitidos por distancia y radio IA:** pitidos compensados por velocidad y tiempo de reacción. Pipeline modular `STT → Context Builder (JSON) → LLM → TTS` con proveedores intercambiables (determinista, Ollama, Gemini/OpenAI-compatible, Piper, Kokoro).
- **Overlays en vivo (`/overlay`):** HUD de alto contraste y transparente (`?transparent=1`) para OBS o ventana *always-on-top*, con ventanas específicas de **Curva**, **Salida y vuelta a pista** y **Récord mundial**. Se ocultan automáticamente en menús, pausa y repeticiones.
- **Panel web local (`/`):** ocho secciones (Portada, Academia, Hoja, En pista, Vueltas, Amigos, Coche y Taller) con gráficas y fuentes incluidas en local (`src/web/fonts`, licencia OFL), sin depender de CDNs externos.
- **Modo VR:** cierra y bloquea los overlays manteniendo activos los pitidos, la radio, el PTT y los avisos de combustible, energía y neumáticos por voz.

## Privacidad y datos

Por defecto, la app funciona en local y **nada sale de tu PC sin que lo actives o pulses un botón**:
- **Funciones online opcionales (`cloud/`):** el tablón de amigos, las fichas compartidas, los récords y el intercambio de pegatinas usan un servicio en Cloudflare Workers/D1. Si la dirección del servicio no está configurada, esta sección no aparece. Las opciones automáticas vienen apagadas por defecto y requieren inicio de sesión con Google cuando el servicio lo exige.
- **IA externa opcional:** el motor por defecto es determinista (sin IA). Si activas **Google Gemini** con tu propia clave en *Taller → IA del ingeniero*, el texto de tus preguntas y los datos de la sesión se envían a Google. La clave se guarda solo en tu `config/settings.json` local.
- **Copias de seguridad:** desde *Taller → Copia de seguridad y empezar de cero* puedes respaldar o restaurar tus vueltas, setups, monedas, pegatinas y ajustes en `%LOCALAPPDATA%\SimRaceEngineer\data\copias`. Estas copias incluyen tus claves de IA/voz locales: no las compartas con nadie.

## Inicio rápido (Windows / PowerShell)

1. Crea tu configuración local a partir del ejemplo:
   ```powershell
   Copy-Item config\settings.example.json config\settings.json

```

2. Instala dependencias (Python 3.11+):
```powershell
pip install -e ".[dev]"

```


3. Ejecuta las comprobaciones del proyecto:
```powershell
pytest
mypy
node --check src/web/app.js

```


4. Arranca el servidor local:
```powershell
python src/server/ws_server.py

```


5. Abre en tu navegador u OBS:
* **Panel de Ingeniero / Post-Sesión:** `http://127.0.0.1:8765/`
* **Overlay en vivo (fondo oscuro):** `http://127.0.0.1:8765/overlay`
* **Overlay transparente para OBS:** `http://127.0.0.1:8765/overlay?transparent=1`



> **Probar sin el juego:** en `config/settings.json`, cambia `"active": "mock_replay"` dentro de `adapter` y arranca el servidor para generar vueltas de ejemplo. La versión instalada arranca siempre con AMS2.

## IA local y voz

* **Ollama (local):** en *Taller → IA del ingeniero*, el perfil «Pista ligero» usa un modelo pequeño, limita el contexto y libera la memoria de vídeo al terminar la tanda.
* **Voz:** en *Taller → Audio y Voz* puedes elegir entre voz de Windows, Google, Microsoft (Álvaro/Elvira) o **PiperHub** (local y sin internet; descarga los archivos `.onnx` y `.onnx.json` y se guardan en `%LOCALAPPDATA%\SimRaceEngineer\voices`).

## Empaquetado (Instalador Windows)

```powershell
powershell -ExecutionPolicy Bypass -File packaging\build_installer.ps1

```

## Documentación técnica

* Arquitectura, flujo de datos, guía para añadir simuladores y diseño anti-alucinación: [docs/architecture.md](https://www.google.com/search?q=docs/architecture.md)
* Referencia de posiciones de curva contrastada con [Lovely Track Data](https://github.com/Lovely-Sim-Racing/lovely-track-data).

## Contacto y soporte

* **Web:** [https://simraceengineer.com](https://simraceengineer.com)
* **Contacto:** `contacto@simraceengineer.com`

## Licencia

Todos los derechos reservados (o sustituye esta línea por tu licencia elegida, p. ej. MIT).



```
