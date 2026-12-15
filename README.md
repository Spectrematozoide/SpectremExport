# Spectrem Export 0.7.0

Spectrem Export captura la ventana de FiveM/GTA y guarda las tomas de Spectrem Director en MP4 H.264. La aplicación escucha en `127.0.0.1`, prepara FFmpeg cuando hace falta y usa nombres distintos para cada archivo de salida.

## Actualizar a 0.7.0

1. Espera a que termine cualquier exportación y cierra 0.6.1 o la preview. Las tres versiones usan el mismo puerto local `55875`.
2. Extrae `SpectremExport-0.7.0-portable.zip` en su propia carpeta y abre `SpectremExport.exe`. La versión oficial usa el perfil de 0.6.1 en `%LOCALAPPDATA%\Spectrem Export`. Si solo tenías la preview, importa sus ajustes, incluida tu preferencia de desenfoque. Las carpetas personalizadas se conservan. La salida predeterminada pasa a `Videos\Spectrem Export`.
3. En Director, abre el Timeline y pulsa **Export**. Si ya exportabas con la preview, puedes usar el mismo recurso de Director.

## Desenfoque de movimiento en Timeline

**Settings → Timeline motion blur (2× sampling)** está activado por defecto. En un Timeline sincronizado con duración conocida y salida de hasta 120 FPS, la aplicación solicita dos muestras por fotograma y las combina después de grabar. Con salida a 60 FPS, la captura intermedia trabaja a 120 FPS y el MP4 se publica a 60 FPS constantes. La detección de cortes intenta evitar mezclar planos distintos. Puede quedar una imagen doble si un corte pasa inadvertido. Las muestras repetidas reducen el efecto, y el archivo intermedio puede requerir más espacio y tiempo de finalización.

Para comparar el resultado, exporta la misma panorámica con la casilla activada y desactivada. En `nombre.mp4.capture.json`, `intermediateFps` indica la tasa del intermedio, `temporalSamples` el número de muestras solicitadas por cuadro de salida y `motionBlurApplied` confirma si el archivo publicado recibió el efecto.

## Funciones

- Dashboard WinForms: estado, encoder, carpeta de salida, archivo actual, resolución, backend, FPS solicitados/de codificación y duplicados/descartes de FFmpeg.
- Interfaz propia y mensajes de la aplicación en inglés por defecto, sin detección automática del idioma de Windows.
- Servidor HTTP propio sobre `TcpListener`; no requiere URL ACL ni privilegios de administrador.
- Puerto local fijo `55875`, compartido con Spectrem Director.
- Captura automática mediante Windows Graphics Capture (`gfxcapture`, cuando está incluido en FFmpeg), Desktop Duplication (`ddagrab`) o GDI (`gdigrab`).
- Selección automática de `h264_nvenc`, `h264_amf`, `h264_qsv` o `libx264`, con fallback durante el arranque.
- Aprovisionamiento automático y no bloqueante de FFmpeg después de abrir la interfaz; el progreso aparece en el registro y en `/v1/capabilities`/`/v1/preflight`.
- Descarga HTTPS de la versión release essentials de gyan.dev enlazada por FFmpeg, verificación SHA-256 del paquete versionado y extracción exclusiva de `bin/ffmpeg.exe`.
- Salida MP4 H.264/YUV420p a `captureFps`; `timelineFps` se conserva como dato de sincronía.
- Nombres saneados, rutas restringidas al directorio de salida, `-n` en FFmpeg y sufijos para evitar overwrite.
- Logs persistentes y archivo `.partial.mp4` recuperable si falla el cierre. **Cancel** descarta el archivo parcial.
- Modos `--headless` y `--self-test`.

La aplicación captura **video sin audio, en tiempo real**. La fluidez depende de las imágenes que FiveM entrega durante la reproducción.

## Ajustes de captura

En **Settings** se puede elegir el método de captura, FPS de exportación, resolución y calidad, además del encoder y carpeta de salida. Los ajustes se aplican a la siguiente toma:

