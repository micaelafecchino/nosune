# Modelo de datos de Nosune

`nosune.dbml` es el modelo de datos del MVP en formato DBML.

## Cómo verlo

1. Entrá a [dbdiagram.io](https://dbdiagram.io/d).
2. Pegá el contenido de `nosune.dbml` en el editor de la izquierda.
3. El diagrama se arma solo. Las notas de cada campo aparecen al pasar el mouse.

## La idea: ladrillos + reglas

El flow de acciones puede ser infinito, así que no lo modelamos caso por caso. Usamos pocas piezas y pocas reglas, y los casos salen de combinarlas.

**El ciclo:** alguien carga algo (carga) → se crea lo que pasó (evento) → genera documentos y tareas → alguien hace la tarea → eso crea algo nuevo (otro evento o documento).

**Los ladrillos**

| Grupo | Tablas |
|---|---|
| Personas | `usuarios`, `pacientes`, `colaboradores` |
| Ficha de emergencia | `condiciones`, `contactos_emergencia` (más datos de `pacientes`, `tratamientos` y `paciente_medicos`) |
| Coberturas | `entidades_cobertura`, `planes`, `paciente_coberturas` |
| Contexto compartido | `medicos`, `especialidades`, `instituciones`, `atenciones` |
| Médicos de cada paciente | `paciente_medicos` |
| Carpetas | `carpetas` + tablas `carpeta_*` |
| Cómo entra la información | `cargas`, `grabaciones` |
| Lo que pasa | `eventos`, `estudios`, `documentos`, `archivos`, `tratamientos` |
| Lo que se hace | `tareas`, `tarea_registros`, `notas_parte` |
| Plata | `gastos` |
| Soporte | `notificaciones`, `consentimientos`, `auditoria` |

**Las reglas**

1. Toda tarea nace de un evento, un documento, un tratamiento o una carga, y guarda de dónde salió (`origen_*`). Lo que se da de alta a mano también es una carga (canal `formulario`), así la regla se cumple siempre.
2. Toda tarea tiene un responsable o queda libre. Si queda libre, se avisa a todos y alguien toca "lo tomo yo". Cada colaborador puede tener tipos de tarea asignados por defecto.
3. Al completar una tarea se puede crear un evento o un documento nuevo. Así se cierra el ciclo.
4. Las cosas viven en carpetas (diagnóstico, síntoma o control). Un elemento puede no tener carpeta o estar en varias.
5. Todo lo que se crea desde el chat o el formulario apunta a su carga (`carga_id`). Así la app puede mostrar "Esto voy a guardar" y se sabe de dónde salió cada dato.

## Decisiones tomadas

- **Pacientes:** un paciente lo crea una sola persona, que queda como admin. Los demás entran siempre por invitación. Al crear una cuenta se crea también tu propio paciente (vínculo `titular`), así cualquiera puede cuidarse a sí mismo y además colaborar con otros.
- **Permisos:** hay un permiso general por paciente (`colaboradores.permiso`), que se puede cambiar por carpeta (`carpeta_permisos`). Además, `colaboradores.alcance` define qué se ve: `todo` o `solo_tareas` (la cuidadora ve tareas, compras, el diario y la ficha de emergencia, pero no la historia clínica).
- **Carpetas privadas:** `carpetas.privada` hace que solo la vean los admins y quienes figuren en `carpeta_permisos`. Un colaborador que entra después no la ve por defecto. `mostrar_en_historia` es el interruptor "Mostrarla junto con el resto de mi historia".
- **Ficha de emergencia:** no es una tabla. Se arma con `pacientes` (DNI, edad, grupo sanguíneo), `condiciones` (alergias y enfermedades), los `tratamientos` activos (remedios que toma), la cobertura principal, `contactos_emergencia` y el médico de cabecera.
- **Médicos e instituciones:** son un catálogo compartido entre todas las cuentas. Se arma con bases públicas más lo que cargan los usuarios, y se pueden verificar y fusionar duplicados. Un médico cargado por una familia lo ven solo las familias que lo tienen en su lista hasta que se verifica.
- **Médicos de cada paciente:** `paciente_medicos` es la lista "Médicos" de la pestaña Turnos. Ahí está quién es el médico de cabecera y la nota privada de la familia ("Prefiere recibir los estudios por email").
- **Coberturas:** un paciente puede tener varias (por ejemplo PAMI + prepaga), cada una con su plan.
- **Estudios:** tienen tabla propia, con su ciclo (pedido → agendado → realizado → con resultado). **El turno del estudio es un evento** de tipo `estudio` (`eventos.estudio_id`), así la agenda lee una sola tabla. La orden y el resultado son documentos que apuntan al estudio.
- **Sesiones:** un tratamiento por sesiones (quimio, kinesio) es un `tratamiento` de tipo `sesiones` con `sesiones_total`. Cada sesión es un evento de tipo `sesion` con su número ("sesión 4 de 6").
- **Lo que hay que llevar a un turno:** `evento_para_llevar` puede apuntar a un documento, a un estudio (que todavía puede no tener resultado: "falta") o a un texto libre.
- **Cargas:** cada vez que alguien carga algo (audio, mensaje, foto o formulario) queda una fila en `cargas`, con su tipo: grabación de la consulta, relato post-turno, novedad o carga manual. "Cómo le fue" (grabación o relato) siempre va asociado a un evento. Una novedad puede no tener evento.
- **Grabaciones:** el audio y su transcript literal se guardan aparte, colgados de la carga. `eventos.que_dijeron` es el resumen confirmado por la familia. Al grabar una consulta se registra que el médico estuvo de acuerdo.
- **Tareas propuestas por la IA:** quedan en estado `propuesta` hasta que alguien las confirma.
- **Tareas recurrentes:** son una sola tarea con regla de recurrencia (`regla_recurrencia`). Cada ocurrencia se registra en `tarea_registros`. Hay un responsable por tarea: si a la mañana da el remedio la cuidadora y a la noche un hijo, son dos tareas.
- **Compras:** son tareas `comprar_retirar` que se repiten por fecha fija. "Quedan 4 días" es lo que falta para la próxima ocurrencia. No se lleva stock en el MVP.
- **Tipos de tarea:** además de los originales, hay `tomar_control` (presión, glucemia), `actividad` (ejercicios), `contar_como_fue` (el "que lo cuente Juan" después de un turno) y `otra`.
- **Gastos:** entran al MVP como registro simple (monto, en qué, quién pagó, foto del ticket). Repartirlos entre hermanos queda para después.
- **Parte diario:** no es una tabla. Se arma con los registros del día, las tareas únicas, los eventos y `notas_parte`.
- **Novedades y resumen de la semana:** no hay tabla de actividad. Se arman con `notificaciones` (que ahora tienen `paciente_id`) y los datos del período.
- **Consentimientos:** se piden en el onboarding, entre crear la cuenta y elegir a quién cuidar. El de grabación se pide la primera vez que se graba.
- **Validación de documentos:** si el nombre o el plan no coinciden, se avisa y se pide revisión. No se bloquea.
- **Seguridad:** las prácticas están en la nota del `Project`, al principio del `.dbml`. `archivos` tiene `paciente_id` para poder filtrar por permisos directamente.

## Cómo se ve cada pantalla del prototipo en el modelo

| Pantalla | Tablas |
|---|---|
| Inicio | `tareas` libres primero, `cargas` para revisar, `eventos` próximos, `notificaciones` (novedades) |
| Revisar lo que armó la app | `cargas`, `grabaciones`, `eventos.que_dijeron`, `tareas` en estado `propuesta` |
| Permisos (onboarding) | `consentimientos` |
| Ficha de emergencia | `pacientes`, `condiciones`, `tratamientos` activos, `paciente_coberturas`, `contactos_emergencia`, `paciente_medicos` |
| Turnos | `tareas` `sacar_turno` (falta pedir), `eventos`, `evento_para_llevar` |
| Turnos anteriores | `eventos` realizados, filtrados por `carpeta_eventos` y médico |
| Consulta | `eventos.que_dijeron`, `grabaciones`, `tareas` con `origen_evento_id`, `tratamientos` (con `reemplaza_tratamiento_id`), `documentos` (vencimiento y validación) |
| Estudio | `estudios`, el evento de tipo `estudio` (turno), `documentos` (orden y resultado) |
| Médicos y ficha del médico | `paciente_medicos`, `medicos`, `atenciones`, `instituciones` |
| Diario | `tareas` recurrentes y únicas del día, `tarea_registros` (quién marcó, a qué hora, omitida, nota), `notas_parte` ("Cómo estuvo hoy") |
| Compras | `tareas` `comprar_retirar`, `tarea_registros` |
| Gastos | `gastos`, `documentos` de tipo `comprobante` |
| Cargar y chat | `cargas`, `grabaciones` y todo lo que apunta a la carga |
| Carpeta | `carpetas`, `carpeta_*`, `carpeta_permisos`, eventos de tipo `sesion` |
| Perfiles, invitar y asignar | `pacientes`, `colaboradores` (permiso y alcance), `colaborador_tipos_tarea_default` |
| Avisos | `usuarios.acepta_avisos` |
| Resumen de la semana | `tarea_registros`, `eventos`, `grabaciones` del período |

## Lo que el modelo guarda y el prototipo todavía no muestra

Desde la v2 del prototipo, casi todo tiene pantalla. Queda:

- Cargar y editar coberturas, condiciones y contactos de emergencia (hoy solo se ven en la ficha).
- Elegir quién ve una carpeta privada (el botón existe, la pantalla no).
- Elegir de qué se encarga cada colaborador por defecto (`colaborador_tipos_tarea_default`).

## Dudas abiertas

1. Bases públicas: confirmar que se pueden usar los registros nacionales de profesionales y establecimientos (SISA) y el registro de la Superintendencia de Servicios de Salud, y bajo qué condiciones.
2. Gastos: ¿hace falta repartirlos entre colaboradores ya en el MVP, o alcanza con registrarlos?
3. Alcance `solo_tareas`: ¿la cuidadora ve los turnos (sin lo que dijo el médico) para saber cuándo acompañar?
