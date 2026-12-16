<p align="center"><img src="src/AImonitor.App/Assets/aimonitor-256.png" width="96" alt="AImonitor"></p>

<h1 align="center">AImonitor</h1>

<p align="center"><b>Mira en tiempo real qué hace Claude Code en tu PC con Windows: qué archivos lee y escribe, qué programas ejecuta y a qué servidores se conecta.</b></p>

<p align="center">
  <img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512BD4">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6">
  <img alt="Interfaz en español" src="https://img.shields.io/badge/interfaz-espa%C3%B1ol-2ea44f">
  <img alt="Datos locales" src="https://img.shields.io/badge/datos-100%25%20locales-2ea44f">
  <img alt="Versión 1.0.0" src="https://img.shields.io/badge/versi%C3%B3n-1.0.0-informational">
</p>

<p align="center">
  <a href="#-descarga-y-verificación">Descarga</a> ·
  <a href="#-primeros-pasos">Primeros pasos</a> ·
  <a href="#-qué-ves-en-el-tablero">Tablero</a> ·
  <a href="#-red-destinos-organización-y-geolocalización">Red</a> ·
  <a href="#-seguridad-y-privacidad">Seguridad</a> ·
  <a href="#-para-desarrolladores">Desarrolladores</a> ·
  <a href="#-preguntas-frecuentes">FAQ</a>
</p>

---

## 📌 ¿Qué es AImonitor?

Cuando le pides algo a un asistente de programación como **Claude Code**, este lee archivos, los modifica, ejecuta
comandos y se conecta a internet en tu equipo. AImonitor te deja **verlo mientras ocurre**, en el navegador, con
evidencia que puedes inspeccionar.

AImonitor junta **dos tipos de evidencia** y siempre dice de cuál se trata:

| Tipo | Fuente | Ejemplo |
|---|---|---|
| **Lo que Claude declara** | Hooks oficiales de Claude Code (PreToolUse, PostToolUse, PostToolUseFailure) | «Claude solicitó leer README.md» · «Claude reportó que creó reporte.md» · «Falló la ejecución de PowerShell (código 1)» |
| **Lo que Windows observa** | ETW (kernel), tabla de conexiones TCP, caché DNS y Sysmon (opcional) | «Windows observó una lectura de README.md» · «Windows observó el inicio de python.exe» · «Windows observó una conexión de claude.exe a api.anthropic.com (160.79.104.10:443) — Anthropic, PBC · Estados Unidos de América» |

Cuando hay evidencia suficiente, AImonitor **vincula** lo que Windows vio con la acción concreta de Claude que lo
causó: por ejemplo, la lectura de `segundo.txt` que hizo un `powershell.exe` hijo queda vinculada al comando de
PowerShell que pidió Claude. Si la evidencia es ambigua, lo dice: **«Acción de Claude indeterminada»**.

**Todo se queda en tu equipo.** AImonitor trabaja con eventos y metadatos. No guarda tus prompts, el contenido
de los archivos, los resultados completos de las herramientas ni los comandos completos, y no intercepta HTTPS.

### Pensado para

- **Personas que quieren saber qué hace la IA en su PC**, sin haber usado nunca Process Monitor ni herramientas de
  análisis. Todo se hace con botones y en español.
- **Equipos de seguridad** que quieren auditar a un agente de IA con evidencia del sistema, no solo con lo que el
  agente dice que hizo.
- **Creadores de contenido** que quieren grabar demostraciones: el **modo grabación** usa formato vertical 9:16 y
  oculta el usuario y las rutas personales.

---

## 🖼️ Capturas

| Línea de tiempo y árbol de procesos | Evidencia de cada evento |
|---|---|
| ![Tablero de AImonitor](docs/img/tablero.png) | ![Detalle técnico de un evento](docs/img/evidencia.png) |
| **Destinos de red con organización y país** | **Modo grabación 9:16 (datos ocultos)** |
| ![Pestaña Red](docs/img/red.png) | <img src="docs/img/modo-grabacion.png" width="260" alt="Modo grabación"> |

<sub>Capturas de la demostración incluida («Simulación»): los datos son ficticios.</sub>

---

## ✨ Características

