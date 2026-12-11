# Notas de voz

PWA para Android que permite dictar notas de voz, transcribirlas y revisarlas.

## Funciones

- **Dictado con transcripción en vivo** mediante el reconocimiento de voz de Chrome (Web Speech API).
  Se reinicia solo tras los silencios, para dictar notas largas sin cortes.
- **Lista de notas** agrupada por día, con búsqueda que ignora tildes y mayúsculas.
- **Detalle editable**: título y texto se guardan automáticamente.
- **Dictar más**: agrega texto al final de una nota existente.
- **Copiar y compartir** (menú de compartir de Android).
- **Puntuación por voz** opcional: «punto», «coma», «dos puntos», «punto y coma», «punto y aparte», «nuevo párrafo», «nueva línea».
- **Respaldo**: exportar a Markdown o JSON e importar desde JSON.
- **Borrador de seguridad**: si la app se cierra durante un dictado, la nota se recupera al volver a abrirla.
- **Instalable**: muestra un aviso con el botón «Instalar» desde la primera visita.
- **Siempre actualizada**: el service worker usa la estrategia «red primero», así que cada cambio publicado se ve al abrir la app. Sin conexión, la app abre desde la caché.

## Requisitos y limitaciones

- Usa **Chrome para Android** (o Chrome/Edge en el computador). Firefox no tiene reconocimiento de voz.
- La app debe publicarse con **HTTPS**; si no, no se puede instalar ni usar el micrófono.
- El reconocimiento de Chrome **suele necesitar internet**. Sin conexión puedes leer y editar tus notas.
- Solo se guarda el texto, no el audio.
- En algunos teléfonos Chrome emite un pitido cada vez que reinicia el reconocimiento.
- Las notas se guardan solo en el dispositivo (IndexedDB). Exporta respaldos de vez en cuando.

## Publicar

Son archivos estáticos, sin compilación. Opciones:

- **GitHub Pages**: Settings → Pages → *Deploy from a branch* → `main` / raíz.
  Gratis solo si el repositorio es público (o con GitHub Pro).
- **Netlify** o **Cloudflare Pages**: conecta el repositorio, sin comando de build, carpeta de publicación `/`.
  Gratis también con repositorios privados.

## Probar en local

```bash
python3 -m http.server 8000
```

Abre `http://localhost:8000` (localhost cuenta como contexto seguro).

## Estructura

| Archivo | Contenido |
|---|---|
| `index.html` | Interfaz y lógica de la app |
| `manifest.json` | Datos para instalarla como app |
| `sw.js` | Service worker (red primero, caché sin conexión) |
| `icons/` | Íconos SVG y PNG |
