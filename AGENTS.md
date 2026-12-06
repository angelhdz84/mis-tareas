# Mis Tareas — Electron

App de escritorio Windows (Electron) para gestionar tareas, 100 % sin conexión.
La fuente de la interfaz sigue siendo un único `src/index.html` sin compilación;
el backend está en el proceso principal de Electron (`electron/main.js`).
Hay una rama MÓVIL aislada: `Movil/` (mini monolítica) + `android/` (Capacitor) + APK en CI.
Interfaz, comentarios, nombres de comandos y mensajes de error en español: mantenlo así.

## Comandos
- `npm install` — una sola vez. Las `devDependencies` incluyen Electron y `electron-builder`.
- `npm run inicio` — `electron .`, lanza la app en modo desarrollo (lógico): ventana + bandeja + datos reales.
- `npm run instalador` — genera el instalador NSIS en `dist/Mis Tareas Setup <versión>.exe` (`electron-builder --win nsis`). No requiere admin ni MSVC.
- `npm run vendor` — regenera `src/vendor` (módulos `@tauri-apps/*`) tras actualizarlos; solo hace falta para la variante Tauri.
- `npm run pwa` — servidor local en `http://localhost:8088` para la PWA (carpeta `src/`); instalable desde el navegador (Edge/Chrome → «Instalar aplicación»). Funciona 100 % offline con el service worker.
- `npm run movil` / `movil:lan` — servidor local (8089) de la rama móvil (`Movil/`); `:lan` escucha en 0.0.0.0 para probar desde el teléfono por Wi-Fi (en el navegador, sin caché offline).
- `movil:sync` — `npx cap sync android` (tras tocar `Movil/`); `apk` / `apk:release` — Gradle local si hubiera SDK (normalmente se compila en GitHub Actions: `.github/workflows/apk.yml`).
- No hay pruebas, linter, typecheck. La verificación real: `npm run inicio` / `npm run movil` y probar; la APK la compila Actions.
- El directorio SÍ es repositorio git (`main`, remoto `origin` en GitHub). `git diff`/`git log` sí funcionan.
  Ignorados: `node_modules/`, `dist/`, `src-tauri/target|gen`, `android/` build outputs (su propio `.gitignore`), `.openchamber/`, `.playwright-mcp/`.