- `captureFrameRate`: `60` por defecto, independiente de los FPS de edición de Timeline. Seleccionar `FROM DIRECTOR` guarda `0` y respeta la petición de Director. Las configuraciones anteriores sin este campo se interpretan como 60. El valor efectivo se anuncia en capabilities/preflight; el informe conserva también `requestedCaptureFps` para distinguir la petición de la tasa aplicada.

- `captureBackend`: `auto` (predeterminado), `gfxcapture`, `ddagrab` o `gdigrab`. Auto intenta los backends GPU disponibles antes de GDI para cada encoder. Una preferencia GPU puede usar fallback al iniciar; seleccionar GDI fuerza compatibilidad. No se cambia de backend a mitad de toma.
- `outputResolution`: `native` (predeterminado), `1080p`, `1440p` o `2160p`. Native conserva los píxeles de la ventana, añadiendo un borde si son impares. Las resoluciones fijas usan Lanczos y bandas si cambia la relación de aspecto, sin estirar el encuadre. Ampliar una fuente pequeña no agrega detalle real.
- `videoQuality`: `high` (predeterminado, calidad 16), `balanced` (20) o `master` (12). NVENC usa QP constante con presets P5/P4/P6 respectivamente; AMF usa QP, QSV calidad global y x264 CRF. No son una equivalencia exacta entre fabricantes. High/Master priorizan detalle y pueden generar archivos considerablemente mayores.

La captura GPU entrega texturas BGRA. Desde 0.5.1 se descargan y convierten explícitamente de RGB completo a YUV420 BT.709 limitado antes de codificar; se establecen también las propiedades de cada cuadro. Esto evita que NVENC herede etiquetas RGB/full/sRGB en un MP4 YUV como ocurrió con la ruta directa de 0.5.0. `gpuFramePath: false` es esperado: la captura y NVENC siguen usando la GPU, pero la conversión de color pasa por CPU. Se conserva la cola GDI de 8 cuadros y se desactiva la anticipación de NVENC/B-frames para acortar el arranque y el retraso del pipeline.

WGC y Desktop Duplication permiten sondear hasta el doble de la tasa intermedia, con un máximo de 240 muestras por segundo. El filtro `fps` selecciona la cadencia antes de descargar las texturas. NVENC recibe NV12 con conversión explícita BT.709 y el grabador omite el relleno cuando Native coincide con las dimensiones pares originales.

Desde **0.6.1**, WGC recibe y selecciona cuadros en una entrada `lavfi` independiente de la descarga/conversión. La cola de entrada tiene capacidad de cuatro paquetes con referencias a texturas D3D11; no copia los píxeles a RAM al encolarlos. Absorbe demoras breves del procesamiento posterior, pero una sobrecarga sostenida todavía puede perder muestras. La cola agrega uso de VRAM y puede agregar latencia; conserva los timestamps originales y el recorte de Timeline. DDA mantiene su grafo con selección explícita del adaptador/monitor. Los hilos de conversión se limitan a un cuarto de los procesadores lógicos, mínimo uno y máximo cuatro, para evitar el grupo automático de todos los procesadores. En el Ryzen 9 5900X revisado se utilizan cuatro.

Desktop Duplication usa el adaptador y salida DXGI correspondientes a la ventana y recorta su área cliente en píxeles físicos. Solo se habilita si la ventana está completamente dentro de un monitor sin rotación y está en primer plano. En ese modo, mover la ventana o perder el foco interrumpe la toma. Todos los métodos interrumpen la toma al minimizar o cambiar el tamaño de la ventana. El grabador pide a FFmpeg que cierre el archivo y registra `interruptionReason`. En captura 1× puede guardar el video interrumpido. En captura 2× conserva el intermedio como parcial para que puedas recuperarlo antes de descartarlo con **Cancel**. La vigilancia se realiza cada 250 ms. Las ventanas superpuestas pueden aparecer en la captura de escritorio. Windows Graphics Capture permite aislar la ventana.

El inicio se confirma al recibir el primer cuadro codificado, dentro del deadline existente de 2600 ms. La aplicación descubre capacidades en el arranque; no actualiza ni reemplaza automáticamente un FFmpeg existente para obtener filtros nuevos.

