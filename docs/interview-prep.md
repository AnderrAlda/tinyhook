# Preparación de entrevista — Fase 0

Preguntas sobre las decisiones de arquitectura de tinyhook, con la respuesta que
funciona y el material extra por si aprietan.

Formato de cada una: **respuesta corta** (lo que dices en 30 segundos) y **si
aprietan** (lo que sacas si te piden más).

---

## Regla general: cómo se responde bajo presión

Cuando un entrevistador señala el punto débil de una decisión tuya, casi nunca te
está corrigiendo: está comprobando si conocías ese punto débil antes de que él lo
dijera.

Hay tres respuestas posibles y solo una es buena:

| Respuesta | Qué transmite |
|---|---|
| Cambiar de decisión | "No sé por qué elegí esto." Es la peor. |
| Negar el problema | "No he pensado en las consecuencias." |
| Reconocer el coste y explicar cómo lo contengo | "Lo elegí a sabiendas." |

La estructura que funciona siempre:

> "Sí, es un compromiso conocido, se llama X. Lo acepté porque la alternativa
> tenía este otro coste, que me parecía peor por este motivo. Y no lo dejé
> suelto: lo contengo con A y con B. Si cambiara la condición C, lo replantearía."

Reconocer un coste **no debilita** tu posición: es lo que demuestra que la
decisión fue tuya.

---

## 1. ¿Por qué Go y no todo en Laravel, si ya tiene colas y Horizon?

**Respuesta corta:**

Porque el trabajo de este servicio es esperar. Una entrega es casi toda espera de
red: DNS, TLS y un servidor ajeno que tarda lo que quiere.

En PHP-FPM el modelo es un proceso por petición. Cuando ese proceso hace el POST y
se queda esperando treinta segundos, está reservado sin hacer nada, y no puede
atender a nadie más. Con un pool de veinte workers, veinte suscriptores lentos lo
agotan entero — y ese pool es **el mismo que sirve el panel y la API**, así que los
clientes rápidos dejan de poder entrar por culpa de los lentos.

En Go una goroutine no es un hilo del sistema: son unos pocos KB, y el runtime las
multiplexa sobre un puñado de hilos reales. Cuando una se bloquea esperando red, el
runtime aparca la goroutine y pone otra en ese hilo. El hilo nunca duerme.

No es que Go sea más rápido calculando. Es que **en Go esperar no cuesta casi
nada**, y en PHP-FPM esperar consume el recurso escaso.

**Si aprietan — "¿no es sobreingeniería?":**

A escala pequeña, sí lo sería. Con cien webhooks al día y suscriptores que
responden rápido, Horizon sobra y meter un segundo lenguaje solo añade una pieza
que mantener.

Compensa cuando se cumple alguna de estas: el número de entregas simultáneas puede
superar el pool de workers; hay suscriptores lentos o caídos con regularidad (que
es lo normal a partir de unos cientos de destinos); o no quieres que las entregas
compartan pool con el tráfico web, porque un pico de webhooks no debería tumbar el
panel.

**Si aprietan — "existen Swoole, ReactPHP y Octane":**

Es cierto y son buenas soluciones. Pero te sacan del PHP estándar: buena parte del
ecosistema de librerías sigue siendo bloqueante y hay que ir con cuidado con qué
usas dentro. En Go la concurrencia no es una extensión, es el modelo de la
librería estándar y de todo lo que hay alrededor.

**Números para cerrar:** 20 workers × ~40 MB ≈ 800 MB para 20 entregas
simultáneas. 10.000 goroutines × ~4 KB ≈ 40 MB para diez mil.

---

## 2. Go lee directamente la base de datos de Laravel. Eso es un antipatrón.

**Respuesta corta:**

Sí, es una base de datos compartida entre dos servicios, y lo hice a sabiendas.

