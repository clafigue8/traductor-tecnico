# Traductor técnico

Traductor español ↔ inglés especializado en inglés técnico, en un solo archivo (`index.html`).

## Funciones

- **Traducir**, **Revisar mi inglés** (lo reescribe como un profesional nativo) y **Explicar término**.
- Áreas técnicas seleccionables (software, DevOps, IoT/automatización, electricidad, mecánica…) y áreas propias.
- Registro: documentación, email, chat, commits, tickets, especificaciones, presentaciones.
- Inglés de EE. UU. o británico.
- **Mi perfil**: puesto, herramientas y preferencias que se usan en cada traducción.
- **Glosario personal** obligatorio, con importación/exportación CSV (`español;inglés;nota`).
- **Archivos**: PDF (pdf.js), Word .docx (mammoth) y fotos; los PDF escaneados se leen como imagen.
- **Lectura en voz alta** con acento estadounidense, británico o español, voz y velocidad seleccionables, y pronunciación de cada término.
- Historial de las últimas 40 traducciones.

## Cómo funciona

La página está pensada para ejecutarse como artifact de Claude: usa las capacidades
`sample` (Claude para traducir y leer imágenes), `tts` (voz), `db` y `user`
(perfil, glosario e historial privados por persona). Fuera de Claude, la interfaz carga
y guarda los datos en `localStorage`.

## Fuera de Claude (GitHub Pages)

Publicada en GitHub Pages: https://clafigue8.github.io/traductor-tecnico/ (Pages es gratis
solo con el repositorio público). El motor se elige en el selector «Motor».

- **Modo gratuito (por defecto):** usa el traductor integrado de Chrome (Chrome 138 o
  posterior, en ordenador). Traduce en tu equipo sin coste y aplica tu glosario, pero no
  tiene en cuenta el perfil, las áreas ni el registro, y no lee fotos ni PDF escaneados.
  «Revisar mi inglés» y «Explicar término» no están disponibles en este modo. La primera
  vez Chrome descarga el paquete de idioma.
- **Modo Claude (opcional, con coste):** en «Mi perfil» pega tu clave de API de Anthropic
  (https://console.anthropic.com/settings/keys). Se guarda solo en tu navegador y se envía
  únicamente a `api.anthropic.com`. Cada traducción consume saldo de tu cuenta de API.
- **Voz:** usa las voces del navegador o del sistema y elige automáticamente la más natural
  disponible para inglés de EE. UU., británico o español. Las voces «Natural»/«Online» de
  Edge y las de Chrome o Safari suenan mejor.
- Perfil, glosario e historial se guardan en `localStorage` (solo en ese navegador).
