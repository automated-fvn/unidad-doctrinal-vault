# Análisis: propuestas de cambios al contenido

Analiza el requerimiento del issue #22: qué debe cumplir la solución, qué opciones había y por qué se eligió cada una. El requerimiento está en el issue; cómo se construye está en `diseno.md`.

## 1. Situación actual

| | Árbol de posturas | Línea del tiempo |
|---|---|---|
| Editar en la página | Sí, con el modo Edición | No existe |
| Dónde quedan los cambios | En el navegador de quien los hizo | No aplica |
| Cómo llegan al maintainer | Se descarga un archivo y se manda a mano | No hay forma |
| Identidad de cada elemento | Un número según su orden, que cambia al insertar algo antes; el texto de la pregunta y el recorrido hasta ella sí la distinguen | Un identificador fijo por evento |
| Contenido oficial | Un documento de texto, del que se generan los datos | Dentro del código del sitio |
| Regenerar y publicar | Se regenera en la PC del maintainer; se publica al llegar a la rama principal | Se publica a mano o con una etiqueta |

Los dos sitios son estáticos. No existe ningún lugar compartido donde guardar lo que envía un visitante ni forma de saber quién es el maintainer. Eso es lo que falta en la arquitectura; las pantallas son la parte menor.

## 2. Conceptos

- **Contenido oficial:** lo aprobado y publicado.
- **Borrador:** cambios de una persona que todavía no envía. Solo existen en su navegador.
- **Propuesta:** conjunto de cambios que una persona envía junto, sobre un solo sitio. Se revisa y se resuelve completa.
- **Maintainer:** quien puede publicar, aprobar y rechazar. Hoy es una persona.

### Estados de una propuesta

| Estado | Quién la ve | Qué puede pasar después |
|---|---|---|
| Enviada | Quien la envió y el maintainer | Editarla, publicarla, aprobarla, rechazarla o que su autor la retire |
| Bajo revisión | Todos, marcada | Editarla, aprobarla, rechazarla, ocultarla de nuevo o que su autor la retire |
| Aprobada, aplicándose | Igual que antes de aprobarla | Queda aplicada, en conflicto o con error |
| Aplicada | Todos, ya como contenido oficial | Fin |
| En conflicto | Quien la envió y el maintainer | Volver a revisarla o rechazarla |
| Rechazada o retirada | Quien la envió y el maintainer | Fin |

Si aplicar una propuesta falla por un problema técnico, se conserva como aprobada con error y se puede reintentar.

## 3. Requisitos verificables

Traducen el issue #22 a comportamientos que se pueden comprobar.

### Proponer

- **RF-1.** El árbol debe permitir enviar el borrador del modo Edición como propuesta, sin descargar nada.
- **RF-2.** La línea del tiempo debe permitir proponer eventos nuevos y cambios a los datos de los existentes: año, título, categorías, resumen, descripción, imagen y evento que lo contiene. Todo se dibuja con el formato estándar.
- **RF-3.** Los cambios deben verse de inmediato en la vista de quien los hace, antes de enviarlos.
- **RF-4.** Enviar no debe requerir cuenta. El nombre es opcional y el formulario debe avisar que será público si la propuesta se publica.
- **RF-5.** Quien envía debe poder consultar, desde el mismo navegador, el estado de sus propuestas y retirar las que no se han resuelto.

### Revisar

- **RF-6.** Solo un maintainer con sesión iniciada debe poder ver las propuestas no publicadas y publicar, ocultar, aprobar o rechazar.
- **RF-21.** Con la sesión iniciada, la página debe indicar cuántas propuestas están sin revisar.
- **RF-7.** El maintainer debe ver la propuesta sobre la misma vista del sitio, con lo anterior y lo propuesto de cada cambio.
- **RF-8.** El maintainer debe poder acompañar un rechazo con un motivo, visible para quien envió la propuesta.
- **RF-18.** El maintainer debe poder editar una propuesta enviada o bajo revisión antes de aprobarla. Lo que se publica y se aplica es la versión editada.
- **RF-19.** Al editar una propuesta se debe conservar la versión original y el crédito de su autor, e indicar que el maintainer la ajustó.

### Mostrar lo que está bajo revisión