| Área | Qué incluye |
|---|---|
| **Uso sin comandos** | Instalador, acceso directo, ícono en el área de notificación, tablero en el navegador y botones en español. Una sola instancia aunque lo abras varias veces. |
| **Acciones de Claude** | Hooks PreToolUse, PostToolUse y PostToolUseFailure con identificador de sesión y de llamada, herramienta, fase y hora. Configuración **temporal por sesión**: tu `settings.json` no se toca. |
| **Procesos** | Árbol expandible (Claude Code → PowerShell → Python), seguimiento de descendientes que viven milisegundos e identidad estable aunque Windows reutilice PIDs. |
| **Archivos** | Aperturas, lecturas, escrituras, creaciones, borrados y cambios de nombre con su resultado (ETW). Distingue *apertura* de *lectura observada*. |
| **Red** | Conexiones TCP de Claude y de sus procesos hijos, con el nombre del servidor, la organización (ASN), el país y, opcionalmente, la ciudad. Todo se consulta **sin conexión**. |
| **Correlación** | Vincula cada evento de Windows con la llamada de Claude que lo causó cuando hay evidencia y marca las atribuciones inciertas. |
| **Línea de tiempo** | Pestañas, búsqueda, agrupación de repeticiones (×N), filtro por proceso y vista estable mientras revisas eventos antiguos. |
| **Modo grabación** | Texto grande, formato vertical 9:16. El servidor oculta el usuario, el equipo y las rutas antes de enviarlos al navegador. |
| **Exportación** | JSON y HTML autónomo, con vista previa de los campos incluidos. |
| **Historial** | SQLite local con esquema versionado, borrado de sesiones y retención limitada. |
| **Demostración** | Sesión «Simulación» que funciona desde el primer inicio, sin Claude Code ni permisos. |
| **Seguridad** | Solo escucha en loopback, autenticación local, protección CSRF y de Origin, CSP estricta, IPC restringido a tu usuario y privilegios mínimos. |

---

## ⬇️ Descarga y verificación

Descarga desde la sección **Releases** del repositorio:

| Archivo | Para qué |
|---|---|
| `AImonitor-Setup-1.0.0-x64.exe` | **Instalador** (recomendado). Crea la entrada en el menú Inicio y, si quieres, un acceso directo en el escritorio. |
| `AImonitor-1.0.0-win-x64.zip` | **Versión portátil**: descomprimir y abrir `AImonitor.exe`. |
| `SHA256SUMS.txt` | Hashes SHA-256 de los dos archivos anteriores. |

### Verificar el hash antes de ejecutar

En PowerShell, dentro de la carpeta de descargas:

