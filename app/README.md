# Nosune · app de prueba

Versión funcional de Nosune para probar en el celular con datos reales de prueba.

- **Dónde se usa:** https://claude.ai/artifact/3Zq2oer4jEEYjjaNekfZD8 (privada: solo la abre la cuenta dueña y quien ella invite desde *Share*).
- **Base de datos:** se guarda en la base de la página y se copia sola a la planilla [Nosune · Base de datos (prueba)](https://docs.google.com/spreadsheets/d/1yy6dQ4TNq8SB3J-0k_uNXqwG5ugJ9zZkmJPdKlDD0_I/edit) del Drive de la dueña, con una pestaña por tabla. La app no muestra la base: se mira en la planilla.
- **Código:** `nosune.html`. Se publica como página de Claude con cuatro permisos: base de datos (`db`), identidad de quien la usa (`user`), Claude para interpretar lo que se cuenta en el chat (`sample`) y el conector Google Sheets (`mcp`, herramientas `batch_clear_values` y `update_values`) para la copia en la planilla.

## Qué funciona

- **Inicio:** lo que nadie se encargó (con "Me encargo yo"), turnos que ya pasaron sin contar, tareas de hoy, próximo turno y compras por reponer.
- **Turnos:** próximos, a pedir, anteriores y médicos; carga y edición manual.
- **Cargar (chat):** se escribe o se dicta con el micrófono del teclado; Claude separa lo que hay (consulta, turnos, tareas, compras, médicos, datos del perfil), pregunta lo que falta y guarda todo junto.
- **Tareas:** tareas diarias, semanales, mensuales o de una vez, día por día; al marcarlas queda quién y a qué hora.
- **Compras:** compras recurrentes con "Ya lo compramos" y quién lo compró.
- **Ajustes** (botón con tu nombre, arriba): estado de la copia en Google Sheets, quién sos en este celular, sumar ayudantes y cargar o borrar datos de ejemplo.

## Modelo de datos

| Colección | Qué guarda |
|---|---|
| `personas` | Perfiles de quienes se cuidan: nombre, relación, edad, alergias, enfermedades, obra social |
| `miembros` | Quienes ayudan: nombre y rol (familia o cuidador) |
| `turnos` | Especialidad, médico, lugar, fecha, hora, estado (`por_pedir`, `pedido`, `realizado`), responsable, acompañante y resumen de cómo le fue |
| `tareas` | Título, tipo, frecuencia (`diaria`, `semanal`, `mensual`, `una_vez`), días, hora, desde/hasta y responsable |
| `registros` | Una por tarea hecha en un día (`<fecha>_<tarea>`): quién la marcó y a qué hora |
| `compras` | Ítem, tipo, receta, cada cuántos días, próxima fecha, responsable e historial de compras |
| `medicos` | Nombre, especialidad, lugar y teléfono |
| `cargas` | Lo que se contó en el chat, lo que Claude entendió y cuánto se guardó |

Todos los documentos llevan `creadoEn`, `actualizadoEn` y `actualizadoPor`. La colección `config` (documento `sheets`) guarda qué planilla usar.

En la planilla, cada pestaña tiene una fila por documento; los textos van con apóstrofo adelante para que Sheets no los convierta en números o fechas, y las listas (alergias, historial) se guardan como JSON.