Cada MP4 completado tiene un informe vecino `nombre.mp4.capture.json` con backend, encoder, dimensiones, calidad, cuadros codificados, duplicados, descartes, duración y velocidad de codificación. `encodedFrames`, `videoDurationSeconds`, `encodingFps` y dup/drop describen la captura completa, incluido el preroll. Los duplicados/descartes incluyen ahora el filtro FPS previo a la conversión y CFR del encoder. El resumen del filtro llega al cerrar: `resamplerStatsAvailable=false` significa que esos contadores están incompletos; la interfaz muestra `dup/drop pending`. `conversionInputFrames` y `resampledFrames` permiten distinguir las muestras recibidas de las que pasan a conversión. Descartar muestras sobrantes puede ser normal. **Nada de esto mide imágenes únicas renderizadas por el juego.**

`outputEncodedFrames` y `outputDurationSeconds` describen el archivo publicado, después del recorte si existe. El bitrate medio usa esa duración. Los informes incluyen `sceneStartUnixMs`, `clockUncertaintyMs`, `sourceFirstFrameAtUtc`, `trimStartSeconds`, `trimDurationSeconds` y `timelineTrimmed` para revisar la sincronía.

El informe de 0.6.1 agrega:

- `capturePipeline`, `inputQueueCapacity`, `conversionThreads`: ruta efectiva y límites aplicados. WGC indica `buffered-gpu-input`. La capacidad es de la cola de entrada, no el total de cuadros internos de FFmpeg.
- `sourceCadence`: muestras antes de repetir/descartar para CFR; intervalos medidos con los timestamps de captura, no con la llegada de líneas del log.
- `sceneCadence`: mismas mediciones, solo entre los límites estimados de la escena. `averageFps` usa los intervalos entre la primera y última muestra observadas, no la duración planeada. Las pausas anteriores a la primera muestra o posteriores a la última no entran en ese promedio; revisar también sus timestamps y `observedFrames`. Una parada anticipada reporta únicamente lo observado. Es `null` sin una ventana sincronizada.
- `gapsOverOneAndHalfFrames` cuenta los intervalos que superan 1,5 períodos de captura intermedia. Para un MP4 de 60 FPS con muestreo 2×, el umbral es de 12,5 ms.
- `conversionTiming` indica cuántos cuadros se midieron, media, P95, máximo y cuántos superaron el tiempo disponible por muestra (8,33 ms a 120 FPS intermedios). El intervalo cubre la descarga de GPU, la conversión, la escala y el relleno.

P95 se calcula con intervalos de 0,25 ms hasta 1000 ms; si cae por encima, se informa el máximo como límite superior. Los acumuladores tienen memoria fija y los mensajes por cuadro no se escriben en disco. Los datos permiten comparar las capturas del usuario; todavía no permiten afirmar que cada muestra contiene una imagen distinta.