## Arquitectura
- `src/index.html` contiene TODO el frontend (CSS, HTML y JS en línea, ~1.830 líneas). Sin módulos ni empaquetador; sin CDNs ni fuentes externas.
- `electron/main.js` (proceso principal) registra por IPC el mismo contrato de comandos que tenía el backend Rust de Tauri: `cargar_tareas`, `guardar_tareas`, `crear_backup_manual`, `obtener_carpeta_datos`, `listar_backups`, `restaurar_backup`, `mostrar_notificacion`, `backup_diario`, `abrir_carpeta`, más `guardar_archivo_dialogo` y `abrir_archivo_dialogo` (exportar/importar con diálogo nativo).
- `electron/preload.js` expone `window.__TAURI_INTERNALS__.invoke(comando, argumentos)` y `window.misTareasElectron`, para que `index.html` detecte Electron (`esElectron`) y llame por IPC sin cambios de nombre.
- El frontend distingue tres modos: `esElectron` (preload), `esTauri` (`__TAURI_INTERNALS__` + imports desde `src/vendor` vía import map) y navegador (fallback `localStorage`).
- Datos en `Documentos/MisTareas/mis-tareas.json` (array JSON plano) + `backups/` (pre-guardado: últimos 20; diarios: últimos 7). Las rutas se deciden solo en `carpetaDatos()` de `electron/main.js`.
- `normalizar()` en `index.html` es la capa de esquema/migración: todo lo que entra (disco, importación, localStorage) pasa por ahí. `estado`: `pendiente|progreso|pausada|completada`; `prioridad`: `alta|media|baja`; `recur`: `no|diaria|semanal|mensual`; fechas `AAAA-MM-DD`, recordatorio ISO.
- El backend nunca interpreta el contenido de las tareas: solo transporta y copia JSON, todo el dominio del esquema vive en `normalizar()`/`guardar()` del frontend.
- PWA (`npm run pwa`, `scripts/pwa.mjs`): `src/manifest.webmanifest` + `src/sw.js` precachean `index.html`, iconos `src/icon-*.png` y vendor. El SW solo se registra fuera de Electron (modo navegador); si cambias assets, sube la versión del caché (ahora `mis-tareas-v3`) en `sw.js`.
- Tema claro/oscuro: solo variables CSS; override en `:root[data-tema="oscuro"]`, toggle `btnTema` en la barra, persistido en localStorage (`mis-tareas-tema`). No añadir colores fijos `#fff` en CSS nuevo: usar `var(--tarjeta)`/`var(--fondo)`.
- Extras por tarjeta: duplicar (`duplicarTarea`, inserta la copia debajo, reinicia estado/crono/subtareas), cronómetro (`t.cronometro:{segundos,activo}`, creado en `normalizar()`; un solo reloj vivo a la vez; tick con setInterval que actualiza solo `[data-crono]` y persiste cada 15 s). En marcha: la insignia lleva clase `.vivo` (punto que late `.crono-dot` + leyenda «en marcha») y el botón cambia a `.pausa` con clase `vivo`.
- Aire del pie: el hueco bajo los botones se hace con `padding-bottom` de `.contenedor` (90px), NO con `margin-bottom` del pie ni `padding-bottom` del `body` (con `html,body{height:100%}` y `box-sizing:border-box` ese margen no aparece al hacer scroll).
- Selección múltiple: `btnSeleccionar` → casillas `.t-check` (visibles con `body.seleccionando`), barra flotante `#barraSel` para mover estado o borrar en lote; el borrado masivo se deshace desde el toast (`undoLotePendiente`). Esc también sale del modo.
- Exportar CSV (`btnCsv`, `templeCSV()`): separador `;`, BOM `\ufeff`, comillas escapadas; el diálogo nativo de Electron acepta `filtros` opcionales en `guardar_archivo_dialogo`. La importación sigue siendo solo JSON.
- PDF: al imprimir aparece `#impCabecera` (título + fecha vía evento `beforeprint`); el pie de pantalla va oculto en `@media print`.
- Gráfico semanal en Estadísticas: `renderGraficoSemana()` (SVG, completadas por día de los últimos 14 días usando `completadaEl`).
- Tres vistas: `kanban|lista|calendario` (`vistaCalendario` en la barra, Ctrl+3). El calendario permite arrastrar tareas entre días (y a «Sin fecha»); al mover, el recordatorio sigue a la nueva fecha. La vista elegida se guarda en localStorage (`mis-tareas-vista`). Regla del formulario: el recordatorio no puede ser posterior a la fecha límite (error inline, bloquea guardar).
- Iconos de ventana/bandeja: `src-tauri/icons/icon.ico` (compartidos con la variante Tauri; si cambia, regenerar los tamaños).

