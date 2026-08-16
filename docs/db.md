Diagrama de la base de datos:

tabla: event_types
- Es el typo de evento. No es el evento como tal, solo guarda los tipos de eventos que hay.
id
application_id
name              "payment.confirmed"
description
created_at
updated_at

tabla: applications
- Es a quien pertence los eventos que se controlan. 
- La clave se guarda hasheado. Para que si roban la bd, no tengan claves usables.
id
name              "Pasarela de Pagos SL"
api_key_hash      para autenticar sus llamadas a nuestra API
created_at
updated_at

tabla: endpoints
- Es el endpoint donde hay que avisar
- Este secret no esta hasheado. 
id
application_id    de quién es
url               https://tienda.com/webhooks
secret            para firmar los mensajes
description       "Producción de Tienda X"
is_active         para apagarlo sin borrarlo
created_at
updated_at

tabla: subscriptions
- Es la tabla donde se relacionan los tipos de eventos con los endpoints. Un tipo de evento puede interesar a varios endpoints y viceversa.
id
endpoint_id
event_type_id
created_at

tabla: messages
- Es el evento como tal.
- Este no tiene columan de estado, ya que un evento puede ser enviado a varios endpoints, y una columna no puede controlar todas las endpoints, y para eso esta la siguiente tabla.
-  tampoco tiene updated_at, ya que es un hecho ocurrido y no se puede modificar cuando paso.
id
uid               identificador público: msg_8421
application_id
event_type_id
payload           JSON con lo que pasó
created_at

tabla: deliveries
- Es el envio que hay que hacer, de que evento a que endpoint. Es lo que va a la cola.
id
message_id
endpoint_id
status            pending | delivering | succeeded | failed
attempt_count
next_attempt_at   cuándo toca el siguiente intento
last_attempt_at
created_at
updated_at

tabla: delivery_attempts
- Es lo que paso cada vez.
- Se crea una fila cada vez que go intenta hacer un envio.
id
delivery_id
attempt_number    1, 2, 3...
status_code       200, 500... o NULL si ni llegó a conectar
response_body     truncado, los primeros KB
error_message     "connection refused", "timeout after 30s"
duration_ms
attempted_at


- Hash vs cifrado. Cuando hasheamos algo, perdemos el dato como tal. El hash se usa solo para comparar si 2 cosas son iguales. De esta manera no guardamos el dato original pero si podemos saber
si el hash de apikey que tenemos en la bd es la misma del hash de apikey que recibimos, pero todo 
sin guardar el apikey.

Pero con el secret, tenemos que cifrarlo, ya que necesitamos el dato como tal. 

- En la cola de redis, no ira el id del evento como tal, sino que ira un delivery_id