- **RF-9.** Toda propuesta publicada debe verse marcada como «Bajo revisión», con el nombre de su autor o «Anónimo», y distinguirse sin depender solo del color.
- **RF-20.** Al proponer un cambio a la descripción de un evento, el formato de lo que no se tocó debe conservarse.
- **RF-10.** Un cambio propuesto a un elemento existente no debe ocultar el texto oficial.
- **RF-11.** Cada visitante debe poder ocultar y volver a mostrar las propuestas.
- **RF-12.** Las propuestas no deben contar como contenido oficial en el cuestionario, el recorrido ni las guías.

### Aplicar

- **RF-13.** Aprobar debe aplicar el cambio al contenido oficial, regenerar lo necesario y publicar el sitio, sin ningún paso manual.
- **RF-14.** Si el contenido oficial que se quería cambiar ya es distinto del que tenía quien propuso, la propuesta no debe aplicarse y debe quedar en conflicto, indicando qué cambió.
- **RF-15.** Una propuesta debe aplicarse completa o no aplicarse.
- **RF-16.** Aplicar una propuesta no debe alterar nada que la propuesta no mencione.
- **RF-17.** Cada propuesta aplicada debe quedar en el historial, con su autor, y poder deshacerse.

### No funcionales

- **RNF-1.** Si el servicio de propuestas no responde, los dos sitios deben abrir con el contenido oficial, sin errores visibles ni esperas.
- **RNF-2.** El árbol debe seguir abriendo sin conexión con doble clic. Ahí no se ofrece enviar.
- **RNF-3.** Ningún texto enviado por un visitante debe poder ejecutar código en la página de otra persona, incluido el maintainer.
- **RNF-4.** El envío debe estar protegido contra bots y limitado por persona.
- **RNF-5.** Ningún permiso de escritura sobre el contenido debe estar al alcance del navegador.
- **RNF-6.** Una propuesta pendiente nunca debe aplicarse ni mostrarse sobre un elemento distinto del que eligió su autor, aunque el árbol haya cambiado. Si no se puede ubicar con certeza, queda en conflicto.
- **RNF-7.** Las propuestas deben poder exportarse completas en un formato común.

### Criterios de aceptación

- **(RF-1 a RF-5)** Desde un navegador sin sesión se envía una propuesta en cada sitio; se ve en ese navegador, no se ve en otro y se puede retirar.
- **(RF-6)** Las mismas acciones del maintainer, pedidas al servicio sin sesión o con una sesión vencida, se rechazan.
- **(RF-21)** Al llegar una propuesta, el número aumenta la próxima vez que el maintainer abre la página; al resolverla, disminuye.
- **(RF-7, RF-8)** Con la sesión del maintainer, la propuesta aparece sobre la vista con el antes y el después; al rechazarla con motivo, quien la envió lo lee.
- **(RF-18, RF-19)** El maintainer corrige una propuesta y la aprueba: se aplica la versión corregida, con el crédito del autor, y la original se puede consultar.
- **(RF-9 a RF-12)** Una propuesta publicada aparece marcada y con autor en otro navegador, conserva visible el texto oficial, se puede ocultar y no cambia el cuestionario, el recorrido ni las guías.
- **(RF-13, RF-17)** Al aprobar, el cambio aparece en el sitio publicado sin intervención y queda como un cambio independiente en el historial.
- **(RF-20)** En cada evento actual se cambia una palabra de la descripción: el resultado solo difiere en esa palabra.
- **(RF-14)** Dos propuestas cambian el mismo texto: al aprobar las dos, la segunda queda en conflicto y conserva el texto de la primera.
- **(RF-15)** Una propuesta con un cambio válido y otro en conflicto no aplica ninguno.
- **(RF-16)** Al aplicar un cambio en el árbol, los comentarios, las ligas a eventos y las demás líneas del documento quedan idénticos.
- **(RNF-1, RNF-2)** Con el servicio apagado y también con doble clic, los sitios abren completos.
- **(RNF-3)** Una propuesta con código en cada campo de texto se muestra como texto inofensivo.
- **(RNF-4)** Un envío sin verificación, o por encima del límite, se rechaza.
- **(RNF-5)** Ninguna credencial aparece en lo que descarga el navegador.
- **(RNF-6)** Con una propuesta pendiente se inserta una pregunta antes de la afectada: la propuesta se sigue mostrando y se aplica en su lugar. Si se cambia el texto de la pregunta afectada, queda en conflicto.
- **(RNF-7)** La exportación permite reconstruir todas las propuestas en una base vacía.