```powershell
Get-FileHash .\AImonitor-Setup-1.0.0-x64.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

Los dos valores deben ser **idénticos**. Si no coinciden, no ejecutes el archivo.

> **Aviso de Windows SmartScreen:** el instalador todavía no está firmado digitalmente, así que Windows puede
> mostrar «Windows protegió su PC». Si el hash coincide, pulsa **Más información → Ejecutar de todas formas**.

### Requisitos

| | Necesario | Opcional |
|---|---|---|
| Sistema | Windows 10 (1809) o posterior, **64 bits** | — |
| Para monitorear | [Claude Code](https://code.claude.com/docs) instalado | — |
| Archivos y conexiones muy breves | — | Aceptar el permiso de administrador al iniciar la captura (ETW) |
| Consultas DNS por proceso | — | [Sysmon](docs/sysmon/README.md) |

No hace falta instalar Node.js, el SDK de .NET ni herramientas de compilación: el instalador incluye todo.

---

## 🚀 Primeros pasos

### 1. Instalar

1. Ejecuta `AImonitor-Setup-1.0.0-x64.exe`.
2. Elige **Solo para mí** (no pide permisos) o **Para todos los usuarios** (pide permiso de administrador).
3. Marca **Crear un acceso directo en el escritorio** si lo quieres.
4. Deja marcado **Abrir AImonitor** y pulsa **Finalizar**.

### 2. Probar la demostración (sin instalar nada más)

1. AImonitor abre el tablero en tu navegador.
2. Pulsa **Ver demostración**. Verás una sesión rotulada **Simulación**: Claude lee un archivo, escribe otro,
   ejecuta PowerShell, que a su vez inicia Python, y hay una consulta DNS y una conexión ficticias. También
   aparecen un caso de atribución incierta y un comando que falla.
3. Explora las pestañas, el árbol de procesos y el detalle de los eventos. Pulsa **Detener demostración**
   cuando quieras.

### 3. Monitorear Claude Code de verdad

1. Pulsa **Elegir carpeta** y selecciona la carpeta de tu proyecto en el selector de Windows.
2. Deja marcada **«Capturar archivos con ETW»** (abajo a la derecha) si quieres ver archivos y todas las conexiones.
3. Pulsa **Iniciar Claude Code**:
   - Si ETW está marcado, Windows pedirá permiso de administrador **solo para el recolector**. Si lo rechazas,
     AImonitor sigue funcionando con hooks, procesos y conexiones.
   - Se abre una **terminal nueva con Claude Code** en tu carpeta.
4. Conversa con Claude en esa terminal como siempre. Los eventos aparecen en vivo en el tablero.
5. Pulsa **Detener captura** para terminar y guardar la sesión. **Claude Code sigue abierto.**
6. Pulsa **Exportar** si quieres guardar un resumen en JSON o HTML.

> 💡 Si cierras la pestaña del navegador, la captura sigue. Para volver, usa **Abrir tablero** en el ícono de
> AImonitor junto al reloj de Windows, o vuelve a abrir AImonitor.

### Una prueba rápida para ver todo funcionando

Con una carpeta de prueba que tenga un `README.md`, pídele a Claude:

```
Lee README.md, crea reporte.md con un resumen de una línea y ejecuta un script de PowerShell
que lea otro archivo y haga una petición HTTPS a example.com.
```

En el tablero verás las acciones declaradas por Claude, las lecturas y escrituras observadas por Windows,
el árbol `claude.exe → powershell.exe` y las conexiones a `api.anthropic.com` y `example.com`, con su
organización y su país.

---

## 🧭 Qué ves en el tablero

### Encabezado

- **AImonitor**, el proyecto activo, la duración de la sesión y los botones de control.
- **Estado de cada fuente**: Hook de Claude Code, Windows (ETW), Windows (conexiones TCP), Sysmon y
  Windows (sondeo), con el número de eventos.

| Estado | Significado |
|---|---|
| **Capturando** | La fuente funciona y está recibiendo eventos. |
| **Sin eventos observados** | La fuente funciona, pero todavía no vio nada del árbol monitoreado. |
| **Permiso requerido** | Falta el permiso de administrador (por ejemplo, rechazaste el aviso de ETW). |
| **No disponible** | La fuente no existe en el equipo (por ejemplo, Sysmon no está instalado). |
| **Captura incompleta** | Se perdieron eventos. AImonitor indica cuántos cuando lo sabe. |

Cada estado incluye un mensaje y, si corresponde, la acción concreta que debes hacer.

### Línea de tiempo

- **Pestañas:** Todo · Acciones de IA · Archivos · Procesos · Red, con el número de eventos de cada una.
- **Búsqueda** por ruta, proceso, destino, nombre de servidor, organización o país.
- **Cada fila** dice qué se observó, a qué hora, qué proceso intervino y qué fuente lo registró. La etiqueta
  verde «↳ PowerShell: …» indica que el evento está vinculado a una llamada de Claude.
- **Agrupar repetidos:** las operaciones idénticas consecutivas se agrupan con su conteo (×12). Se pueden
  desplegar.
- **Ocultar archivos del sistema:** oculta el ruido de `C:\Windows` y `Program Files` (activado por defecto).
- **Vista estable:** si subes para revisar eventos anteriores, la lista no se mueve. El botón **Volver a la
  actividad en vivo** indica cuántos eventos nuevos llegaron.

### Árbol de procesos

Muestra el proceso raíz (Claude Code) y todos sus descendientes, incluidos los terminados. Al pulsar un proceso, la
línea de tiempo se filtra a ese proceso y, si quieres, a sus descendientes. El signo **?** marca los procesos cuya
relación con una acción de Claude es incierta.

### Evidencia del evento (panel derecho)

Al abrir una fila verás, según el tipo de evento:

- **Qué se observó**, hora exacta, fuente y tipo.
- **Proceso**: nombre, PID, **identificador estable** (`PID@hora de inicio`), ProcessGuid (con Sysmon) y ejecutable.
- **Observación**: ruta, resultado (por ejemplo «Correcto» o «No encontrado»), bytes y disposición.
- **Red**: IP y puerto de destino, dirección local, estado TCP, nombre, organización, ASN, país, continente y
  ubicación aproximada.
- **Relación con la acción de Claude**: vinculado, indeterminado (con las llamadas candidatas) o sin relación,
  y el motivo.
- **Evidencia relacionada** de otras fuentes. Por ejemplo, junto a «Claude solicitó leer README.md» aparece
  «Windows observó una lectura de README.md».

### Cómo leer los textos

| Texto | Qué significa |
|---|---|
| «Claude **solicitó** …» | Hook PreToolUse: lo que Claude declaró que iba a hacer. Es una declaración, no una observación del sistema. |
| «Claude **reportó** que terminó …» | Hook PostToolUse: lo que Claude informó al terminar. |
| «**Falló** la ejecución de …» | Hook PostToolUseFailure, con el código de salida si está disponible. |
| «Windows observó **una apertura** de …» | El proceso abrió el archivo. Abrir no implica leer. |
| «Windows observó **una lectura / escritura** …» | Windows registró una operación de lectura o escritura. |
| «… un archivo temporal de reporte.md» | Escritura atómica: Claude escribe un temporal y lo renombra. El destino se **infiere** por el nombre. |
| «Ruta no disponible» / «Resultado no disponible» | Windows no entregó ese dato. AImonitor no lo inventa. |
| «Acción de Claude indeterminada» | Varias llamadas de Claude podrían explicar el evento. Se conserva el proceso, sin inventar la causa. |
| «fuera del proyecto» | La ruta está fuera de la carpeta elegida. Pasa, por ejemplo, con la configuración de Claude o con temporales. |

---

## 🌐 Red: destinos, organización y geolocalización

La pestaña **Red** tiene dos partes:

1. **Destinos de red**: una tabla con un destino por fila (nombre o IP, puertos, organización y ASN, ubicación,
   procesos y número de conexiones). Al pulsar un destino, la línea de tiempo se filtra a él.
2. **Cada conexión**, con su evidencia completa en el panel derecho.

Ejemplo real de una sesión de Claude Code:

| Destino | Organización | Ubicación aprox. | Proceso |
|---|---|---|---|
| `api.anthropic.com` (160.79.104.10:443) | Anthropic, PBC (AS399358) | Estados Unidos de América | claude.exe |
| `http-intake.logs.us5.datadoghq.com` (34.149.66.165:443) | Google LLC | Estados Unidos de América | claude.exe |
| `example.com` (172.66.147.243:443) | Cloudflare, Inc. | Estados Unidos de América | powershell.exe |

### De dónde sale cada dato

| Dato | Fuente | Permisos |
|---|---|---|
| Conexiones TCP | **Tabla de conexiones de Windows** (lo mismo que `netstat`), leída cada 0,25 s, solo para los procesos del árbol monitoreado | Ninguno |
| Conexiones muy breves (ms) | **ETW**: eventos TCP del kernel (conexión y aceptación) | Administrador (solo el recolector) |
| Nombre del servidor | **Caché DNS de Windows**, leída localmente sin consultas a la red | Ninguno |
| Organización (ASN) y país | Base **DB-IP Lite** offline incluida en AImonitor | Ninguno |
| Región, ciudad y coordenadas | Base de ciudades **DB-IP Lite** (opcional, ~60 MB): **Más → Geolocalización de IPs → Descargar base de ciudades** | Ninguno |
| Consulta DNS de cada proceso | **Sysmon**, evento 22 | Sysmon instalado y lectura del registro |

Si la misma conexión llega por varias fuentes, se muestra **una sola vez**.

### Ten en cuenta

- **Ninguna IP sale de tu equipo.** La geolocalización se consulta en bases locales. La descarga opcional de
  la base de ciudades solo pide el archivo público de DB-IP.
- La ubicación es la **registrada para el bloque de IPs**, no la del servidor físico. En nubes y CDN (Google
  Cloud, Cloudflare, AWS…) indica a quién pertenece la IP, no dónde corre el servicio final.
- El nombre según la caché DNS indica que **algún** proceso del equipo resolvió ese nombre a esa IP. No prueba
  que el proceso monitoreado lo haya usado. Con Sysmon, la consulta de cada proceso queda registrada.
- Las direcciones especiales se identifican sin geolocalizar: **Este equipo (loopback)**, **Red privada (local)**,
  **Enlace local**, **Red del proveedor (CGNAT)** y **Dirección ficticia (rango de documentación)**.
- No incluye UDP (por ejemplo QUIC/HTTP3) ni el contenido del tráfico.

---

## 🎥 Modo grabación

Pulsa **Modo grabación** para usar una vista pensada para grabar la pantalla y publicarla en redes sociales:

- Texto más grande, menos columnas y un marco **vertical 9:16**.
- **El servidor** reemplaza el nombre de usuario, el nombre del equipo y las rutas personales por `<usuario>`,
  `<perfil>`, `<proyecto>` y `<equipo>` **antes** de enviar los eventos al navegador. Los datos reales nunca
  llegan a esa vista, ni siquiera en el tráfico del WebSocket.
- Una exportación hecha en modo grabación aplica la misma ocultación.

---

## 📤 Exportar

**Exportar** muestra primero una **vista previa de los campos incluidos** y luego descarga uno de estos formatos:

- **JSON** (`format: aimonitor-export/1`): resumen de la sesión, estado de las fuentes y todos los eventos con
  su evidencia, listo para procesar con otras herramientas.
- **HTML autónomo**: un informe que se abre en cualquier navegador, sin conexión. Todos los datos capturados se
  escapan, y el archivo lleva una CSP que impide ejecutar scripts.

Las exportaciones desde la vista normal incluyen rutas completas. Para compartirlas, activa antes el
**Modo grabación**.

---

## 🧩 Qué depende de qué

| Función | Depende de | Si falta |
|---|---|---|
| Acciones de Claude | **Claude Code** instalado (probado con 2.1.348) | El tablero indica cómo instalarlo. La demostración sigue funcionando. |
| Árbol de procesos | ETW o, sin permisos, sondeo de procesos cada 250 ms | El sondeo puede omitir procesos muy breves. |
| Archivos | **ETW** (permiso de administrador solo para el recolector) | «Permiso requerido». Procesos, hooks y red siguen activos. |
| Conexiones TCP | Tabla de conexiones de Windows | — (siempre disponible) |
| Conexiones TCP muy breves | **ETW** | El sondeo puede omitir conexiones de menos de ~0,25 s. |
| Nombre del servidor | Caché DNS de Windows | Se muestra solo la IP. |
| Organización y país | Bases offline incluidas | — |
| Ciudad y región | Base de ciudades opcional | Se muestran organización y país. |
| Consultas DNS por proceso, ProcessGuid | **Sysmon** (eventos 1, 3, 5 y 22) | «No disponible». Todo lo demás funciona. |

---

## 🛰️ Sysmon (opcional)

**No es necesario.** Sysmon añade las consultas DNS de cada proceso y un identificador estable de procesos.
AImonitor **nunca instala ni modifica Sysmon**: solo lee su registro y conserva la configuración que ya tenga el
equipo.

Para un equipo de prueba **sin** Sysmon:

1. Descarga Sysmon desde [Microsoft Sysinternals](https://learn.microsoft.com/sysinternals/downloads/sysmon) y
   descomprímelo, por ejemplo en `C:\Sysmon`.
2. Copia [`docs/sysmon/aimonitor-sysmon.xml`](docs/sysmon/aimonitor-sysmon.xml) a esa carpeta.
3. En una consola **como administrador**:
   ```
   cd C:\Sysmon
   Sysmon64.exe -accepteula -i aimonitor-sysmon.xml
   sc query Sysmon64
   ```
4. En AImonitor, deja marcada «Capturar archivos con ETW» y acepta el permiso: Windows solo deja leer el
   registro de Sysmon con permisos de administrador.

Para desinstalarlo: `Sysmon64.exe -u` (como administrador). Guía completa: [docs/sysmon](docs/sysmon/README.md).

> Si el equipo ya usa Sysmon (por ejemplo, con Wazuh u otro SIEM), **no lo reinstales**. Comprueba con quien lo
> administra que su configuración registre los eventos 3 y 22.

---

## 🔐 Seguridad y privacidad

### Qué se captura y qué no

| Se captura (metadatos) | **No** se captura |
|---|---|
| Herramienta, fase, hora, identificador de sesión y de llamada | Prompts ni respuestas de Claude |
| Ruta del archivo pedido por Claude (saneada) | Contenido de los archivos |
| Nombre del programa ejecutado (por ejemplo `powershell`) | Comandos completos y sus argumentos |
| Código de salida | Resultados completos de las herramientas |
| Operaciones de archivo, procesos y conexiones del árbol monitoreado | Actividad de otros programas del equipo |
| IP, puerto, nombre y organización del destino | Contenido del tráfico, HTTPS, credenciales, volcados de memoria |

### Cómo se protege el tablero

- **Solo loopback:** el servidor escucha únicamente en `127.0.0.1` (puerto 47821–47830 o uno libre).
- **Autenticación local:** AImonitor abre el navegador con un código de un solo uso en el fragmento de la URL
  (`#c=…`). El navegador no envía el fragmento al servidor en las peticiones normales, y el código se borra de
  la barra de direcciones tras canjearlo por una cookie `HttpOnly; SameSite=Strict` válida solo durante esa
  ejecución.
