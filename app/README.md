# Nosune · app de prueba

Versión funcional de Nosune para probar en el celular con datos reales de prueba.

- **Dónde se usa:** https://claude.ai/artifact/3Zq2oer4jEEYjjaNekfZD8 (privada: solo la abre la cuenta dueña y quien ella invite desde *Share*).
- **Código:** `nosune.html`. Se publica como página de Claude con tres permisos: base de datos (`db`), identidad de quien la usa (`user`) y Claude para interpretar lo que se cuenta en el chat (`sample`).

## Qué funciona

- **Inicio:** lo que nadie se encargó (con "Me encargo yo"), turnos que ya pasaron sin contar, tareas de hoy, próximo turno y compras por reponer.
- **Turnos:** próximos, a pedir, anteriores y médicos; carga y edición manual.
- **Cargar (chat):** se escribe o se dicta con el micrófono del teclado; Claude separa lo que hay (consulta, turnos, tareas, compras, médicos, datos del perfil), pregunta lo que falta y guarda todo junto.
- **Tareas:** tareas diarias, semanales, mensuales o de una vez, día por día; al marcarlas queda quién y a qué hora. Compras recurrentes con "Ya lo compramos" y quién lo compró.
- **Datos:** cada colección de la base y cada documento tal como queda guardado, en vivo.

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

Todos los documentos llevan `creadoEn`, `actualizadoEn` y `actualizadoPor`.
