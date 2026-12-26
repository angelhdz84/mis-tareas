# SPEC — Mis Tareas (`mis-tareas-pc`)

## Propósito
App de escritorio para Windows de gestión de tareas personal, 100 % local y sin conexión:
sin internet, sin servidores, sin cuentas, sin CDNs. Un solo usuario, en su propio PC.

## Contexto
- Repo canónico: `F:\REPOSITORIOS GitHUB\Mis_Tareas`
- Motor actual: **Electron** (`electron/main.js` + `electron/preload.js`). La variante **Tauri 2**
  (`src-tauri/`) sigue en el repo como camino alternativo de compilación; el frontend es el mismo.
- Tercer camino: **PWA** servida en local (`npm run pwa`, `http://localhost:8088`), instalable
  desde Edge/Chrome y lanzable con doble clic (`Mis Tareas (PWA).bat` + acceso directo en el Escritorio).
- Rama **móvil** (`Mis Tareas Mini`): web monolítica en `Movil/` + APK Android vía Capacitor. Véase más abajo.
- Datos del usuario: `Documentos/MisTareas/mis-tareas.json` + `backups/`. Nunca se commitean.

## Arquitectura
- `src/index.html` — TODO el frontend (CSS + HTML + JS inline, sin empaquetador ni dependencias
  externas). ~1.800 líneas. Sin frameworks.
- `src/vendor/` + `<script type="importmap">` — copias locales de `@tauri-apps/*` para la variante
  Tauri (`npm run vendor` las regenera).
- `electron/main.js` — proceso principal: ventana + bandeja + IPC. Registra el MISMO contrato de
  comandos que tenía el backend Rust.
- `electron/preload.js` — `contextBridge` con `window.__TAURI_INTERNALS__.invoke()` y
  `window.misTareasElectron`. Sandbox activo, `nodeIntegration: false`.
- Tres modos detectados en el frontend: `esElectron` (preload), `esTauri` (import map + vendor),
  navegador (fallback `localStorage`).
- `normalizar()` es la única capa de esquema: todo lo que entra (disco, importación, localStorage)
  pasa por ahí. El backend nunca interpreta el contenido de las tareas.
- `scripts/pwa.mjs` (servidor local), `scripts/vendor.mjs` (vendor Tauri), `src/sw.js` +
  `src/manifest.webmanifest` + `src/icon-*.png` (PWA offline).
- `.agents/skills/` — skills de agente instaladas **solo para este proyecto**
  (`web-design-guidelines`, `ui-ux-pro-max`; fijadas en `skills-lock.json` con `npx skills add`).
  No son dependencias de runtime: el HTML sigue sin CDNs.

## Contrato de comandos (IPC Electron ≡ comandos Tauri)
`cargar_tareas`, `guardar_tareas`, `crear_backup_manual`, `obtener_carpeta_datos`,
`listar_backups`, `restaurar_backup`, `mostrar_notificacion`, `backup_diario`, `abrir_carpeta`,
`guardar_archivo_dialogo` (acepta `filtros` opcionales para JSON/CSV), `abrir_archivo_dialogo`.
Argumentos en camelCase, sincronizados entre `index.html` y `main.js`: no renombrar unilateralmente.

## Esquema de datos
- `estado`: `pendiente | progreso | pausada | completada`
- `prioridad`: `alta | media | baja`
- `recur`: `no | diaria | semanal | mensual`
- `fecha`: `AAAA-MM-DD`; `recordatorio`: ISO `AAAA-MM-DDTHH:mm`
- `etiquetas`: string[] (color derivado en `coloresTag`, paleta fija)
- `subtareas`: `{ id, texto, hecha, creadaEl, completadaEl }[]` (`creadaEl` en ms; si falta en una
  subtarea antigua, `normalizar()` usa la creación de la tarea; `completadaEl` en ms o `null`)
- `subsAbiertas`: boolean — plegado del bloque de subtareas (compartido por escritorio y mini;
  `normalizar()` lo deja abierto si hay 3 subtareas o menos)
- `cronometro`: `{ segundos, activo }` (creado por `normalizar()`; nunca se persiste `activo: true`;
  al completar la tarea se detiene y conserva lo cronometrado)
- `creadaEl`: number (ms), `completadaEl`: string ISO o `null` (alimenta el gráfico semanal y la
  duración de la tarea completada: `completadaEl - creadaEl`)

## Funcionalidad
- Vistas **Kanban / Lista / Calendario** (Ctrl+1/2/3), con drag & drop entre columnas y entre días;
  al mover en el calendario, el recordatorio sigue al nuevo día. Vista recordada (`mis-tareas-vista`).
