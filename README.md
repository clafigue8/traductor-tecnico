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

### Sin clave (gratis)

| Función | iPhone / Safari | Chrome de escritorio |
|---|---|---|
| Traducir ES↔EN (motor MyMemory) | Sí | Sí |
| Traducir ES↔EN (traductor de Chrome, en el equipo) | No | Sí (Chrome 138+) |
| Glosario personal aplicado | Sí | Sí |
| PDF con texto y Word .docx | Sí | Sí |
| Fotos y PDF escaneados (OCR con Tesseract.js en el navegador) | Sí | Sí |
| Voz con acento natural (voces del sistema) | Sí | Sí |
| Perfil, áreas y registro tenidos en cuenta | No | No |
| «Revisar mi inglés» y «Explicar término» | No | No |
| Alternativas y notas de matiz | No | No |

- **MyMemory** (mymemory.translated.net): servicio público sin clave. El texto se envía a
  ese servicio. Límite de unos 5.000 caracteres al día, o unos 50.000 si indicas un email
  en «Mi perfil».
- **OCR**: la primera vez descarga el lector de texto y los idiomas (unos 15 MB).

### Con clave de API de Anthropic (opcional, con coste)

Activa la traducción especializada con Claude (perfil, áreas, registro, revisar, explicar y
fotos leídas por Claude). La clave se guarda solo en tu navegador y se envía únicamente a
`api.anthropic.com`.

Perfil, glosario e historial se guardan en `localStorage` (solo en ese navegador).