## 4. Decisiones y alternativas

### 4.1 Dónde vive el contenido oficial

| Opción | A favor | En contra |
|---|---|---|
| **Archivos actuales (elegida)** | Conserva el historial, la edición en Obsidian y el funcionamiento sin conexión | Lo aprobado tarda en publicarse lo que tarden la regeneración y la publicación, probablemente unos minutos |
| Base de datos | Lo aprobado aparece de inmediato | Los sitios dejarían de funcionar sin ella, y se pierde el flujo actual de edición |

El servicio guarda solo propuestas. Así, una falla suya no afecta el contenido oficial (RNF-1).

### 4.2 Dónde se guardan las propuestas

Una base de datos no es indispensable. Sí lo son un almacenamiento compartido y un servicio que valide quién puede hacer qué.

| Opción | A favor | En contra |
|---|---|---|
| **Base de datos pequeña (elegida)** | Maneja estados, autores y envíos simultáneos sin programarlo a mano | Es una pieza más que cuidar |
| Hoja de Google con un script | Ya se usa Google para el cuestionario; se ve sin construir nada | Más lenta y frágil: una edición manual puede dañar una propuesta |
| Archivos en un repositorio privado | Historial incluido | Un commit por cada envío y cambio de estado; choques entre envíos simultáneos |

### 4.3 Dónde corre el servicio

| Opción | A favor | En contra |
|---|---|---|
| **Cloudflare (elegida)** | Sin servidor que mantener; plan gratuito con base de datos; despliegue desde GitHub Actions | Dependencia del proveedor y límites del plan gratuito |
| Servidor propio en UNRAID | Control total; ya ejecuta bases de datos en contenedores | Hoy es inestable y sin fecha de solución; habría que cuidar respaldos, actualizaciones y seguridad de un servicio abierto a internet |