- Tema **claro/oscuro** por variables CSS (`:root[data-tema="oscuro"]`), recordado (`mis-tareas-tema`).
- Creación/edición en diálogo modal centrado; entrada rápida con Enter; búsqueda, filtro por etiqueta
  y prioridad, 7 órdenes.
- Validación: el recordatorio **no puede ser posterior** a la fecha límite (error inline, bloquea guardar).
- Subtareas visibles y marcables desde la tarjeta, con barra de progreso y bloque plegable
  (cabecera «Subtareas» con la cuenta; el estado vive en `subsAbiertas`). Cada subtarea guarda su
  tiempo (desde `creadaEl` hasta `completadaEl`) y lo muestra en tarjeta y formulario.
- **Duplicar** tarea; **selección múltiple** (mover estado / borrar en lote, con deshacer);
  **cronómetro** por tarea con indicador «en marcha». Una tarea completada muestra su duración
  total y el cronómetro queda congelado.
- **Recurrencias**: al completar se genera la siguiente instancia con fecha avanzada y tiempos
  de subtareas y cronómetro reiniciados.
- **Estadísticas**: progreso global, tablas por estado/prioridad/etiquetas, tiempo cronometrado,
  duración media de tareas y subtareas, y **gráfico SVG** de completadas por día (últimos 14 días).
- **Backups**: automáticos previos a cada guardado (20) y diarios (7), gestor con restauración,
  apertura de la carpeta de datos.
- **Exportar JSON / CSV** (`;` + BOM, apto para Excel), **importar JSON**, **PDF** con cabecera propia.
- **Notificaciones nativas** de Windows en recordatorios (Electron/Tauri) o Web Notifications (navegador).
- Atajos: `Ctrl+N/F/E/I/P/T/B/1/2/3`, `Ctrl+Enter` guarda, `Esc` cierra diálogos o sale de la selección.

## Rama móvil — «Mis Tareas Mini»
Rama de naturaleza distinta: se comparte el **esquema**, no el código. Sirve del móvil 100 % sin conexión.

- `Movil/index.html` — monolito propio (CSS+HTML+JS inline, ~1.600 líneas). Sin frameworks ni CDNs.
  Vistas **Hoy / Lista / Semana** con navegación inferior (`#tabs`), FAB de nueva tarea, hoja de
  edición (`<dialog>`, con validación recordatorio ≤ fecha límite), subtareas editables en tarjeta
  y hoja, etiquetas con chips de color, búsqueda + filtro de prioridad, borrado con deshacer,
  duplicar, recurrencias, tema claro/oscuro, recordatorios in-app (aviso + vibración; Web
  Notification en navegador) y tarjetas grandes táctiles (objetivos ≥ 44 px).
- Atajos de uso de la mini: **alertas sonoras** con Web Audio (dos pitidos, interruptor
  `#btnSonido` persistido en `mis-tareas-sonido`, desbloqueo del `AudioContext` en el primer
  toque), **subtareas plegables** (mismo `subsAbiertas` que el escritorio), **deslizar** la tarjeta
  a la derecha para completar y a la izquierda para borrar (con deshacer), **subtarea rápida**
  en línea, filtro **«Vencidas (n)»**, **racha de días** con tareas completadas, **resaltado** de
  la búsqueda con `<mark>`, **FAB con sugerencia** de por dónde continuar y **bienvenida** inicial
  (flag `mis-tareas-bienvenida`).
- **Notificaciones del sistema en la APK**: `@capacitor/local-notifications` programa un aviso por
  recordatorio al guardar (`rt-<id>`) y lo cancela al borrar, completar, reabrir o duplicar; el
  permiso se pide una vez al arrancar y su estado se muestra en la hoja de copias de seguridad
  (`#estadoAvisos`, `#btnPermisoAvisos`). Icono propio `ic_stat_notify` (PNG con alfa en
  `android/app/src/main/res/drawable/`).
- `Movil/manifest.webmanifest` + `Movil/sw.js` (caché `mis-tareas-mini-v1`) — PWA offline en navegador.
  Atajos del manifest `#nueva` y `#hoy`, atendidos por `atenderHash()` (limpia el hash).
- `scripts/movil.mjs` (`npm run movil`, puerto 8089; `npm run movil:lan` → 0.0.0.0 para probar por Wi-Fi,
  aunque SIN caché offline: Chrome solo instala PWA en localhost/HTTPS — el instalable real es la APK).