La alternativa era que Go pidiera los datos a la API de Laravel, y eso pone a
Laravel en el camino crítico de cada entrega: si Laravel se cae o se satura, el
motor deja de entregar aunque esté perfectamente vivo. Habría acoplado la
disponibilidad de la pieza fiable a la de la pieza frágil, que es justo lo que el
diseño quería evitar.

El coste que acepto es el acoplamiento por esquema: dos lenguajes leyendo las
mismas tablas, y el compilador de Go no me protege porque la consulta SQL es un
string — renombras una columna, Go compila igual y falla en producción.

No lo dejé suelto. Lo contengo con tres cosas: Laravel es el único dueño del
esquema y Go no migra nunca; Go toca un subconjunto acotado de tablas, no el
modelo entero; y hay tests de integración de Go contra una base de datos real con
las migraciones aplicadas, que revientan en CI si el esquema cambia bajo sus pies.

**Si aprietan — "¿cuándo lo cambiarías?":**

Si el motor pasara a mantenerlo otro equipo, o si hubiera que escalarlo o
desplegarlo con un ciclo independiente. Ahí el coste de coordinación superaría al
beneficio y evolucionaría a una API interna o a un flujo de eventos. Con un solo
desarrollador y despliegue conjunto, ese coste todavía no existe.

---

## 3. Laravel devuelve `202 Accepted`. ¿Qué promete y qué no?

**Respuesta corta:**

`200 OK` diría "hecho, aquí tienes el resultado". `202 Accepted` dice "he aceptado
tu petición y me hago cargo, pero el trabajo aún no está hecho y no puedo decirte
si saldrá bien".

Lo que **sí** prometo en ese instante: el mensaje está persistido de forma duradera
en MySQL, con su transacción confirmada; tinyhook se hace responsable de intentar
entregarlo según su política de reintentos; y devuelvo un identificador con el que
consultar el estado después.

Lo que **no** prometo: que se haya entregado, que se vaya a entregar, ni cuándo. El
suscriptor puede estar caído, puede agotar los reintentos y acabar en la cola de
mensajes muertos.

**Si aprietan — "¿por qué no 201 Created?":**

Es defendible, porque técnicamente se ha creado un recurso `message`. Pero `201`
pone el foco en el recurso creado, y aquí lo importante que hay que comunicar es
que **el trabajo de verdad ocurre después y de forma asíncrona**. `202` transmite
eso; `201` invita a pensar que ya está todo hecho.

**Por qué importa el matiz:** ese código es un contrato. Si devuelves `200`, la
plataforma puede razonablemente asumir entrega confirmada y no molestarse en
consultar el estado. Devolver `202` te obliga a ofrecer una forma de consultarlo
después — y eso es justo lo que hace el panel.

---

## 4. Mandas IDs por la cola: eso son cientos de miles de consultas de más al día.

**Respuesta corta:**

Los números no dan esa lectura. Un `SELECT` por clave primaria indexada tarda menos
de un milisegundo, y una instancia de MySQL modesta hace decenas de miles por
segundo.

La operación que envuelve a esa consulta es un POST HTTPS a un servidor ajeno:
resolución DNS, handshake TCP, handshake TLS y la respuesta del otro extremo. Entre
cincuenta y varios cientos de milisegundos, con timeout en treinta segundos.

La consulta es del orden del uno por ciento del coste de la operación. Optimizarla
es optimizar el ruido.

Además la conexión a MySQL ya la tengo abierta y la voy a usar igualmente, porque
después de cada intento escribo el resultado en `delivery_attempts`.

**Si aprietan — "aun así, ¿qué compras con ese 1%?":**

Corrección. Leo la URL y el secreto en el momento de entregar, no cuando el mensaje
se encoló, que pueden ser horas antes si va por el tercer reintento.

El caso que lo cierra es la **rotación de secretos**: si a un cliente se le filtra
su secreto y lo rota desde el panel, no quiero seguir firmando con el viejo porque
lo tenía copiado en la cola. Lo mismo con un endpoint desactivado: si lo
deshabilitan, quiero que surta efecto inmediato, no que sigan llegando entregas de
mensajes encolados antes.