## Trampas conocidas
### Rama móvil (Movil/ + android/)
- `Movil/` es ISLADA del escritorio: no tocar `src/`, `electron/` ni `src-tauri/` para la rama móvil, y viceversa. Comparten ESQUEMA, no código: `normalizar()` está DUPLICADA a propósito (desk y mini); un cambio de esquema se toca en las dos y se prueba en las dos.
- La APK se compila en Actions (`.github/workflows/apk.yml`): push a main que toque `Movil/**`/`android/**` jalona la Release flotante `apk-latest` (APK debug); etiqueta `v*` añade `assembleRelease` (firma debug salvo secretos `MIS_TAREAS_KEYSTORE*`). `android/` se commitea entero (proyecto Capacitor, NO se regenera en CI); en el runner el SDK ya existe (se escribe `local.properties`) y Gradle se cachea.
- `Movil/apk/` es SOLO local (está en `.gitignore`): el usuario guarda ahí sus copias versionadas `MisTareasMini-vN.apk` para no perderse de versión. NO commitear ni subir APKs ni nada pesado a git (el push de binarios grandes falla con HTTP 408); el APK oficial siempre sale de la Release `apk-latest`.
- En nativo (Capacitor) no hay SW ni `<a download>`: exportar copia = `@capacitor/filesystem` (writeFile base64 a Documents) + `@capacitor/share`; importar = `<input type="file">` o "pegar JSON". `esNativo` salta el registro del SW.
- Iconos Android: fuentes `assets/icon.png` + `assets/splash.png`, regenerar con `npx @capacitor/assets generate --android` si cambia la marca. Los iconos del manifest (`Movil/icon-*.png`, pociones maskable) NO son los del APK.
- `completadaEl` es ISO UTC: agrupar por día con `claveLocalDe()` (hora local), nunca `slice(0,10)` ( aplica a desk y mini).
- La versión de la APK sale de `package.json` (la traduce `android/app/build.gradle`).
- Atajos del manifest `#nueva`/`#hoy` los atiende `atenderHash()` en la mini (limpia el hash para que no se re-abran).
- Hojas de la mini separadas: el disquete `#btnCopias` abre **Copias de seguridad** (`#hojaCopias`, solo JSON) y el altavoz `#btnSonido` abre **Sonido y avisos** (`#hojaSonido`: permisos `#bloqueAvisos` + ajuste `#bloqueSonido`); ambas hoja inferior con foco/backdrop como `#hoja`. `#btnSonido`: toque = abrir `#hojaSonido` (`abrirAjustesSonido()`), pulsación larga ~500 ms = silenciar/activar con toast (`alternarSilencioSonido()`; el clic posterior se descarta con `btnSonidoLargo`). Sonido: un único WAV `Movil/alerta.wav` (TF002-2, 5,5 s de tono; **tiene que estar en la raíz de `webDir`** porque `SoundResolver` solo resuelve hijos directos de `assets/public/`), on/off en `mis-tareas-sonido` (ON por defecto) con interruptor `#swSonido` (`role="switch"`) y volumen `GAINS` suave/normal/fuerte en `mis-tareas-sonido-vol` (se aplica también al WAV, no solo al pitido sintético). `revisarRecordatorios()` dispara `reproducirSonidoAlerta()` — **una sola reproducción** por lote (el WAV dura 5,5 s: repetirlo se solaparía) — y `vibrar(250)` (los toques sueltos siguen en 14 ms). «Probar» usa el mismo camino. El pitido sintético (`pitidoSintetico()`) queda solo como fallback si el WAV no carga. En el APK, `extrasSonidoNotificacion()` añade `sound:"alerta.wav"` (el plugin crea el canal `sound_alerta` desde `assets/public/`) o `channelId:"mudo"` si está silenciado — canal creado al arrancar con `crearCanalMudo()`; `silent` es iOS-only y no sirve en Android. Claves viejas (`-modo`, `-tono`, `-archivo`) se borran al arrancar. El `AudioContext` se desbloquea en el primer `pointerdown`.
- Notificaciones del APK: `@capacitor/local-notifications` (`programarRecordatorio` al guardar con id `rt-<id>`, `cancelarRecordatorio` al borrar/completar/reabrir/duplicar; permiso pedido una vez al arrancar). El `smallIcon` debe ser un PNG con alfa en `android/app/src/main/res/drawable/` (`ic_stat_notify`): el plugin solo resuelve `drawable`, no `mipmap`; no uses `ic_launcher` como `largeIcon`.
- Subtareas plegables (ambos monolitos): cabecera `.subs-cab`/`.t-subs-cab` + wrap con `grid-template-rows: 0fr → 1fr`. Trampa: cualquier `padding` o `min-height` en el elemento interior impide que el track baje a 0; `.subs-inner`/`.t-subs-inner` no llevan padding. La alternancia es in-situ (sin re-render) para que corra la animación.
- La mini añade además: deslizar la tarjeta (derecha completa, izquierda borra con deshacer; umbral 70 px), subtarea rápida inline (`subinput`/`subadd`), filtro «Vencidas (n)» (`vista.soloVencidas`), racha de días (`rachaDias()`), resaltado de búsqueda con `<mark>` (`resaltar()`), sugerencia «continuar» (`#sugerencia`, `renderSugerencia()`, ahora EN FLUJO bajo los filtros: `position:static`, nunca `fixed` para no tapar tarjetas) y bienvenida inicial (`#bienvenida`, flag `mis-tareas-bienvenida`). El orden por prioridad ya existía en `filtrar()`.
- Densidad de la mini (pulido impeccable): los contadores (Hoy/Vencidas/Sin fecha/Hechas) viven en `.progreso-global .resumen`, no en pills sueltas bajo la cabecera (parecían filtros). Las barras de 7 días están **plegadas** tras `.dias-toggle` (icono calendario + chevron, `aria-expanded`, `diasAbiertos`); el toggle va dentro de `.fila` para no gastar una fila entera. Trampa: `.dias{display:flex}` pisa el atributo `hidden` → hace falta `.dias[hidden]{display:none}`.
- Restaurar copia en la mini: `importarDesdeTexto()` solo valida y abre `#confCopia` (diálogo con conteos «la copia trae N / ahora tienes M»); nada de `confirm()` ni de importar en `blur` del textarea (se importa con el botón `#btnCargarPegado`). `sustituirConCopia()` guarda el estado anterior en `localStorage["mis-tareas-previo"]` y en `copiaPrevia`, y el aviso permite deshacer con `#avisoAccion`. Al arrancar, si `mis-tareas-previo` existe se ofrece «Recuperar» (la app pudo cerrarse antes de deshacer). Esa clave se borra al recuperar.
- Insignias y etiquetas: `textoSobre(hex)` elige texto blanco o casi negro según la luminancia del color de etiqueta (AA en ambos temas). Los modificadores `.ins.*` tienen override en `:root[data-tema="oscuro"]` cuando el fondo es pastel. `.pista` y `.acciones` ya no se apilan: `.acciones{flex-wrap:nowrap}` y en ≤399 px el botón Editar muestra solo el icono (`.lbl`) para que el select de estado quepa en una fila.
- Formulario: `.doble` (fecha límite / se repite) pasa a una columna en ≤380 px (`No se repite` se cortaba). `.hoja .botones` es `position:sticky;bottom:0` para que Guardar siga visible con el teclado abierto.
- Cabecera: el área segura se hace con `.cima::before{height:env(safe-area-inset-top)}`, no con `padding-top:calc(...)`: el detector de impeccable no sabe leer `calc(env(...))` y marca `cramped-padding`. En ≤359 px se oculta el sufijo «mini» y el padding lateral baja a 10 px (la cabecera no debe desbordar a 320 px).
- Skills de diseño instaladas a nivel de proyecto en `.agents/skills/` (`web-design-guidelines`, `ui-ux-pro-max`), fijadas en `skills-lock.json`. Se instalan con `npx skills add -y`; no son dependencias de runtime.

