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

Publicada en GitHub Pages: https://clafigue8.github.io/traductor-tecnico/

- **Traducción:** en «Mi perfil» pega tu clave de API de Anthropic
  (https://console.anthropic.com/settings/keys). Se guarda solo en tu navegador y se envía
  únicamente a `api.anthropic.com`. Cada traducción consume saldo de tu cuenta de API.
- **Voz:** usa las voces del navegador o del sistema y elige automáticamente la más natural
  disponible para inglés de EE. UU., británico o español. Las voces «Natural»/«Online» de
  Edge y las de Chrome o Safari suenan mejor.
- Perfil, glosario e historial se guardan en `localStorage` (solo en ese navegador).
