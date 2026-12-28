# Diseño: propuestas de cambios al contenido

Cómo se construye lo que define `analisis.md` (issue #22). Los números RF y RNF se refieren a ese documento. Las rutas de la línea del tiempo son del repositorio `scripture-timeline`; las demás, de este.

## 1. Panorama

```
 Árbol (vault)              Línea del tiempo
      │  oficial + bajo revisión + borrador
      └──────────────┬─────────────┘
                     │ HTTPS, JSON
                     ▼
        Servicio de propuestas (Worker) ──▶ D1 (propuestas)
                     │                  └─▶ R2 (copia periódica)
                     │ al aprobar: workflow_dispatch(id)
                     ▼
        GitHub Actions del repositorio correspondiente
          1. lee la propuesta   2. aplica al archivo fuente
          3. regenera y prueba  4. commit en main
          5. inicia la publicación  6. informa el resultado
```

## 2. Servicio

### 2.1 Ubicación

Carpeta nueva `servicio-propuestas/`, en TypeScript:

| Ruta | Contenido |
|---|---|
| `src/dominio/` | Estados, transiciones y validación. No importa nada de Cloudflare |
| `src/puertos.ts` | Interfaces `Almacen`, `Lanzador`, `Verificador` y `Reloj` |
| `src/cloudflare/` | Implementaciones con D1, Turnstile y la API de GitHub, y la entrada del Worker |
| `migrations/` | Esquema de la base |
| `test/` | Pruebas del dominio con un almacén en memoria |

Mudarse a UNRAID es agregar otra carpeta junto a `src/cloudflare/`, con SQLite o PostgreSQL.

### 2.2 Datos

```sql
CREATE TABLE propuestas (
  id            TEXT PRIMARY KEY,      -- aleatorio, no adivinable
  sitio         TEXT NOT NULL CHECK (sitio IN ('arbol','timeline')),
  estado        TEXT NOT NULL CHECK (estado IN
                ('enviada','en_revision','aprobada','aplicada',
                 'conflicto','rechazada','retirada')),
  estado_previo TEXT,                  -- visibilidad mientras se aplica
  autor         TEXT,                  -- NULL = Anónimo
  nota          TEXT,                  -- por qué se propone
  cambios       TEXT NOT NULL,         -- JSON original del autor, ver 3
  cambios_edit  TEXT,                  -- versión del maintainer; si existe, es la vigente
  revision      INTEGER NOT NULL DEFAULT 0,
  version_base  TEXT NOT NULL,         -- versión de los datos que veía el autor
  clave_hash    TEXT NOT NULL,         -- SHA-256 de la clave del autor
  motivo        TEXT,                  -- rechazo, conflicto o error
  error         INTEGER NOT NULL DEFAULT 0,
  commit_sha    TEXT,
  creada        TEXT NOT NULL,
  actualizada   TEXT NOT NULL
);
CREATE INDEX propuestas_sitio_estado ON propuestas (sitio, estado);

CREATE TABLE bitacora (
  propuesta_id TEXT NOT NULL REFERENCES propuestas(id),
  de TEXT, a TEXT NOT NULL, actor TEXT NOT NULL, fecha TEXT NOT NULL
);

CREATE TABLE sesiones (
  token_hash TEXT PRIMARY KEY, github_id INTEGER NOT NULL, vence TEXT NOT NULL
);

CREATE TABLE envios (                  -- límite por persona
  huella TEXT NOT NULL, dia TEXT NOT NULL, total INTEGER NOT NULL,
  PRIMARY KEY (huella, dia)
);
```

`huella` es un HMAC de la dirección IP con una clave secreta y el día. No se guarda la IP. Las filas de días anteriores se borran.

Cada cambio de estado usa `UPDATE … WHERE id = ? AND estado = ?` y comprueba que afectó una fila. Así, dos clics seguidos no aprueban dos veces.

### 2.3 API

| Método y ruta | Quién | Qué hace |
|---|---|---|
| `GET /v1/{sitio}/publicas` | Todos | Propuestas bajo revisión |
| `POST /v1/{sitio}/propuestas` | Todos, con Turnstile | Crea; devuelve `id` y la clave del autor, una sola vez |
| `GET /v1/propuestas/{id}` | Autor con su clave | Estado y motivo |
| `POST /v1/propuestas/{id}/retirar` | Autor con su clave | Retira |
| `GET /v1/admin/propuestas?sitio=&estado=` | Maintainer | Lista completa |
| `PUT /v1/admin/propuestas/{id}/cambios` | Maintainer | Guarda la versión editada (`cambios_edit`) y aumenta `revision`. Solo en `enviada`, `en_revision` o `conflicto` |
| `POST /v1/admin/propuestas/{id}/{accion}` | Maintainer | `publicar`, `ocultar`, `aprobar`, `rechazar`, `reabrir` o `reintentar` |
| `GET /v1/interno/propuestas/{id}` | GitHub Actions | Entrega una propuesta en estado `aprobada` |
| `POST /v1/interno/propuestas/{id}/resultado` | GitHub Actions | `aplicada`, `conflicto` o `error` |
| `GET /v1/auth/inicio`, `GET /v1/auth/regreso`, `POST /v1/auth/canje`, `POST /v1/auth/salir` | Maintainer | Sesión |

- Las respuestas públicas nunca incluyen `clave_hash`, propuestas no publicadas ni datos de sesión. Se guardan 60 s en la caché.
- Aprobar y publicar incluyen la `revision` que se está viendo; si cambió, se rechazan. Así no se aprueba algo distinto de lo revisado.
- Las rutas públicas entregan la versión vigente e indican si el maintainer la ajustó. La original solo la ven su autor y el maintainer.
- CORS acepta solo los orígenes de los dos sitios y los locales de desarrollo.
- Límites iniciales: 64 KB y 200 cambios por propuesta, 80 caracteres para el nombre, 1,000 para la nota y 10 envíos por persona al día. Son configurables.
- La validación es estructural: tipos de cambio, campos permitidos y tamaños. Lo costoso se deja a GitHub Actions por el límite de 10 ms de procesador.

### 2.4 Sesión del maintainer

1. El sitio abre `/v1/auth/inicio`, que redirige a GitHub con `state` y PKCE. El secreto de la aplicación vive en el Worker.
2. Al regresar, el Worker comprueba que el id numérico de la cuenta esté en `MAINTAINERS` y redirige al sitio con un código de un solo uso, válido por un minuto.
3. El sitio canjea el código por un token de sesión de 8 horas y lo guarda en `sessionStorage`. Lo manda en `Authorization`.

Se usa un encabezado y no una cookie para que funcione igual con dominio propio o con la dirección de Cloudflare. El destino del regreso solo puede ser uno de los dos sitios. No se pide a GitHub ningún permiso sobre repositorios.

### 2.5 Secretos

| Dónde | Secreto | Alcance |
|---|---|---|
| Worker | Token de GitHub | Solo «Actions: write» en los dos repositorios, el permiso que [pide `workflow_dispatch`](https://docs.github.com/en/rest/actions/workflows?apiVersion=2022-11-28). Sin permiso sobre el contenido |
| Worker | Secreto de la aplicación de GitHub, de Turnstile y de la huella | Uso interno |
| Worker y los dos repositorios | `PROPUESTAS_TOKEN_INTERNO` | Rutas `/v1/interno/` |
| Repositorio vault | `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID` | Workers y D1, solo de esa cuenta |

## 3. Formato de los cambios

Sobre común. `antes` es el valor oficial que veía el autor y es la base para detectar conflictos.

```json
{ "op": "setAnswer",
  "ref": { "pregunta": "¿Jesucristo resucitó?", "respuesta": "Sí",
           "recorrido": [["¿Jesucristo realmente existió?", "Sí"]],
           "unica": false },
  "campo": "gloss", "antes": "…", "despues": "…" }
```

### 3.1 Árbol

Se deriva de las operaciones que ya guarda `js/edits.js`. Al enviar, una función nueva `Edits.aPropuesta(canon, edits)`:

- junta las operaciones repetidas sobre el mismo campo y omite las que se anulan;
- agrega `antes` con el valor del contenido oficial;
- cambia los números (`Q4`, `P12`) por referencias (4.1);
- conserva los identificadores locales (`QU1`, `PU1`…) para lo que la propia propuesta crea. Al mostrarla se les antepone el identificador de la propuesta, porque se repiten entre navegadores.

| Operación actual | Campos que se comparan |
|---|---|
| `rename`, `setPostureMeta`, `setQuestion`, `setAnswer` | El campo editado |
| `addQuestion`, `addAnswer`, `attachAnswer`, `attachAxis` | Que el padre siga existiendo |
| `rewireAnswer`, `rewireAxis`, `removeAnswer`, `removeAxis` | Origen y destino actuales |
| `removeSubtree` | La lista exacta de elementos de la rama: si alguien agregó uno, hay conflicto |
| `ensureRoot` | Ninguno |

### 3.2 Línea del tiempo

Cada propuesta trata de un solo evento.

| Tipo | Contenido |
|---|---|
| `crear` | Evento completo. El identificador se deriva del título al aplicar; si ya existe, se le agrega un sufijo |
| `editar` | El `id` fijo del evento y un cambio por campo, con `antes` y `despues` |

Campos permitidos: `year`, `title`, `tags`, `shortDesc`, `fullDesc`, `image` y `parent`. El año debe poder leerse con `parseYearString`; las categorías y el padre deben existir, y un evento no puede quedar dentro de sí mismo.

No se aceptan cambios a `timeline.custom.ts`. En los eventos que tienen una entrada ahí, sus bloques se siguen dibujando igual.

## 4. Cambios en el árbol

### 4.1 Referencias (va primero)

Una referencia ubica un elemento sin usar su número y sin agregar nada a `recursos/posturas-creencias.md`.

| Elemento | Referencia |
|---|---|
| Pregunta | Su texto formal y el recorrido desde la raíz |
| Respuesta | La pregunta y la etiqueta de la respuesta |
| Postura | La respuesta que la introduce. La raíz se marca como `raiz` |

El recorrido es la lista de parejas pregunta y respuesta desde la raíz. Si se puede llegar por varios caminos, se usa el que aparece primero en el documento. Los textos se comparan sin mayúsculas ni espacios de más. `unica` indica si el texto de la pregunta aparecía una sola vez cuando se hizo la propuesta.

Para ubicarla en la versión actual:

1. Se buscan las preguntas con ese texto.
2. Si era única y hay exactamente una, es esa, aunque su recorrido haya cambiado.
3. En cualquier otro caso, debe haber exactamente una con el mismo recorrido completo.
4. Si no, la propuesta queda en conflicto. Nunca se elige la más parecida.

La lógica existe en dos lugares: `js/referencias.js`, para mostrar, y `scripts/referencias.py`, para aplicar. Los dos se prueban con los mismos casos, en un archivo JSON compartido. El convertidor ya guarda la línea de cada elemento (`source_line`), que es lo que usa el aplicador para modificar el documento.

### 4.2 Capas

`app.js` arma hoy `Edits.aplicar(datosCanon, editsEstado)`. Pasa a componer en este orden:

1. `datosCanon`, el oficial;
2. las propuestas bajo revisión, solo si el visitante las tiene visibles;
3. el borrador local, siempre al final.

- Los elementos que agrega una propuesta se marcan con `propuesta: <id>`. Los demás cambios no modifican el valor oficial: se registran en `propuestas_sobre[elemento]` para mostrar el antes y el después (RF-10).
- El cuestionario y las búsquedas de coincidencia usan el resultado sin la capa 2 (RF-12).
- Una propuesta que ya no se puede componer se omite sin afectar a las demás.
- El borrador guarda hoy los números de los elementos. Como cada aprobación puede recorrerlos, se guarda también la referencia de cada uno y se vuelve a ubicar al abrir la página. Lo que no se pueda ubicar se muestra en una lista, sin perderlo.
- El borrador se construye sobre el contenido oficial. No se puede colgar algo de un elemento que todavía es una propuesta.

### 4.3 Interfaz

| Archivo | Cambio |
|---|---|
| `js/propuestas.js` (nuevo) | Cliente del servicio, propuestas propias (`arbol-posturas/propuestas/v1`) y sesión |
| `js/panel-propuestas.js`, `css/propuestas.css` (nuevos) | Formulario de envío, «Mis propuestas» y panel de revisión |
| `js/edit-mode.js` | Botón «Enviar propuesta» cuando hay borrador |
| `js/renderer.js` | Clase `en-revision`: borde discontinuo, etiqueta «Bajo revisión» y autor. Es distinta de la clase `borrador` |
| `js/i18n.js` | Textos en español e inglés |

- Al enviar, el borrador se vacía y su contenido pasa a «Mis propuestas», que se sigue viendo en ese navegador.
- Al abrir una propuesta, el maintainer ve la lista de cambios; cada uno centra su elemento en el árbol.
- «Editar propuesta» la carga en el modo Edición, en un espacio separado del borrador propio del maintainer. Al guardar se vuelve a calcular con `Edits.aPropuesta` y se envía como versión editada.
- Con `file://` no se consulta el servicio ni se ofrece enviar (RNF-2).
- La consulta se hace después de pintar el árbol y se abandona a los 4 s (RNF-1).
- Todo texto de una propuesta pasa por el mismo escape que los textos editados. Antes de activar la capa pública se revisa cada uso de `innerHTML` en `renderer.js`, `app.js`, `edit-mode.js` y `markdown.js`.

## 5. Cambios en la línea del tiempo

### 5.1 Contenido en archivos

- Cada evento y era pasa a `contenido/eventos/<id>.yaml`, con los mismos campos de `TimelineItemData`. El texto largo va como bloque y se edita sin escapes.
- `scripts/contenido.mts` valida los archivos y genera `src/app/data/timeline.data.ts`, que deja de editarse a mano y se genera antes de `start`, `build` e `i18n`. Los componentes no cambian de dónde importan.
- La migración se comprueba comparando todos los campos de todos los eventos antes y después.
- Las instrucciones de edición del README y del encabezado actual pasan a `contenido/LEEME.md`.
- `scripts/eventos_timeline.py`, de este repositorio, lee hoy `timeline.data.ts` directamente. Pasa a leer los YAML; si no, el árbol perdería las tarjetas de eventos. Los dos cambios se publican coordinados.

### 5.2 Capas y edición

`TimelineDataService` calcula todo una vez, en el constructor. Se separa la construcción del árbol de eventos en una función pura, `construirLinea(items)`, y el servicio expone el resultado como señal, para recalcular al cambiar las capas. Se compone en el mismo orden de 4.2. Las guías y el recorrido se calculan solo con el contenido oficial.

| Archivo | Cambio |
|---|---|
| `services/propuestas.service.ts` (nuevo) | Cliente, borradores en `localStorage`, propias y sesión |
| `components/propuestas/` (nuevo) | Formulario de evento (nuevo o existente), envío, «Mis propuestas» y panel de revisión con edición |
| `components/nodes/cover.component.ts` | Botón «Proponer un cambio», etiqueta «Bajo revisión», autor y comparación |
| `engine/painter.ts`, `engine/scene.ts` | Trazo discontinuo para los eventos propuestos; recalcular la escena |
| `i18n/ui-strings.ts` | Textos en español e inglés |

### 5.3 Texto con formato

Hoy la descripción completa se inserta con `bypassSecurityTrustHtml` y, en `stage.component.ts`, con `innerHTML` directo. Para todo lo que venga de una propuesta o de un borrador:

- el formulario ofrece negritas, cursivas, listas, enlaces, imágenes y la marca de dato dudoso;
- se admite solo lo que ya usan los eventos: `p`, `br`, `strong`, `em`, `i`, `li`, `ul.modal-list`, `mark.dudoso`, `a.inline-link` e `img.modal-inline-img` (con `img-large`);
- un enlace lleva a `https` o a otro evento (`#id` con `data-event`), y `data-preview` se trata siempre como texto;
- una función única limpia el texto en todos los puntos donde se inserta;
- las imágenes se aceptan solo con dirección `https`.

Al aplicar se limpia otra vez con la misma lista. Los eventos oficiales no pasan por este filtro.

Una prueba pasa la descripción de todos los eventos oficiales por el formulario y el filtro, sin cambios, y comprueba que salga idéntica (RF-20). Si un evento futuro usa algo fuera de la lista, la prueba falla y avisa.

## 6. Aplicar lo aprobado

Flujo `aplicar-propuesta.yml` en cada repositorio. Se inicia con `workflow_dispatch` y recibe solo el identificador, que se pasa por variable de entorno y se valida antes de usarse.

1. `concurrency: aplicar-propuesta`, sin cancelar, para que corra una a la vez. GitHub conserva solo una ejecución en espera por grupo, así que cada corrida procesa **todas** las propuestas aprobadas de su sitio, en orden, y no solo la que la inició.
2. Lee la propuesta por la ruta interna.
3. Ubica cada referencia en el archivo actual y compara cada `antes`. Si algo no se encuentra o difiere, informa `conflicto` y no escribe nada.
4. Aplica todos los cambios en memoria y escribe al final (RF-15).
5. Regenera y prueba.
6. Hace un commit por propuesta en `main`, con el nombre del autor en el mensaje. Si `main` avanzó, repite desde el paso 3, hasta tres veces.
7. Inicia la publicación con `workflow_dispatch`. Es necesario: un push hecho con el token propio del flujo [no inicia otros flujos](https://docs.github.com/en/actions/concepts/security/github_token), pero `workflow_dispatch` sí.
8. Informa `aplicada` con el commit, o `error`.

| | Árbol | Línea del tiempo |
|---|---|---|
| Aplicador | `scripts/aplicar_propuesta.py` | `scripts/aplicar-propuesta.mts` |
| Qué modifica | Solo las líneas afectadas de `posturas-creencias.md`, ubicadas por su referencia (4.1). No usa `aMarkdown`, que no conserva comentarios ni ligas a eventos | El archivo del evento: lo agrega o cambia los campos propuestos |
| Regenera | `convertir_posturas_creencias.py`, que ya es Python | `contenido.mts` e `i18n` en modo reporte |
| Prueba | `prueba-modelo.js`, `prueba-creencias.js`, `prueba_comentarios_arbol.py` y que la conversión no agregue advertencias | Validación de contenido y compilación |
| Publica | `deploy-pages.yml` | El flujo de publicación existente |

El árbol guarda en el repositorio sus datos generados, así que van en el mismo commit. El análisis profundo no se regenera, porque las propuestas no tocan documentos.

Si el flujo no informa nada en 30 minutos, el servicio marca la propuesta con error para poder reintentarla. Reintentar es seguro: si el commit ya existe, se informa `aplicada` sin repetirlo. El mensaje incluye el identificador de la propuesta para reconocerlo.

Deshacer es revertir ese commit y regenerar.

## 7. Despliegue y respaldo

- `desplegar-servicio.yml` corre al cambiar `servicio-propuestas/` en `main`: pruebas, migraciones de D1 y despliegue con la [acción oficial de Cloudflare](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/).
- Las migraciones solo agregan; así, la versión anterior del servicio sigue funcionando durante el cambio.
- Una tarea programada diaria escribe las propuestas y la bitácora en R2, como JSON por líneas. Se conservan 30 copias.
- La copia no puede guardarse como artefacto de GitHub Actions: los repositorios son públicos y expondría propuestas privadas.

## 8. Orden de construcción

Cada etapa se puede publicar sola.

1. Referencias del árbol, con sus pruebas.
2. Contenido de la línea del tiempo en archivos, junto con el ajuste de `eventos_timeline.py`.
3. Servicio con envío, sesión y revisión; enviar y revisar en el árbol.
4. Capa pública «Bajo revisión» en el árbol.
5. Aplicación automática en el árbol.
6. Línea del tiempo: formulario para eventos nuevos y existentes, envío, capa pública y aplicación automática.

## 9. Pruebas

| Qué | Cómo |
|---|---|
| Estados y permisos | Tabla completa de transiciones por actor, con el almacén en memoria |
| Referencias | Las de todos los elementos actuales se resuelven a sí mismas; insertar antes no las afecta; renombrar la pregunta da conflicto; los textos repetidos se distinguen; JavaScript y Python dan lo mismo |
| Edición del maintainer | Se aplica la versión editada, se conserva la original y no se aprueba una revisión vieja |
| Aplicador del árbol | Por cada operación: el documento cambia solo en las líneas esperadas y, al convertirlo, da lo mismo que la vista previa del navegador |
| Conflictos | Dos propuestas sobre el mismo campo, sobre campos distintos y sobre una rama eliminada |
| Seguridad | Textos con código en cada campo, en las dos vistas; rutas de maintainer sin sesión |
| Sitios sin servicio | Servicio apagado, lento y con respuesta inválida; `file://` |

## 10. Reglas del repositorio por ajustar

`arbol-web/CLAUDE.md` define un solo tipo de documento, la especificación. Falta agregar la separación usada aquí: requerimiento en el issue, y `analisis.md` y `diseno.md` en una carpeta de `specs/`.