Referencias de implementación: [transporte AVFrame de lavfi](https://github.com/FFmpeg/FFmpeg/blob/master/libavdevice/lavfi.c), [captura WGC y timestamps](https://github.com/FFmpeg/FFmpeg/blob/master/libavfilter/vsrc_gfxcapture_winrt.cpp), [medición de filtros bench](https://ffmpeg.org/ffmpeg-filters.html#bench_002c-abench). La comprobación de rendimiento y compatibilidad se hace con la exportación del usuario.

## Sincronización con Timeline

La integración Lua actualizada consulta el reloj de la app en `/v1/health` y relaciona ese instante con el punto medio del viaje de ida/vuelta medido por `GetGameTimer`. Para `timeline_mp4` con un inicio programado y duración conocida, envía `sceneStartUnixMs` y `clockUncertaintyMs`. Las peticiones antiguas sin estos campos mantienen la captura manual.

La app confirma el arranque antes del inicio programado. Al terminar la escena solicita cierre, con una cola de 250 ms para el pipeline. Después elimina el preroll y la cola mediante un recorte por índices de cuadro y una segunda codificación H.264 con la calidad seleccionada. La velocidad de la acción no se altera. Esta segunda codificación agrega tiempo de guardado y otra generación de compresión; el original se conserva como parcial si la finalización falla y se elimina solo después de publicar el resultado. El dashboard muestra progreso y permite cancelar. Director continúa consultando FINALIZING hasta un resultado terminal.

Los límites se redondean a cuadros: 18.921 ms a 60 FPS solicitan 1.136 cuadros, aproximadamente 18,933 s. La parada manual anticipada conserva solo lo grabado de la escena. La precisión de alineación es aproximada: el RTT, la entrega de logs del primer cuadro y el render de FiveM introducen latencia adicional. No se promete una correspondencia exacta con el render. La primera observación usa `showinfo` sin checksum, y el texto por cuadro se descarta en memoria para evitar escribirlo en el log.

`timelineFps` es la tasa de edición del proyecto. La API anuncia `deterministicFrameExport=false`. El diseño de una futura exportación determinista se documenta en `docs/FRAME_EXPORT_DESIGN.md`.

## Requisitos

- Windows 10/11 de 64 bits con .NET Framework 4.8 runtime.
- Conexión HTTPS durante el primer arranque si FFmpeg no existe. También se admite colocar manualmente un `ffmpeg.exe` válido en la ruta administrada antes de iniciar la aplicación.
- Una ventana visible de FiveM o GTA V; los títulos compatibles se administran internamente.
- Para compilar: Roslyn C# de Visual Studio Build Tools, o el compilador de Microsoft.Net.Compilers.Toolset 4.14.0 extraído en `.build-tools/roslyn-4.14.0`. La aplicación no requiere NuGet ni .NET SDK.

## Compilar

Desde PowerShell:

```powershell
.\build.ps1
```

En esta máquina el script puede compilar directamente con el Roslyn incluido en MSBuild y las referencias del runtime de .NET Framework, incluso si falta el targeting pack 4.8. Para compilar y ejecutar las pruebas locales sin FFmpeg:

```powershell
.\build.ps1 -RunSelfTest
```

También se incluye `SpectremRecorder.sln`/`.csproj` para hosts que sí tengan instalado el developer/targeting pack de .NET Framework 4.8.

## Paquete de distribución 0.7.0

Desde PowerShell, genera una distribución nueva con sus pruebas y comprobantes:

```powershell
.\package-release.ps1
```

El resultado se guarda en `releases\0.7.0`. El ZIP portable incluye el ejecutable,
su configuración de arranque .NET, documentación y un archivo `SHA256SUMS.txt`.
`build-provenance.json` registra los hashes de las fuentes, del compilador y de
las referencias utilizadas para compilar. El script prefiere las referencias
del targeting pack 4.8 y registra cuando se utiliza el runtime local como alternativa.

La versión 0.4.4 valida cada redirección HTTPS de la descarga de FFmpeg antes
de conectarse al destino y evita divulgar datos de la toma en respuestas a
peticiones no autorizadas. Mantiene el puerto 55875 y la integración existente.

La versión 0.4.5 corrige el cierre del selector de encoder en Settings: conserva
el menú durante la vida del control y lo libera al destruir el selector. Así,
cerrarlo con Escape, seleccionar una opción o hacer clic fuera ya no destruye
el menú mientras WinForms todavía está terminando de cerrarlo.

Estos cambios y los checksums permiten revisar la procedencia e integridad del
paquete; no certifican la ausencia de malware ni garantizan cero detecciones.
El ejecutable sigue sin firma Authenticode. Si un proveedor lo detecta, envía
ese ejecutable exacto y su SHA-256 al canal de revisión de falsos positivos.

## Configuración

En el primer arranque se crea:

```text
%LOCALAPPDATA%\Spectrem Export\config.json
```

El botón **Configuración** del dashboard permite cambiar la carpeta de salida,
encoder, FPS de exportación, método de captura, resolución, calidad y desenfoque de movimiento. Se aplican a la próxima
exportación. El puerto `55875`, los títulos de ventana compatibles, la ruta
administrada de FFmpeg y su descarga automática son valores internos fijos: no
aparecen en el menú ni en `config.json`. El token, los orígenes y los tiempos
internos permanecen en el JSON avanzado.

La salida por defecto es:

```text
%USERPROFILE%\Videos\Spectrem Export
```

Al iniciar, la aplicación crea la carpeta y comprueba que pueda escribir en ella. Si Windows protege o rechaza la carpeta Videos, cambia automáticamente a `%LOCALAPPDATA%\Spectrem Export\captures`, guarda esa ruta en `config.json` y continúa el arranque.

Los logs diarios se conservan en `%LOCALAPPDATA%\Spectrem Export\logs`. Usa [`config.example.json`](config.example.json) como referencia para los ajustes avanzados. Cierra y vuelve a abrir la aplicación después de modificar el archivo.

Si falta el perfil oficial, la aplicación busca primero los ajustes en `%LOCALAPPDATA%\Spectrem Export Preview` y después en el perfil histórico `%LOCALAPPDATA%\Spectrem Recorder`. Al importar una ruta de salida predeterminada antigua usa su equivalente oficial, `Videos\Spectrem Export` o `%LOCALAPPDATA%\Spectrem Export\captures`. Las tomas ya exportadas siguen en sus carpetas originales.

Antes de usar el recorder regularmente, reemplaza `spectrem-prototype-change-me` por un token largo y aleatorio, y coloca el mismo valor en la integración de Spectrem Director.

Si FFmpeg no existe, la aplicación instala automáticamente una copia administrada en `%LOCALAPPDATA%\Spectrem Export\tools\ffmpeg.exe`. Esa ubicación y la descarga automática son fijas. Si el archivo administrado existe pero no supera `ffmpeg -version`, queda reportado como error; elimínalo y reinicia Spectrem Export para que pueda instalar una copia válida.

`ffmpegDownloadTimeoutSeconds` controla el límite total para checksum, paquete, extracción y validación (300 segundos por defecto, rango 30-1800). Los temporales se crean junto al destino y el binario solo se publica mediante un movimiento atómico después de validar SHA-256 y `ffmpeg -version`.

`startupProbeMilliseconds` (por defecto 1500 ms) es la espera máxima por intento para recibir el primer cuadro codificado. Para los backends GPU se aplica un mínimo de 1500 ms, incluso con configuraciones antiguas que guardaron 650 ms: inicializar WGC y recibir el primer informe de progreso podía tardar más y provocar un fallback prematuro. Cada espera se limita al tiempo restante del deadline total de Start, que sigue siendo 2600 ms. Cuando llega el cuadro, Start continúa inmediatamente. Un intento sin cuadros se detiene antes de probar otra combinación, y el log distingue este timeout de una salida espontánea de FFmpeg.

El listener y la interfaz se publican antes del trabajo inicial de FFmpeg. Al mostrarse la ventana, la preparación se ejecuta en segundo plano y va dejando progreso en el registro. Mientras descarga, `capabilities` y `preflight` responden sin iniciar una segunda descarga e incluyen `ffmpegProvisioning`, `ffmpegProvisionState`, `ffmpegProvisionProgress` y `ffmpegProvisionMessage`; al terminar se refresca la lista de encoders.

Además, Start tiene un deadline interno de 2600 ms. Si varios encoders fallan y no se puede confirmar uno antes de ese límite, la aplicación detiene cualquier intento propio, elimina su parcial y devuelve `START_DEADLINE_EXCEEDED`; no continúa iniciando una captura tardía después de haber respondido con error.

## Ejecutar

- Doble clic en `SpectremExport.exe`: interfaz WinForms.
- `SpectremExport.exe --headless`: servidor sin WinForms hasta Ctrl+C o hasta que el proceso sea terminado por el host.
- `SpectremExport.exe --self-test`: pruebas de loopback, token, CORS/PNA, estado de aprovisionamiento y saneamiento; no inicia FFmpeg ni usa la red.

Para probarlo en otro computador basta con extraer
`releases\0.7.0\SpectremExport-0.7.0-portable.zip` y ejecutar `SpectremExport.exe`.
La configuración, logs, carpeta de salida y copia administrada de FFmpeg se crean
para ese usuario en el primer arranque; no es necesario copiar el AppData de la
máquina de desarrollo. El ejecutable se distribuye sin firma digital, por lo que
Windows SmartScreen puede pedir confirmación al abrirlo por primera vez.

Solo puede existir una instancia local de Spectrem Export. El endpoint fijo es `http://127.0.0.1:55875/v1`.

## API v1

Todas las rutas, salvo `OPTIONS`, requieren:

```http
X-Spectrem-Token: <sharedToken>
```

El body máximo es 1 MiB. Los POST aceptan JSON; Stop y Cancel también aceptan body vacío. Estados posibles: `IDLE`, `PREPARING`, `ARMED`, `CAPTURING`, `FINALIZING`, `COMPLETE`, `ERROR`, `CANCELLED`.

| Método | Ruta | Resultado |
|---|---|---|
| GET | `/v1/health` | Identidad, versión y estado |
| GET | `/v1/capabilities` | FFmpeg, backend y encoders detectados |
| GET | `/v1/preflight` | Refresca FFmpeg/encoder y valida ventana de juego y carpeta de salida |
| GET | `/v1/takes/current` | Estado y snapshot del take |
| POST | `/v1/takes/start` | `202` cuando FFmpeg queda capturando |
| POST | `/v1/takes/stop` | Envía `q`, espera el mux final y publica el MP4 |
| POST | `/v1/takes/cancel` | Detiene FFmpeg y elimina solo el parcial |

Ejemplo de Start:

```json
{
  "takeId": "shot-0042",
  "outputName": "shot-0042-main",
  "source": "fivem",
  "context": "timeline",
  "projectId": "project-01",
  "projectName": "Trailer",
  "timelineFps": 60,
  "captureFps": 60,
  "expectedDurationMs": 12000
}
```

`context` es opcional y señala el origen lógico de la toma. Acepta un identificador seguro de 1-64 caracteres (`a-z`, `0-9`, `_`, `-`); ejemplos actuales: `timeline`, `custom_scene`, `custom_scene_attach`, `camera_manual`, `director_manual` y `action`. Se conserva en el snapshot, aparece en la interfaz y queda en los logs; no intenta sincronizar relojes entre procesos.

Stop/Cancel pueden enviar `{ "takeId": "shot-0042" }`; si se omite, operan sobre el take actual. Las respuestas exitosas usan `{ "ok": true, "state": "...", "take": { ... } }`. Los errores usan `{ "ok": false, "error": { "code": "...", "message": "..." }, "state": "...", "take": ... }`.

Si Stop excede el timeout o el mux falla, el estado pasa a `ERROR` y el parcial se mantiene para diagnóstico. Se debe llamar a Cancel para borrarlo antes de iniciar otro take; así nunca queda huérfano por reemplazar el snapshot actual.

## CORS y seguridad local

`allowedOrigins` es una lista exacta y configurable de orígenes NUI. Un preflight permitido devuelve `Access-Control-Allow-Private-Network: true`. Las peticiones sin `Origin` se admiten para el runtime Lua, pero siguen requiriendo token. La API valida Host, rechaza transfer encoding, headers duplicados/plegados, cuerpos mayores de 1 MiB y no escucha en interfaces de red.

El token compartido protege contra llamadas accidentales, pero una aplicación local con acceso a tu usuario podría leer el archivo de configuración. No expongas este puerto mediante proxy, port-forward o reglas de firewall públicas.

La descarga automática usa direcciones HTTPS fijas de `gyan.dev`, proveedor de builds para Windows enlazado desde la página oficial de FFmpeg. Primero resuelve el checksum estable a una publicación versionada y descarga exactamente el ZIP correspondiente, evitando mezclar un checksum y un paquete si el alias `release` cambia durante la operación. Se limita el tamaño descargado y extraído, no se recorren rutas del ZIP y no se ejecuta el binario hasta verificar el paquete.