- **Comprobación de Host y Origin**, cabecera anti-CSRF en toda operación que modifica algo y rechazo de
  solicitudes de otros sitios (`Sec-Fetch-Site`). El WebSocket exige la misma cookie y el mismo Origin.
- **CSP estricta:** sin scripts en línea ni recursos externos. El tablero no pide nada fuera del equipo.
- **Sin comandos desde el navegador:** «Iniciar Claude Code» solo recibe una referencia a la carpeta elegida en el
  selector nativo de Windows. AImonitor resuelve Claude Code localmente y ejecuta siempre el mismo flujo de
  lanzamiento.
- **Datos no confiables:** todo lo capturado se muestra como texto (nunca como HTML) y se escapa en las
  exportaciones.
- **Secretos fuera de URLs, reportes y registros.**

### Privilegios mínimos

- El servidor web y Claude Code se ejecutan **siempre con los permisos normales del usuario**.
- Solo `AImonitor.Collector.exe` se eleva, y solo si marcas ETW y aceptas el aviso de Windows. Si lo rechazas,
  todo lo demás sigue funcionando y el tablero muestra la cobertura.
- El recolector elevado se autentica con un token entregado en un archivo protegido (nunca en la línea de
  comandos), comprueba el PID de su cliente y solo acepta cinco operaciones: preparar, seguir proceso, estado,
  detener y cerrar.