- El cierre con la X oculta la ventana a la bandeja (nunca cierra). Salida real: bandeja → Salir. En pruebas automatizadas, cierra con la app mandando `saliendo` vía menú o matando el proceso.
- Los comandos IPC van con argumentos en camelCase (`{ rutaBackup }`) aunque vengan del frontend en camelCase también — no renombrar unilateralmente: el frontend y `main.js` deben quedar sincronizados.
- `package.json` NO tiene `"type": "module"` a propósito: `electron/main.js` y `preload.js` usan `require()`. Si se restaura `"type":"module"`, renombra esos archivos a `.cjs`.
- El sandbox está activo (`sandbox: true`) y `nodeIntegration: false`; el preload solo puede usar `contextBridge`/`ipcRenderer`. No expongas `fs` entero al frontend.
- La versión se sube en `package.json` y aparece en el nombre del instalador NSIS.
- `electron-builder` descarga binarios en el primer `instalador` (tarda la primera vez).
- No editar `mis-tareas-pc.zip` (copia histórica de la variante Tauri).

## Referencias
- `SPEC.md` — especificación del producto: propósito, arquitectura, contrato de comandos IPC, esquema de datos, funcionalidad y reglas.
- `README.md` — requisitos históricos de la variante Tauri, rutas de datos, atajos (siguen válidos) y solución de problemas.
- `AGENTS.md` heredado de la variante Tauri: `src-tauri/`, `npm run dev/build` ya NO son el camino principal; `npm run inicio` es el camino de desarrollo.
