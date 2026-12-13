# Nosune · app de prueba

Versión funcional de Nosune para probar en el celular con datos reales de prueba. Usa el modelo de datos de [`db/nosune.dbml`](../db/nosune.dbml): mismas tablas y mismos nombres de campos.

- **Dónde se usa:** https://claude.ai/artifact/3Zq2oer4jEEYjjaNekfZD8 (privada: solo la abre la cuenta dueña y quien ella invite desde *Share*).
- **Base de datos:** se guarda en la base de la página y se copia sola a la planilla [Nosune · Base de datos (prueba)](https://docs.google.com/spreadsheets/d/1yy6dQ4TNq8SB3J-0k_uNXqwG5ugJ9zZkmJPdKlDD0_I/edit) del Drive de la dueña, con una pestaña por tabla. La app no muestra la base: se mira en la planilla.
- **Código:** `nosune.html`. Se publica como página de Claude con cuatro permisos: base de datos (`db`), identidad de quien la usa (`user`), Claude para interpretar lo que se cuenta en el chat (`sample`) y el conector Google Sheets (`mcp`, herramientas `batch_clear_values` y `update_values`) para la copia en la planilla.

## Qué funciona

- **Inicio:** botón de emergencia, lo que nadie se encargó (con "Me encargo yo" o elegir a otra persona), turnos que ya pasaron sin contar, tareas de hoy, próximo turno con lo que hay que hacer antes y compras que tocan pronto.
- **Ficha de emergencia:** edad, grupo sanguíneo, alergias, enfermedades, remedios que toma, coberturas, a quién llamar (con botón para llamar) y médico de cabecera. Se edita desde la misma ficha.
- **Turnos:**
  - "Falta pedir": turnos y estudios sin fecha, con "Ya tiene turno: cargarlo", que crea el turno y da por hecha la tarea.
  - Turnos pedidos, anteriores y la lista de médicos del paciente (de cabecera, teléfono y nota privada de la familia).
  - El detalle de cada turno muestra qué salió de él: remedios, estudios y tareas.
- **Asistente (antes "Cargar"):** un solo lugar para cargar y para preguntar. Se escribe o se dicta con el micrófono del teclado. Claude separa lo que hay (cómo le fue, turnos, turnos a pedir, estudios y resultados, remedios y cambios de dosis, tareas, compras con su gasto, médicos, datos de emergencia, coberturas, contactos, gastos y cómo está), pregunta lo que falta y guarda todo junto, siempre con una revisión antes. También responde preguntas sobre lo cargado ("¿cuándo es el próximo turno?", "¿cuánto gastamos este mes?") y da de baja cosas ("dejó el enalapril").
- **Sin formularios de carga:** todos los botones de "agregar" o "cargar" de la app abren el asistente con el pedido ya escrito. Quedan como toques directos solo las acciones rápidas: "Me encargo yo", "Ya lo compramos" (con el monto), quién acompaña a un turno, marcar tareas y la nota del día.
- **Compras y gastos van juntos:** una compra que se repite es una tarea `comprar_retirar`; cada vez que se compra queda un `tarea_registros` y un gasto con `tarea_id` apuntando a esa compra.
- **Tareas:** remedios, controles, ejercicios y otras tareas del día, con varias horas por día. Al marcar queda quién y a qué hora; se puede anotar el valor de un control ("130/80") o que algo no se hizo y por qué. Abajo, "Cómo estuvo hoy".
- **Compras:** compras que se repiten cada N días, con "Ya lo compramos", quién lo compró y, si se quiere, cuánto salió. Pestaña **Gastos** con el total del mes y cuánto puso cada uno.
- **Usuarios y onboarding:** cada persona que usa la app es un usuario (tabla `usuarios`). La primera vez hace el onboarding completo: nombre, permisos (`consentimientos`), su perfil propio (paciente con vínculo `titular`), a quién más cuida, datos de emergencia, quién más ayuda y avisos (`acepta_avisos`). Cada usuario ve solo los pacientes en los que es colaborador. Desde Ajustes, "Cambiar de usuario" permite usar la app como otra persona en el mismo celular.
- **Ajustes** (botón con tu nombre, arriba): copia en Google Sheets, quién sos en este celular, quién ayuda con el paciente (vínculo, qué ve y qué puede hacer) y datos de ejemplo.

## Cómo usa el modelo

- Cada tabla del `.dbml` que la app usa es una colección con el mismo nombre: `usuarios`, `consentimientos`, `pacientes`, `colaboradores`, `condiciones`, `contactos_emergencia`, `entidades_cobertura`, `planes`, `paciente_coberturas`, `especialidades`, `medicos`, `instituciones`, `paciente_medicos`, `eventos`, `estudios`, `tratamientos`, `tareas`, `tarea_registros`, `notas_parte`, `cargas` y `gastos`.
- **Regla de origen:** toda tarea guarda de dónde salió (`origen_evento_id`, `origen_tratamiento_id` o `origen_carga_id`). Lo que se carga a mano también crea una `carga` con canal `formulario`.
- **Recurrencia:** `tareas.regla_recurrencia` usa formato RRULE (por ejemplo `FREQ=DAILY;BYHOUR=8,20;BYMINUTE=0`). Cada ocurrencia marcada es una fila de `tarea_registros`.
- **Compras:** tareas `comprar_retirar` con `FREQ=DAILY;INTERVAL=30`. La próxima fecha es la última compra registrada más el intervalo.
- **Catálogos compartidos** (médicos, instituciones, especialidades, coberturas): se buscan por nombre y, si no existen, se crean.

### Diferencias con el modelo, a propósito de la prueba

- `created_by` guarda el usuario que cargó (`usuarios.id`). Los campos `*_por` (`registrado_por`, `completada_por`, `confirmada_por`) guardan el id del **colaborador**, porque una cuidadora puede estar anotada sin usar la app.
- Sumar a alguien que ya usa la app lo agrega directo como colaborador (`estado` aceptada), sin invitación por mail.
- Los permisos (`permiso`, `alcance`, `carpeta_permisos`) se guardan pero la app todavía no los aplica: todos ven todo.
- No están en la app: carpetas, documentos y archivos (fotos), grabaciones de audio, atenciones, notificaciones y auditoría. Tampoco se cifran el DNI ni el número de afiliado.
- Todos los documentos llevan además `ejemplo` (si es dato de ejemplo), `created_at`, `updated_at` y `updated_by`. La colección `config` (documento `sheets`) guarda qué planilla usar.

En la planilla, cada pestaña tiene una fila por documento. Los textos van con apóstrofo adelante para que Sheets no los convierta en números o fechas, y las listas se guardan como JSON.