- Las canalizaciones con nombre del hook y del recolector tienen ACL limitadas a tu usuario.

### Hooks de Claude Code

Por defecto AImonitor **no modifica tu configuración de Claude Code**. Para cada sesión crea un archivo de
configuración temporal y abre Claude con `--settings <archivo>`. Ese archivo registra `AImonitor.Hook.exe` como
ejecutable con argumentos (sin shell) y se borra al terminar.

El hook:

- se queda solo con los metadatos de la tabla anterior;
- entrega el evento por una canalización con nombre restringida a tu usuario y autenticada con un token;
- termina en menos de ~2,5 s pase lo que pase, sin escribir nada en la salida y con código 0, así que
  **nunca bloquea ni cambia** lo que hace Claude, aunque AImonitor esté cerrado.

**Más → Hooks permanentes de Claude Code** permite, con tu autorización explícita, agregar los hooks a
`%USERPROFILE%\.claude\settings.json`. Antes de cada cambio se guarda una copia de seguridad, se conservan tus
hooks y, al retirarlos, solo se quitan los que agregó AImonitor, aunque hayas editado el archivo mientras tanto.

---

## 💾 Datos y retención

| Qué | Dónde |
|---|---|
| Historial (SQLite, esquema versionado) | `%LOCALAPPDATA%\AImonitor\aimonitor.db` |
| Registro de diagnóstico (sin secretos ni datos capturados) | `%LOCALAPPDATA%\AImonitor\logs\aimonitor.log` |
| Base de ciudades opcional | `%LOCALAPPDATA%\AImonitor\geo\dbip-city-lite.mmdb` |
| Copias de seguridad de `settings.json` (hooks permanentes) | `%LOCALAPPDATA%\AImonitor\backups\` |

- **Retención:** como máximo **50 sesiones** y **30 días**. Cada sesión guarda hasta **250.000 eventos**; si se
  alcanza el límite, la sesión se marca «Captura incompleta».
- **Borrar sesiones:** **Más → Sesiones guardadas**.
- **Desinstalar:** el desinstalador pregunta si también quieres borrar el historial.

---

## 🛠️ Solución de problemas

| Síntoma | Qué hacer |
|---|---|
| «No se encontró Claude Code» | Instala Claude Code. AImonitor lo busca en el `PATH`, en `%USERPROFILE%\.local\bin` y en `%APPDATA%\npm`. |
| Windows (ETW): «Permiso requerido» | Rechazaste el aviso de administrador o la casilla ETW estaba desmarcada. Detén la captura y vuelve a iniciarla aceptando el aviso. |
| Sysmon: «No disponible» | Sysmon no está instalado. Es opcional. |
| Sysmon: «Permiso requerido» | Activa ETW y acepta el aviso: el recolector elevado lee el registro de Sysmon. |
| Sysmon: «Sin eventos observados» | La configuración de Sysmon no registra la red (eventos 3 y 22), o Claude aún no se conectó. |
| La pestaña Red no muestra el nombre del servidor | El nombre ya no estaba en la caché DNS de Windows. La IP, la organización y el país se muestran igual. |
| «Captura incompleta» | Se perdieron eventos. El detalle de la fuente indica cuántos. |
| El navegador no se abrió | Usa **Abrir tablero** en el ícono de AImonitor junto al reloj. |
| Windows SmartScreen bloquea el instalador | Verifica el hash y pulsa **Más información → Ejecutar de todas formas**. |

---

## ❓ Preguntas frecuentes

**¿AImonitor envía mis datos a algún sitio?**
No. El servidor escucha solo en tu equipo, el tablero no carga recursos externos y la geolocalización es local.
La única conexión saliente posible es la descarga opcional de la base de ciudades, que pides tú desde el tablero.

**¿Puede AImonitor bloquear o frenar a Claude Code?**
No. Solo observa. El hook termina siempre con éxito en menos de ~2,5 s, aunque AImonitor esté cerrado.

**¿Por qué a veces veo «Claude solicitó…» pero no «Windows observó…»?**
Porque son fuentes distintas. Sin ETW no se ven operaciones de archivo, y algunas operaciones se resuelven desde
la caché de Windows sin llegar al disco. AImonitor muestra lo que tiene evidencia y no rellena lo que falta.

**¿Necesito Sysmon?**
No. Las conexiones se ven sin Sysmon. Sysmon solo añade las consultas DNS por proceso y el ProcessGuid.

**¿Funciona con Claude Code abierto por mi cuenta, fuera de AImonitor?**
AImonitor monitorea el Claude Code que inicia con **Iniciar Claude Code**, porque así puede seguir todo su árbol
de procesos desde el primer instante. Los hooks permanentes existen para versiones que no aceptan `--settings`.

**¿Qué pasa si cierro AImonitor con Claude abierto?**
Claude sigue funcionando con normalidad. «Detener captura» y «Salir de AImonitor» nunca cierran Claude.

**¿Qué tan precisa es la ubicación de una IP?**
Indica el país (y la ciudad, con la base opcional) donde está registrado el bloque de IPs. Para servicios en la
nube, lo más útil es la **organización** (por ejemplo «Anthropic, PBC» o «Google LLC»).

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    B["Navegador<br/>(tablero TypeScript)"] <-- "REST + WebSocket<br/>solo 127.0.0.1" --> A["AImonitor.exe<br/>ASP.NET Core · ícono · lanzador"]
    C["Claude Code<br/>(terminal)"] -- "hooks" --> H["AImonitor.Hook.exe"]
    H -- "canalización con nombre<br/>(token, ACL de usuario)" --> A
    K["Kernel de Windows<br/>(ETW)"] --> R["AImonitor.Collector.exe<br/>(elevado, opcional)"]
    R -- "canalización con nombre<br/>(token, PID verificado)" --> A
    T["Tabla TCP y caché DNS<br/>de Windows"] --> A
    S["Sysmon<br/>(opcional)"] --> R
    A --> D[("SQLite<br/>historial")]
    A --> G[("DB-IP Lite<br/>offline")]
```

