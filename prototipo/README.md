# Prototipo de diseño · v2

Prototipo clickeable de la app mobile (33 pantallas de 390×844). Desde la v2, cada dato que muestra una pantalla tiene su lugar en el modelo de datos ([`db/`](../db/)).

## Cómo verlo

Estos archivos son el **código fuente** del prototipo, hecho en el canvas de diseño de Claude. No se abren solos en el navegador, porque necesitan el editor del canvas para mostrarse.

Para verlo e interactuar hay dos opciones:

- **Versión web:** https://micaelafecchino.github.io/nosune/ (la sirve `index.html` en la raíz, que lee estos mismos archivos).
- **Canvas de diseño**, para editar (pedile acceso a quien lo administra): https://claude.ai/artifact/QuvzAvdyBi5cPiXrEfF5y8

## Criterios de diseño

La app la van a usar sobre todo personas grandes, así que:

- Letra grande (texto principal de 17–18 px, nada por debajo de 15 px) con la tipografía Lexend, pensada para leer con facilidad.
- Alto contraste y botones de al menos 56 px de alto.
- Paleta: índigo (#4433C9) como color principal, coral para lo que necesita atención, rojo solo para emergencia; fondo lavanda muy claro y tarjetas blancas con sombra suave.
- Una sola idea por tarjeta, pocas cosas por pantalla y palabras simples ("Va con Juan", "Le toca a Laura").
- Sin scroll horizontal ni menús desplegables.
- Toda la carga es un chat que acepta audios y pregunta lo que falta; la carga manual queda siempre como respaldo.
- "Solo lo mío" en Inicio, Turnos, Diario y Compras para ver rápido lo que te toca.
- "Cómo le fue en el médico" siempre queda asociado a un turno: desde el turno ya va asociado; desde + Cargar se elige el turno antes de guardar.
- Barra de abajo con Inicio, Turnos, un botón central grande **Cargar** (turno, consulta, estudio, remedio o compra, gasto, tarea que se repite cada día, semana o mes), Diario y Compras. Los perfiles se abren tocando el nombre arriba en el inicio.

## Recorrido del usuario nuevo

Una fila del canvas muestra la experiencia desde que alguien baja la app hasta que la usa todos los días. Se puede recorrer completa en Play, empezando por `Splash.dc.html`.

| Archivo | Momento | Pantalla |
|---|---|---|
| `Splash.dc.html` | Día 0 | J1 · Entrada |
| `CrearCuenta.dc.html` | Día 0 | J2 · Crear cuenta (Google, Apple o celular) |
| `Codigo.dc.html` | Día 0 | J3 · Código por SMS |
| `Permisos.dc.html` | Día 0 | J3b · Permisos: términos, datos de salud y uso de inteligencia artificial (obligatorio por la Ley 25.326) |
| `AQuien.dc.html` | Día 0 | J4 · A quién va a cuidar (un familiar, a sí mismo o los dos) |
| `Bienvenida.dc.html` | Día 0 | J5 · Armar el perfil hablando: un audio y preguntas cortas en un chat |
| `Invitar.dc.html` | Día 0 | J6 · Sumar a la familia, con permiso completo o restringido |
| `Avisos.dc.html` | Día 0 | J7 · Activar avisos, con ejemplos de lo que va a recibir |
| `InicioDia1.dc.html` | Día 1 | J8 · Primer inicio: lo que falta completar y el consejo del primer audio |
| `InicioDia3.dc.html` | Día 3 | J9 · La app pregunta cómo le fue en el turno de ayer |
| `ResumenSemana.dc.html` | Semana 1 | J10 · Resumen para toda la familia; de ahí sigue el inicio de siempre |

## Pantallas

| Archivo | Pantalla |
|---|---|
| `Bienvenida.dc.html` | 0 · Primera vez: chat donde el usuario cuenta en un audio sobre la persona que cuida y la app pregunta lo que falta para armar el perfil |


Organizadas según los módulos del PRD.

**Módulo 1 · Historia clínica y turnos**

| Archivo | Pantalla |
|---|---|
| `Main.dc.html` | 1 · Inicio: lo que nadie se encarga, lo que hay para revisar, resumen del día, próximo turno, accesos a carga rápida y asistente |
| `Propuestas.dc.html` | 1b · Revisar lo que armó la app: el resumen de un relato y las tareas propuestas, para confirmar una por una |
| `Agenda.dc.html` | 2 · Turnos próximos: fecha, hora, institución, médico, estudios necesarios con su estado y responsable |
| `Historia.dc.html` | 3 · Historia clínica: filtros por diagnóstico, fecha, médico e institución |
| `Consulta.dc.html` | 4 · Consulta realizada: médico, quién fue, resumen y de qué audios salió, tareas, cambio de dosis, papeles con vencimiento y aviso si no coinciden con el perfil |
| `Estudio.dc.html` | 4b · Estudio: su ciclo (pedido, turno, hecho, resultado) y sus papeles |
| `Medicos.dc.html` | 5b · Médicos: listado de los médicos con botón para llamar y ver sus datos (pestaña dentro de Turnos) |
| `Medico.dc.html` | 5 · Ficha del médico: si es de cabecera, dónde atiende, qué cobertura toma, cómo pedir turno y la nota privada de la familia |
| `Cargar.dc.html` | 6 · Cargar: un chat que acepta audios. Dos tipos de audio: grabar la consulta en vivo o contar cómo le fue ("como se lo contarías a tus hermanos"). La app detecta todo lo que hay en el audio, pregunta solo lo que falta y muestra qué va a guardar. "Cargar a mano" queda como respaldo |
| `CargarTurno.dc.html` | 6b · Cargar un turno: se abre desde "+ Cargar un turno" en Turnos, directo en el paso de cómo cargarlo |
| `CargarTarea.dc.html` | 6c · Cargar una tarea que se repite: se abre desde Diario |
| `CargarCompra.dc.html` | 6d · Cargar una compra: se abre desde Compras |
| `CargarConsulta.dc.html` | 6e · Contar cómo le fue: se abre desde un turno que ya pasó, con el turno ya asociado |
| `Carpeta.dc.html` | 7 · Carpeta por diagnóstico: privada por defecto, quién la ve, si se muestra en la historia general y un tratamiento por sesiones |

**Módulo 2 · Compras recurrentes y Módulo 3 · Control diario**

| Archivo | Pantalla |
|---|---|
| `Diario.dc.html` | 8 · Tareas del día: muestra lo que toca cada día, incluidas las tareas semanales y mensuales (con su etiqueta de frecuencia); flechas para ver otros días; estado, responsable quién la marcó como hecha, las que no se hicieron (con el motivo), el valor de un control ("130/80") y "Cómo estuvo hoy" |
| `Compras.dc.html` | 9 · Compras recurrentes: cuándo toca comprar, receta, marcar como comprado, quién se ocupó y, si querés, anotar cuánto salió |
| `Gastos.dc.html` | 9b · Gastos: total del mes, cuánto puso cada uno y la lista con categoría y ticket |

**Cross app**

| Archivo | Pantalla |
|---|---|
| `Chat.dc.html` | 10 · Asistente que responde sobre el paciente con lo cargado en la app |
| `Familia.dc.html` | 11 · Perfiles y colaboradores: quién administra, quién ve todo, quién ve solo tareas y compras, y de qué se encarga cada uno por defecto |
| `Asignar.dc.html` | 12 · Asignar responsable de una tarea |
| `NuevoPerfil.dc.html` | 13 · Crear un perfil (sin cuenta o con invitación) |
| `Ficha.dc.html` | 14 · Ficha de emergencia: grupo sanguíneo, alergias, enfermedades, remedios, coberturas, contactos (pueden no tener cuenta) y médica de cabecera; se abre desde el inicio |
| `canvas.json` | Ubicación de las pantallas en el canvas |

Los datos son de ejemplo. Lo que aparece entre corchetes, como `[OBRA SOCIAL]`, son lugares para completar.

## De dónde sale cada dato

La tabla completa, pantalla por pantalla, está en [`db/README.md`](../db/README.md#cómo-se-ve-cada-pantalla-del-prototipo-en-el-modelo).