**Si aprietan — "¿y si algún día sí molestara?":**

Una caché en memoria en el proceso de Go con un TTL corto para la configuración del
endpoint. Pero no antes de medirlo: sería añadir invalidación de caché —y sus
bugs— para arreglar un coste que ahora mismo es ruido.

---

## 5. Redis sin persistencia. Sale a producción mañana: ¿le pones volumen?

**Respuesta corta:**

Sí, en producción se lo pongo. Es prácticamente gratis y evita reprocesar la cola
entera después de cada reinicio.

Pero lo importante es que **eso no cambia la garantía del sistema, y mi diseño no
depende de ello**. La persistencia de Redis reduce la frecuencia con la que el
barredor tiene que actuar; no elimina la necesidad de que exista.

El motivo es que el agujero no está en Redis, está en que son dos escrituras en dos
sistemas: el `INSERT` en MySQL y el `LPUSH` en Redis no son atómicas. Si el proceso
muere entre las dos, el mensaje se queda huérfano con volumen y sin él.

En desarrollo no lo pongo porque un reinicio limpio es cómodo y allí la pérdida no
tiene consecuencias.

**La respuesta de fondo:** si mi corrección dependiera de que Redis persista, el
diseño sería frágil. Que sea indiferente es la señal de que la garantía está en el
sitio correcto.

---

## 6. Redis se reinicia y la cola se vacía. ¿Qué pasa?

**Respuesta corta:**

Sigo el mensaje 8421. Estaba en dos sitios: como fila en MySQL con estado
`pending`, y como ID en la lista de Redis. Redis se reinicia y la lista queda
vacía.

Go sigue bloqueado en `BRPOP`, esperando un ID que ya no va a aparecer, porque
Laravel hizo su `LPUSH` hace rato y no tiene forma de saber que se perdió. El
mensaje se queda `pending` en MySQL indefinidamente.

Y lo peor no es la pérdida: es que **nadie da un error**. Laravel ya devolvió
`202`, Go no falla —está esperando tan tranquilo—, MySQL tiene su fila. Ni un log
rojo ni una alerta. El suscriptor simplemente no recibe su webhook, y te enteras
tres semanas después cuando un cliente pregunta por un pago. Es un fallo
silencioso, que en un sistema de entrega es la peor categoría que hay.

**La causa raíz** es el problema de la escritura dual: dos escrituras en dos
sistemas distintos sin ninguna transacción que las abarque.

**La solución** es un outbox transaccional. La tabla `messages` con estado
`pending` es el registro real del trabajo pendiente, y se escribe en la misma
transacción que el resto del cambio, así que sí es atómica. Redis pasa a ser solo
un acelerador: existe para que Go se entere en milisegundos en vez de esperar al
siguiente barrido. Y un proceso en Go barre MySQL periódicamente buscando mensajes
`pending` sin intento reciente y los reencola.

Con eso, perder Redis entero deja de ser una pérdida de datos y pasa a ser un
retraso de treinta segundos.

**El principio general:** si perder la cola te hace perder trabajo, la cola era tu
fuente de la verdad — y no debería serlo.

---

---

# Fase 1 — Modelo de datos

## 1. ¿Por qué `messages`, `deliveries` y `delivery_attempts` son tres tablas?

**Respuesta corta:**

Porque responden a tres preguntas distintas y hay una cardinalidad diferente en
cada salto.

`messages` es el hecho ocurrido: el cobro de 40 € del pedido A-9912. Uno.

`deliveries` es el trabajo pendiente hacia un destino concreto. Un mensaje va a
todos los endpoints suscritos a ese tipo de evento, y cada uno tiene su propia
vida: uno entrega a la primera, otro está caído y va por el tercer reintento, otro
devolvió 404 y se ha dado por perdido. Por eso **el estado no puede estar en
`messages`**: no hay un solo valor que poner. El estado pertenece a la pareja
mensaje–destino.

