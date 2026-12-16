# Red con Sysmon (opcional)

AImonitor ya muestra las conexiones TCP sin Sysmon (tabla de conexiones de Windows y, con permisos, ETW).
**Sysmon** (Microsoft Sysinternals) añade las **consultas DNS por proceso** (evento 22) y su propio registro de
conexiones e identidad de procesos (ProcessGuid). Sin Sysmon, la fuente «Sysmon» aparece como **No disponible**
y todo lo demás funciona igual.

AImonitor **nunca instala, configura ni modifica Sysmon**. Solo lee el registro de eventos
`Microsoft-Windows-Sysmon/Operational`, así que conserva cualquier configuración que ya tenga el equipo.

## Qué usa AImonitor

| Evento de Sysmon | Uso en AImonitor |
|---|---|
| 1 — ProcessCreate | Inicio de procesos con `ProcessGuid` y `ParentProcessGuid` (identidad estable) |
| 5 — ProcessTerminate | Fin de procesos |
| 3 — NetworkConnect | «Sysmon observó una conexión de *proceso* a *IP:puerto*» |
| 22 — DnsQuery | «Sysmon observó una consulta DNS de *proceso* a *nombre*» |

Una consulta DNS y una conexión son eventos distintos, aunque ocurran casi a la vez.

## Estados que muestra el tablero

- **No disponible**: no existe el canal de Sysmon (Sysmon no está instalado).
- **Permiso requerido**: el canal existe pero el usuario no puede leerlo. Lee el canal con el recolector
  elevado (activa «Capturar archivos con ETW») o agrega tu usuario al grupo local *Lectores del registro de eventos*.
- **Sin eventos observados**: el canal existe y se puede leer, pero no hay eventos 3 ni 22 recientes. Puede que la
  configuración de Sysmon no registre la red. AImonitor lo informa así porque la presencia del canal no
  demuestra que se capture la red.
- **Capturando**: se reciben eventos y se filtran al árbol de procesos monitoreado.

## Habilitar Sysmon en un equipo de prueba

> Usa estos pasos solo en un equipo de prueba **sin** una configuración de Sysmon previa. Si el equipo ya
> tiene Sysmon, no lo reinstales: revisa con su administrador si la configuración incluye los eventos 3 y 22.

1. Descarga Sysmon desde la página oficial de Microsoft Sysinternals
   (<https://learn.microsoft.com/sysinternals/downloads/sysmon>) y descomprímelo.
2. Copia `aimonitor-sysmon.xml` (en esta carpeta) junto a `Sysmon64.exe`.
3. En una consola **como administrador**, ejecuta:
   ```
   Sysmon64.exe -accepteula -i aimonitor-sysmon.xml
   ```
4. Comprueba que el servicio está en marcha: `sc query Sysmon64`.
5. Abre AImonitor e inicia Claude Code. Pídele, por ejemplo, que haga una solicitud HTTPS a `example.com`.
   En la pestaña «Red» deberían aparecer una consulta DNS y una conexión al puerto 443.

Para retirar Sysmon del equipo de prueba: `Sysmon64.exe -u` (como administrador).

## Privacidad

AImonitor guarda únicamente los metadatos de Sysmon que necesita (proceso, IP y puerto de destino, nombre
consultado y resultado). No intercepta tráfico, no descifra HTTPS y no guarda el contenido de las conexiones.
