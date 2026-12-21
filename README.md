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
y guarda los datos en `localStorage`, pero la traducción no está disponible.