`delivery_attempts` es qué pasó cada vez que llamamos a la puerta. Se inserta y no
se modifica: es un registro de auditoría, y es lo que el cliente ve en el panel
cuando quiere saber qué respondió su servidor.

La regla de fondo: una columna guarda un valor. En cuanto necesitas guardar varios
de algo, hace falta otra tabla.

**Si aprietan — "ponme números":**

Un mensaje a tres endpoints, uno de ellos entregado tras cuatro fallos: 1 fila en
`messages`, 3 en `deliveries`, 7 en `delivery_attempts`.

**Si aprietan — "¿y si lo metieras todo en `deliveries`?":**

Tendría que sobrescribir la respuesta anterior en cada reintento, y perdería justo
lo que hace útil al panel: qué respondió el servidor la primera vez, y la segunda,
y la tercera. Un sistema de entrega sin historial de intentos no se puede depurar.

**Dato extra:** `deliveries` es además el outbox transaccional. Sus filas en
`pending` son el registro real del trabajo pendiente, y es lo que barre el proceso
de reconciliación cuando Redis pierde la cola.

---

## 2. ¿Por qué la API key va hasheada y el secret del endpoint cifrado?

**Respuesta corta:**

Porque con una solo necesito comparar y con el otro necesito operar.

Un hash es de una sola dirección: destruye información. Sirve para comprobar que
alguien conoce un valor, no para recuperarlo. Con la API key me basta: llega en la
cabecera, la hasheo y comparo con lo guardado. Nunca necesito saber cuál era, y si
me roban la base de datos se llevan huellas inservibles.

El secret del endpoint es distinto porque entra como ingrediente en un cálculo:
`firma = HMAC(secret, payload)`. Si guardara solo su hash, firmaría con un valor
distinto del que tiene el suscriptor y ninguna firma cuadraría jamás. Necesito el
valor original, así que tiene que ser recuperable: cifrado, no hash.

**La regla:** ¿solo necesito comprobar que alguien lo conoce? Hash. ¿Necesito usar
el valor para hacer algo? Cifrado.

**Si aprietan — "¿por qué no en texto plano, si tienes que leerlo igual?":**

Porque un volcado robado de la base de datos permitiría **falsificar webhooks
firmados** contra todos mis clientes, y los recibirían como legítimos. Cifrado, el
atacante necesita además la `APP_KEY`, que vive en el `.env` y no en la base de
datos. Son dos sistemas distintos que hay que comprometer, no uno.

---

## 3. ¿Por qué `event_types` es una tabla y no un `varchar` en `messages`?

**Respuesta corta:**

Por dos motivos, y el segundo es el importante.

Validación: con texto libre, un `payment.confimed` con una errata se acepta sin
protestar y no lo recibe nadie. Otro fallo silencioso. Con catálogo, la API
devuelve 422 al instante.

Y sobre todo porque **la suscripción se hace al tipo**. Una tienda dice una sola
vez "avísame de los reembolsos" y eso vale para todos los reembolsos futuros,
incluidos los que aún no han ocurrido — que son precisamente los que le interesan.
Para que `subscriptions` pueda apuntar a algo, ese algo tiene que ser una fila con
identidad propia.

`event_types` es la bisagra entre qué ha pasado y a quién le importa. Sin ella no
hay forma de responder a la pregunta "¿a quién se lo cuento?".

**Si aprietan — "diferencia entre tipo y evento":**

La carta de un restaurante y las comandas. `event_types` tiene tres filas estables
que describen qué puede pasar; `messages` tiene miles de filas al día, una por cada
vez que ha pasado algo. Dos mensajes pueden ser del mismo tipo y ser sucesos
completamente distintos.

---

## 4. ¿Por qué `subscriptions` es una tabla y no una columna?

**Respuesta corta:**

Porque la relación va en las dos direcciones: un endpoint quiere varios tipos de
evento, y un tipo de evento interesa a varios endpoints. Cuando es muchos-a-muchos
no cabe como columna en ninguna de las dos tablas y necesita una tabla pivote.