Límites del plan gratuito, consultados en diciembre de 2026: [100,000 solicitudes por día](https://developers.cloudflare.com/workers/platform/pricing/), [10 ms de procesador por solicitud](https://developers.cloudflare.com/workers/platform/limits) y [500 MB por base, con 7 días de recuperación](https://developers.cloudflare.com/d1/platform/limits). Al llegar al límite diario de la base, [las consultas fallan hasta la medianoche UTC](https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/), sin perder datos.

Tres condiciones mantienen abierta la mudanza a UNRAID:

1. Los sitios hablan solo con el servicio, nunca con la base, y su dirección se cambia en un solo lugar.
2. La lógica de propuestas queda separada de lo específico de Cloudflare.
3. Hay una copia periódica de las propuestas en un formato común.

### 4.4 Cómo se identifica quien propone

| Opción | A favor | En contra |
|---|---|---|
| **Sin cuenta, nombre opcional (elegida)** | Es lo más fácil para quien propone | El nombre no está verificado; hay que frenar el spam |
| Solo personas invitadas | Autoría confiable | Hay que administrar accesos |
| Cuenta de GitHub | Casi no hay que construir nada | Deja fuera a la mayoría de los visitantes |

El riesgo es bajo porque nada se muestra a otros sin que el maintainer lo publique.

### 4.5 Cómo entra el maintainer

Se elige iniciar sesión con GitHub y una lista de cuentas autorizadas. El maintainer ya tiene esa cuenta, no se guardan contraseñas y agregar a otra persona es agregarla a la lista. Una contraseña propia obligaría a manejar su resguardo y recuperación. Solo el maintainer pasa por GitHub; quien propone nunca lo ve.

### 4.6 Qué se guarda de cada propuesta

| Opción | A favor | En contra |
|---|---|---|
| **Lista de cambios con el valor anterior (elegida)** | Se aprueba una sin pisar las demás, se detectan conflictos y se muestra el antes y el después | Hay que ubicar cada elemento en la versión actual (4.7) |
| Copia completa del contenido | Es lo que hoy se descarga del árbol | Aprobar una propuesta vieja borraría todo lo que cambió después |

Además, la exportación actual del árbol no conserva los comentarios ni las ligas a eventos del documento, así que no sirve para aplicar cambios (RF-16). Se modifica solo la parte afectada.

### 4.7 Cómo se ubica un elemento del árbol

Los números del árbol (`P12`, `Q4`) dependen del orden: al insertar una pregunta, las siguientes se recorren. Una propuesta que guardara solo el número podría aplicarse a otro elemento.

| Opción | A favor | En contra |
|---|---|---|
| **Por el texto de la pregunta y el recorrido hasta ella (elegida)** | El documento no cambia; funciona también con las posturas sin nombre | Si alguien cambia el texto de esa pregunta, la propuesta queda en conflicto y se revisa a mano |
| Una marca permanente en cada línea del documento | Resiste los cambios de texto | Agrega una marca a cada línea de un documento que se edita a mano |
| Tabla de identificadores en otro archivo | El documento no cambia | Se desincroniza al editar a mano |

Se revisó con los datos actuales. De las 69 preguntas, solo dos textos aparecen más de una vez, y se distinguen por su recorrido. Ninguna pregunta tiene dos respuestas iguales, así que «pregunta y respuesta» señala una sola postura, tenga nombre o no.

### 4.8 Contenido de la línea del tiempo

Los eventos pasan del código a archivos de datos, uno por evento. Modificar código de forma automática es frágil; con un archivo por evento, cada propuesta toca solo el suyo. Un solo archivo de datos también serviría, pero juntaría en el mismo lugar cambios que no tienen relación.

Se pueden proponer eventos nuevos y cambios a los existentes, porque los dos usan los mismos datos y la misma presentación estándar. El formato de las descripciones actuales se revisó y es un conjunto pequeño y repetido: negritas, cursivas, listas, enlaces, imágenes y la marca de dato dudoso. El formulario puede soportarlo completo.

Siete eventos tienen además una presentación personalizada (gráficas, tablas o videos), que se guarda aparte. Se pueden proponer cambios a sus datos, pero no a esa presentación, que se hace a la medida.

### 4.9 Quién aplica lo aprobado

| Opción | A favor | En contra |
|---|---|---|
| **Un proceso en GitHub Actions (elegida)** | Ya publica los sitios; reutiliza la regeneración y las pruebas; el servicio no necesita permiso para escribir contenido | Tarda más que un cambio directo |
| El propio servicio | Más directo | No cabe en su límite de procesador y necesitaría permiso de escritura |
| La PC del maintainer | Es lo que se hace hoy | Requiere un paso manual y la PC encendida |

## 5. Alcance

Incluye las propuestas de contenido en español: cambios al árbol, y eventos nuevos y cambios a los existentes en la línea del tiempo.

No incluye:

- Propuestas sobre los documentos de análisis: su fuente es Google Drive y cada sincronización los reemplaza.
- Ligas a documentos y a eventos en el árbol. El modo Edición tampoco las edita.
- Eliminar eventos de la línea del tiempo.
- Crear o cambiar presentaciones personalizadas (gráficas, tablas, videos, mapas o pasos).
- Las eras, categorías, guías y recorrido de la línea del tiempo.
- Traducciones. Al aprobar un cambio, el árbol se traduce como hoy; en la línea del tiempo, la traducción queda señalada como faltante o desactualizada.
- Avisos por correo o por cualquier medio fuera de la página.
- Comentarios, votos o discusión sobre una propuesta.
- Aprobar solo una parte de una propuesta. El maintainer puede quitar esa parte al editarla.

## 6. Riesgos

| Riesgo | Respuesta |
|---|---|
| Spam o ataque que agote el límite diario | Verificación contra bots, límite por persona y respuestas en caché para lo público |
| Código malicioso en una propuesta | Se limpia al mostrar y otra vez al aplicar; nada se inserta sin filtrar |
| Robo de la credencial del servicio | Solo puede iniciar procesos ya definidos; no puede escribir contenido directamente |
| Un cambio aprobado rompe el sitio | Las pruebas corren antes de guardar; si fallan, no se aplica nada |
| Dos aprobaciones seguidas | Se aplican una por una |
| Pérdida de propuestas | Copia periódica fuera de la base |

## 7. Pendientes por confirmar

1. **Dominio.** Usar una dirección propia para el servicio requiere que [el dominio esté administrado en Cloudflare](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/). No se ha confirmado si `whiteweb.mx` lo está. Si no, se empieza con la dirección que da Cloudflare; el diseño funciona con ambas.
2. **Copia periódica.** Se propone guardarla en el almacenamiento de archivos de Cloudflare. Falta confirmar si activarlo pide un método de pago.