- `capacitor.config.json` + `android/` — proyecto Capacitor 8 commiteado (NO se regenera en CI).
  `webDir: "Movil"`, `appId: com.mistareas.mini`. En nativo (`esNativo`) no hay SW ni `<a download>`:
  exportar copia = `@capacitor/filesystem` (`writeFile` en Documents, base64) + `@capacitor/share`;
  importar = `<input type="file">` y fallback «pegar JSON». Los datos viven en el localStorage del
  WebView; el puente PC↔móvil son los archivos JSON exportados/importados a mano.
- Iconos Android generados con `@capacitor/assets` desde `assets/icon.png` + `assets/splash.png`
  (fuentes en `assets/`, regenerables con `npx @capacitor/assets generate --android`).
- `.github/workflows/apk.yml` — push a main que toque la rama móvil ⇒ APK **debug** en la Release
  flotante `apk-latest`; etiqueta `v*` ⇒ además `assembleRelease` (firma opcional con secretos
  `MIS_TAREAS_KEYSTORE*`, sin ellos firma debug). Runner ubuntu-latest lleva el SDK; el workflow
  escribe `local.properties`, cachea Gradle y hace `npx cap sync android` antes de compilar.
- La versión de la APK sale de `package.json` (la traduce `android/app/build.gradle` a versionName/Code).
- Plugins nativos: `@capacitor/filesystem` (copias), `@capacitor/share` (compartir) y
  `@capacitor/local-notifications` (recordatorios). Tras añadir o quitar uno: `npm run movil:sync`.
- `Movil/` NO viaja en el instalador NSIS (`build.files` solo empaqueta `electron/**` y `src/**`).

### Trampas de la rama móvil
- `normalizar()` está **duplicada** a propósito (escritorio y mini). Cualquier cambio de esquema
  debe tocarse en las dos y probarse en las dos.
- `CLAVE = "mis-tareas-v2"` coincide con el escritorio, pero el localStorage es distinto (origen
  distinto: puerto 8089 / WebView nativo). En el APK el origen es `https://localhost`.
- `completadaEl` es ISO UTC: agrupar por día usa `claveLocalDe()` (hora local), no `slice(0,10)`.
- En nativo el SW ni se registra (`esNativo` lo salta); en navegador sí.

## Reglas clave
- Español en interfaz, comentarios, nombres de comandos y mensajes de error.
- Cero dependencias externas en runtime: nada de CDNs, fuentes remotas ni librerías en el HTML.
- Iconos **SVG inline** (`CAMINOS_ICO` / `ico()` / `punto()`), nunca emojis.
- Toda pantalla nueva de color debe usar variables (`--tarjeta`, `--fondo`, `--borde`…), no `#fff` fijo,
  para no romper el tema oscuro.
- El hueco bajo los botones se da con `padding-bottom` de `.contenedor` (el `margin-bottom` del pie y el
  `padding-bottom` del `body` no funcionan con `html,body{height:100%}` y `box-sizing:border-box`).
- Cambios en `sw.js`/assets ⇒ subir la versión del caché (`mis-tareas-v3` actual).
- `package.json` sin `"type": "module"` a propósito (preload/main usan `require()`).

## Verificación
No hay pruebas automatizadas en el repo. La verificación real es arrancar y usar:
- `npm run inicio` (Electron) o `npm run pwa` + navegador.
- Rama móvil: `npm run movil` (o `npm run movil:lan` para el teléfono por Wi-Fi). La APK se
  compila sola en Actions: vigilar `gh run list --workflow apk.yml`; el resultado cae en la
  Release «apk-latest» del repo.
- Comprobación de sintaxis del JS inline: extraer el `<script>` y `node --check` (escritorio y mini).
- Pruebas ad-hoc con Playwright headless sobre la PWA mockeando `localStorage`
  (guiones de sesión en `%TEMP%`, no commiteados). Último lote: 0 errores de consola,
  tema/duplicar/selección+deshacer/cronómetro/gráfico/CSV/pie verificados; en la mini, sonido,
  colapso, subtarea rápida, racha, resaltado, «vencidas», sugerencia, deslizar y avisos nativos;
  en el escritorio, colapso de subtareas (0fr → altura real) y persistencia de `subsAbiertas`.
- El instalador se genera con `npm run instalador` (NSIS, sin admin).

## Mantener
- `AGENTS.md` — convenciones y trampas del repo (leer antes de tocar).
- Añadir funciones dentro de `index.html`, sin partirlo en módulos.
- No editar `mis-tareas-pc.zip` (copia histórica de la variante Tauri).
- La versión vive en `package.json` y sale en el nombre del instalador.
- Icono de ventana/bandeja: `src-tauri/icons/icon.ico` (compartido con Tauri).