Lleva además un índice único sobre `(endpoint_id, event_type_id)` para que el motor
impida una suscripción duplicada. Prefiero que la restricción la imponga la base de
datos y no el código de la aplicación: el motor no se olvida y no tiene condiciones
de carrera.

---

## 5. ¿Qué viaja por la cola de Redis?

**Respuesta corta:**

Un `delivery_id`. No el payload, y tampoco el `message_id`.

No el payload porque los datos de entrega son mutables: la URL y el secreto pueden
cambiar mientras el mensaje espera un reintento de dos horas. Leyéndolos de MySQL
en el momento de entregar, un cambio de configuración surte efecto inmediato sobre
el trabajo ya encolado — incluida la rotación de un secreto filtrado o la
desactivación de un endpoint.

Y `delivery_id` en vez de `message_id` porque la unidad de trabajo del motor no es
"el evento", es "entregar este evento a este endpoint concreto". Tres endpoints
suscritos son tres entradas en la cola.

**Si aprietan — "el payload es inmutable, ese sí podrías mandarlo":**

Cierto, y aun así no lo mando. Redis vive en RAM y un payload de varios KB por cien
mil mensajes encolados son cientos de megas guardando algo que ya está en disco.
Además "por la cola solo van referencias" es una regla que se razona sin pensar,
mientras que "van los campos inmutables pero no los mutables" obliga a decidir en
cada campo nuevo, y algún día alguien decidirá mal. Y Go va a abrir MySQL
igualmente para escribir el intento: ahorrarse la lectura no ahorra el viaje.

---

## 6. ¿Por qué `is_active` en vez de borrar el endpoint?

**Respuesta corta:**

Porque `delivery_attempts` y `deliveries` apuntan a él. Borrarlo destruiría el
historial de todo lo que se le entregó, y esto es un sistema de auditoría: el
cliente tiene que poder consultar qué se envió y qué respondió, aunque después haya
dado de baja ese destino.

Además la desactivación es reversible y el borrado no. Los clientes apagan
endpoints temporalmente durante mantenimientos.

**Si aprietan — "¿y el borrado real, nunca?":**

Existe como borrado lógico con retención: se marca, deja de entregarse, y pasado el
periodo de retención se purgan los datos. Pero eso es una política de retención, no
un `DELETE` disparado desde el panel.

---

## 7. Tienes cien millones de filas en `delivery_attempts`. ¿Qué problema tienes?

**Respuesta corta:**

Es la tabla que más crece del sistema — cada mensaje genera al menos una fila por
destino, y los que fallan generan varias. Crece mucho más rápido que `messages`.

Los problemas son de tres tipos: las consultas del panel se degradan si no están
bien indexadas (el índice que importa es por `delivery_id`, que es como se
consultan siempre); `response_body` infla el tamaño en disco, y por eso se guarda
truncado y no entero; y los backups y migraciones sobre esa tabla se vuelven
operaciones largas y arriesgadas.

La respuesta es una política de retención: los intentos detallados tienen valor
durante días o semanas, no para siempre. Se purgan o se archivan pasado ese plazo, y
la tabla se mantiene en un tamaño manejable.

**Si aprietan — "¿particionarías?":**

Por rango de fecha, que es como se consulta y como se purga: eliminar una partición
entera es instantáneo comparado con un `DELETE` de millones de filas. Pero no antes
de medir — es complejidad operativa real, y con una purga sencilla se aguanta
bastante.

---

## Preguntas que aún no sé responder

<!-- Ve añadiendo aquí las que te pillen en las siguientes fases. -->

- Qué códigos HTTP del suscriptor merecen reintento y cuáles no. (Fase 4)
- Qué significa exactamente at-least-once y por qué no intento exactly-once. (Fase 4)
- Por qué HMAC y no enviar el secreto en una cabecera. (Fase 5)
- Cómo conviven el orden por suscripción y la concurrencia. (Fase 6)
