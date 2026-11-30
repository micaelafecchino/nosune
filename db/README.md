# Modelo de datos de Nosune

`nosune.dbml` es el modelo de datos del MVP en formato DBML.

## Cómo verlo

1. Entrá a [dbdiagram.io](https://dbdiagram.io/d).
2. Pegá el contenido de `nosune.dbml` en el editor de la izquierda.
3. El diagrama se arma solo. Las notas de cada campo aparecen al pasar el mouse.

## La idea: ladrillos + reglas

El flow de acciones puede ser infinito, así que no lo modelamos caso por caso. Usamos pocas piezas y pocas reglas, y los casos salen de combinarlas.

**El ciclo:** pasa algo (evento) → genera documentos y tareas → alguien hace la tarea → eso crea algo nuevo (otro evento o documento).

**Los ladrillos**

| Grupo | Tablas |
|---|---|
| Personas | `usuarios`, `pacientes`, `colaboradores` |
| Coberturas | `entidades_cobertura`, `planes`, `paciente_coberturas` |
| Contexto compartido | `medicos`, `especialidades`, `instituciones`, `atenciones` |
| Carpetas | `carpetas` + tablas `carpeta_*` |
| Lo que pasa | `eventos`, `grabaciones`, `estudios`, `documentos`, `archivos`, `tratamientos` |
| Lo que se hace | `tareas`, `tarea_registros`, `notas_parte` |
| Soporte | `notificaciones`, `consentimientos`, `auditoria` |

**Las reglas**

1. Toda tarea nace de un evento, un documento, un tratamiento o una grabación, y guarda de dónde salió (`origen_*`).
2. Toda tarea tiene un responsable o queda libre. Si queda libre, se avisa a todos y alguien toca "lo tomo yo". Cada colaborador puede tener tipos de tarea asignados por defecto.
3. Al completar una tarea se puede crear un evento o un documento nuevo. Así se cierra el ciclo.
4. Las cosas viven en carpetas (diagnóstico, síntoma o control). Un elemento puede no tener carpeta o estar en varias.

## Decisiones tomadas

- **Pacientes:** un paciente lo crea una sola persona, que queda como admin. Los demás entran siempre por invitación. Al crear una cuenta se crea también tu propio paciente (vínculo `titular`), así cualquiera puede cuidarse a sí mismo y además colaborar con otros.
- **Permisos:** hay un permiso general por paciente (`colaboradores.permiso`), que se puede cambiar por carpeta (`carpeta_permisos`).
- **Médicos e instituciones:** son un catálogo compartido entre todas las cuentas. Se arma con bases públicas más lo que cargan los usuarios, y se pueden verificar y fusionar duplicados.
- **Coberturas:** un paciente puede tener varias (por ejemplo PAMI + prepaga), cada una con su plan.
- **Estudios:** tienen tabla propia, con su ciclo (pedido → agendado → realizado → con resultado). La orden y el resultado son documentos que apuntan al estudio.
- **Grabaciones:** el audio y su transcript literal se guardan aparte. `eventos.que_dijeron` es el resumen confirmado por la familia.
- **Tareas propuestas por la IA:** quedan en estado `propuesta` hasta que alguien las confirma.
- **Tareas recurrentes:** son una sola tarea con regla de recurrencia (`regla_recurrencia`). Cada ocurrencia se registra en `tarea_registros`.
- **Parte diario:** no es una tabla. Se arma con los registros del día, las tareas únicas, los eventos y `notas_parte`.
- **Validación de documentos:** si el nombre o el plan no coinciden, se avisa y se pide revisión. No se bloquea.
- **Seguridad:** las prácticas están en la nota del `Project`, al principio del `.dbml`.

## Dudas abiertas

1. El turno de un estudio vive en `estudios`, no en `eventos`, así que la agenda tiene que mostrar las dos tablas juntas. ¿O preferimos que el turno del estudio sea un evento?
2. En tareas recurrentes, ¿alcanza con un responsable por tarea, o hacen falta responsables por horario (por ejemplo, cuidadora de día y un hijo de noche)?
3. Comprar remedios: ¿la compra se repite por fecha fija o por stock? Si es por stock, faltan campos de cantidad.
4. Gastos: quedaron afuera del MVP. ¿Entran?
5. Bases públicas: confirmar que se pueden usar los registros nacionales de profesionales y establecimientos (SISA) y el registro de la Superintendencia de Servicios de Salud, y bajo qué condiciones.
6. Un médico cargado por una familia, ¿se publica enseguida para todos o solo después de verificarlo?