- Cada fuente implementa una interfaz pequeña (`ICaptureSource`) y produce `RawEvent`. La demostración y las
  pruebas usan `SyntheticScenario`, que genera **exactamente los mismos** `RawEvent` que las fuentes reales.
- `EventProcessor` resuelve la identidad de cada proceso (`PID + hora de inicio`, con detección de PID
  reutilizado, o `ProcessGuid`), limita el alcance al árbol monitoreado, reordena los eventos que llegan tarde,
  vincula los eventos con las llamadas de Claude y genera los textos.
- Cada evento recibe un **número de secuencia**. Al reconectar, el navegador pide los eventos posteriores al último
  que recibió, sin huecos ni duplicados.
- Las colas son acotadas. Las pérdidas se cuentan y se muestran como «Captura incompleta».

---

## 👩‍💻 Para desarrolladores

### Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `src/AImonitor.App` | Ejecutable principal (WinExe): ASP.NET Core en loopback, API REST, WebSocket, SQLite, ícono de notificación, selector de carpetas, lanzamiento de Claude, instancia única, geolocalización. |
| `src/AImonitor.Core` | Modelo de eventos, seguimiento de procesos, correlación con llamadas de Claude, títulos, ocultación, saneamiento de hooks, exportaciones, escenario sintético. |
| `src/AImonitor.Capture` | Fuentes de Windows: ETW (procesos, archivos, TCP), tabla TCP, caché DNS, Sysmon, sondeo de procesos, cola acotada. |
| `src/AImonitor.Hook` | Ejecutable del hook de Claude Code. |
| `src/AImonitor.Collector` | Recolector que se eleva para ETW (y Sysmon). Incluye `--selftest`. |
| `web/` | Tablero en TypeScript (esbuild). Se compila a `src/AImonitor.App/wwwroot/app.js`. |
| `tests/AImonitor.Tests` | Pruebas xUnit. |
| `e2e/` | Validación de extremo a extremo (`e2e.mjs`) y en navegador real (`ui.mjs`). |
| `installer/` | Script de Inno Setup. |
| `docs/` | Guía de Sysmon, capturas y notas de versión. |

