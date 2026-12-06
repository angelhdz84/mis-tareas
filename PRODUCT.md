# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

El usuario y personas cercanas (pareja/familia) en sus propios teléfonos. Uso personal diario: anotar tareas y confiar en que los recordatorios le despierten. No hay usuarios anónimos ni administración multiusuario.

## Product Purpose

Gestor de tareas y recordatorios para móvil. Existe para llevar el día a día sin depender de servicios externos. El éxito es: abrir la app, anotar una tarea en segundos y recibir el aviso en el momento exacto, incluso con la app cerrada.

## Positioning

Sin cuentas ni nube: 100 % offline. Todo vive en el dispositivo; las copias de seguridad son archivos JSON que el usuario exporta e importa a mano. Un gestor con registro y servidores no puede copiar esta propuesta sin dejar de ser lo que es.

## Operating Context

- APK Android construida con Capacitor a partir de un monolito `Movil/index.html` (HTML/CSS/JS en línea, sin empaquetador).
- Distribución por GitHub Actions; el usuario instala el APK descargado de la Release.
- Copias de seguridad manuales (JSON) y notificaciones nativas programadas por la app.
- Interfaz, comentarios y mensajes en español.

## Capabilities and Constraints

- 100 % offline: sin CDNs ni fuentes externas; nada puede depender de internet para verse o funcionar.
- Monolito sin build: un único `index.html`, sin empaquetador ni módulos.
- Táctil con una mano: objetivos de toque ≥44 px y acciones al alcance del pulgar.
- Idioma de la interfaz: español (hecho del repositorio, no abierto a debate).
- Recordatorios nativos con sonido (WAV único `alerta.wav`) y vibración; on/off y volumen en la app.
- Hecho sin decidir: presencia en tiendas (Play Store) más allá de la descarga directa.

## Product Principles

1. El dispositivo manda: nada de cuentas, nube o servidores; si necesita internet, no entra.
2. Un toque basta: las acciones diarias se resuelven sin pantallas ni pasos de más.
3. El aviso llega de verdad: sonido, vibración y notificación nativa funcionan con la app cerrada.
4. El usuario es dueño de sus datos: JSON legible, copias y restauración en sus manos.
5. Sin fricción de mantenimiento: un solo archivo, sin dependencias que caduquen.

## Evidence on Hand

- Código real: `Movil/index.html`, `Movil/alerta.wav`, `Movil/sw.js`, proyecto Capacitor `android/`.
- APK de ejemplo en Releases (`apk-latest`).
- No hay testimonials, métricas ni case studies: no inventarlos en ningún trabajo futuro.