### Compilar

Requisitos (solo para compilar): **SDK de .NET 10**, **Node.js 20+** e **Inno Setup 6**.

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1
```

El script:

1. compila el tablero y ejecuta sus pruebas;
2. ejecuta las pruebas de .NET;
3. publica los tres ejecutables autocontenidos win-x64 en `artifacts\AImonitor\`;
4. genera `artifacts\AImonitor-1.0.0-win-x64.zip` y `artifacts\AImonitor-Setup-1.0.0-x64.exe`;
5. escribe `artifacts\SHA256SUMS.txt`.

Opciones: `-SkipTests`, `-SkipInstaller`.

### API local (resumen)

Todas las rutas exigen la cookie de sesión. Las que modifican algo exigen además la cabecera
`X-AImonitor-CSRF` y un `Origin` válido.

| Método | Ruta | Para qué |
|---|---|---|
| POST | `/api/auth/exchange` | Canjear el código de un solo uso por la cookie |
| GET | `/api/auth/state` | Comprobar si la sesión del navegador es válida |
| GET | `/api/state` | Estado de la app, de la sesión y de las fuentes |
| POST | `/api/folder/pick` | Abrir el selector nativo de carpetas |
| POST | `/api/capture/start` · `/api/capture/stop` | Iniciar o detener la captura (`{ folderId, useEtw }`) |
| POST | `/api/demo/start` · `/api/demo/stop` | Demostración |
| GET / DELETE | `/api/sessions` · `/api/sessions/{id}` | Listar o borrar sesiones |
| GET | `/api/sessions/{id}/events?after=N` | Eventos posteriores a la secuencia N |
| GET | `/api/sessions/{id}/export/preview?view=…` | Vista previa de los campos de la exportación |
| GET | `/api/sessions/{id}/export.json` · `.html` `?view=normal\|recording` | Exportar |
| GET / POST | `/api/geo` · `/api/geo/download-city` | Estado de la geolocalización y descarga de la base de ciudades |
| GET / POST | `/api/hooks/persistent[/install\|/uninstall]` | Hooks permanentes (con autorización) |
| POST | `/api/app/exit` | Salir de AImonitor |
| WS | `/ws?session=…&after=N&view=…` | Eventos en vivo |

### Pruebas

| Comando | Qué cubre |
|---|---|
| `cd web && npm test` | Agrupación, deduplicación por secuencia, filtros, árbol y resumen de destinos. |
| `dotnet test tests/AImonitor.Tests` | Reutilización de PID, eventos retrasados, atribución incierta, escrituras atómicas, saneamiento de hooks, edición de `settings.json`, ocultación, saneamiento de exportaciones, retención, seguridad HTTP y de WebSocket, reconexión, tabla TCP con una conexión real, geolocalización, caché DNS y deduplicación de conexiones. |
| `node e2e/e2e.mjs <AImonitor.exe> <carpeta> [--no-claude] [--etw]` | Flujo completo contra el ejecutable publicado y **Claude Code real**: instancia única, autenticación, demo, reconexión, modo grabación, hooks, archivos, procesos, red, exportaciones y salida. |
| `node e2e/ui.mjs <AImonitor.exe> <carpeta>` | El tablero en Edge sin ventana, usado como lo haría una persona. También comprueba que no haya errores de JavaScript ni peticiones externas y guarda capturas. |
| `AImonitor.Collector.exe --selftest <carpeta> [informe.json]` | Como administrador: qué eventos y campos de ETW y Sysmon recibe el recolector en el equipo. |

El **modo de validación** se activa solo con la variable de entorno `AIMONITOR_E2E=1` al iniciar el proceso
(nunca desde el navegador ni la API). Usa su propia instancia y su propia carpeta de datos, así que no interfiere
con un AImonitor abierto.

---

## ✅ Estado de la validación (v1.0.0)

Validado en **Windows 11 (10.0.26100)** con **Claude Code 2.1.348**.

| Prueba | Resultado |
|---|---|
| Pruebas automatizadas | 65 de .NET y 7 del tablero ✔ |
| Flujo real con Claude Code, sin permisos de administrador | Hooks, procesos, conexiones con nombre, organización y país ✔ |
| Flujo real con ETW | 42/42 comprobaciones: lecturas y escrituras vinculadas a la llamada de Claude, proceso hijo, conexión breve a example.com ✔ |
| Permiso de administrador rechazado | Sigue funcionando y explica la cobertura ✔ |
| Interfaz en navegador real | 27/27 comprobaciones, sin errores de JavaScript ni peticiones externas ✔ |
| Instalador | Instalación y desinstalación «solo para mí», accesos directos, instancia única ✔ |

**Pendiente:** prueba con Sysmon real, comparación manual con Process Monitor, instalación «para todos los
usuarios» y firma digital del instalador. La demostración es una **simulación** y no cuenta como validación de
la captura real.

---

## 🗺️ Limitaciones conocidas

- Solo Windows 10/11 de 64 bits.
- Sin permisos de administrador no se ven operaciones de archivo, y las conexiones de menos de ~0,25 s pueden
  no aparecer.
- No incluye UDP (QUIC/HTTP3) ni el contenido del tráfico.
- La geolocalización indica a quién pertenece el bloque de IPs, no dónde está físicamente el servidor.
- El instalador aún no está firmado digitalmente.

---

## 🙏 Créditos y licencias de terceros

- Geolocalización: **IP Geolocation by [DB-IP](https://db-ip.com)**, bases DB-IP Lite con licencia
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- ETW: [Microsoft.Diagnostics.Tracing.TraceEvent](https://github.com/microsoft/perfview) (MIT).
- Lectura de MMDB: [MaxMind.Db](https://github.com/maxmind/MaxMind-DB-Reader-dotnet) (Apache 2.0).
- Lista completa en [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

AImonitor es un proyecto independiente y no está afiliado a Anthropic ni a Microsoft. «Claude» y «Claude Code»
son marcas de Anthropic.

## 📄 Licencia

<!-- Pendiente: añade un archivo LICENSE (por ejemplo MIT) y enlázalo aquí. -->
Licencia pendiente de definir por el autor.
