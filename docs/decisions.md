# Decisiones técnicas

Registro de las decisiones de arquitectura de tinyhook, con la alternativa que se
descartó y el precio que pagamos por cada elección.

---

## Fase 0 — Arquitectura

### 1. Go accede a MySQL directamente, sin pasar por Laravel

**Elegimos:**
Go accede directamente a MySQL para sacar los datos de los eventos sin pasar por Laravel.


**Descartamos:**
Hemos descartado que Go acceda a los datos de los eventos mediante la API de Laravel.

**Por qué:**
La parte crítica del proceso es el motor de Go, entonces, si la parte de Laravel se cae y Go está
usando su API, la parte crítica de Go también caería.

**Qué nos cuesta:**
El hecho de que tengamos 2 lenguajes en el proyecto nos obliga a controlar el esquema de la BD en
los 2 también. Y el compilador de Go no nos avisa: la consulta SQL es un string, así que si
renombramos una columna en Laravel, Go compila igual y falla en producción.

Lo que detecta la ruptura son los tests de integración de Go contra una BD real con las migraciones
aplicadas. El monorepo no detecta nada, solo hace que el arreglo quepa en un único commit. Son dos
cosas distintas: los tests avisan, el monorepo facilita el arreglo.

---

### 2. Por la cola viajan IDs, no copias del evento

**Elegimos:**
En Redis guardamos solo el ID del evento, y en MySQL es donde guardamos los datos del evento.

**Descartamos:**
Descartamos guardar los datos del evento dentro de Redis.

**Por qué:**
Lo descartamos para que no tengamos una copia que se pueda desactualizar en Redis, y de esta manera
Go siempre lee el dato original.

**Qué nos cuesta:**
El coste de esto sería que tenemos que consultar MySQL para sacar los datos, cosa que puede
sobrecargar MySQL y hacer que el proceso tarde un poco más.

---

### 3. Monorepo

**Elegimos:**
Elegimos un mismo repositorio donde estarán: Laravel, Go y React.

**Descartamos:**
Descartamos tener 3 repositorios independientes.

**Por qué:**
Es para solucionar el problema que nos puede causar tener que cambiar el esquema de la base de datos.
En un monorepo, este cambio se hará en un solo commit, donde tendrá que pasar los tests tanto de
Laravel como de Go a la vez, y de esta manera confirmamos que en los 2 está bien.

**Qué nos cuesta:**
Cuando montemos integración continua, tendrá que saber qué carpeta ha cambiado en cada commit. Si
no, un cambio de CSS del panel lanza también los tests de Go y los de Laravel, la suite tarda varios
minutos en cada push y acaba estorbando tanto que alguien la desactiva.

---

### 4. Laravel es el dueño del esquema; Go nunca migra

**Elegimos:**
El esquema de la base de datos se controla desde Laravel y no desde Go.

**Descartamos:**
Descartamos que tanto Go como Laravel controlen el esquema.

**Por qué:**
Lo hacemos para tener una historia unica y controlarlo desde un unico sitio.

**Qué nos cuesta:**
Esto genera que si necesitamos un cambio de esquema para Go, lo tenemos que aplicar en Laravel
también. Nos da coherencia pero nos quita autonomía.

---

### 5. Redis sin persistencia en desarrollo

**Elegimos:**
Elegimos que el contenedor de Redis no lleve volumen. MySQL sí.

**Descartamos:**
Montarle un volumen a Redis para que la cola sobreviva a los reinicios.

**Por qué:**
<!--
PENDIENTE — tres párrafos cortos, con tus palabras. El contenido ya lo dedujiste tú:

  1. Qué pasa si Redis se reinicia. Sigue el rastro del mensaje 8421 y termina
     en por qué nadie se entera.
  2. Por qué montarle un volumen tampoco lo arreglaría. Piensa en las dos
     escrituras que hace Laravel y en qué pasa si el proceso muere entre ellas.
     Ese problema tiene nombre.
  3. La conclusión que sale de los dos anteriores.
-->


**Qué nos cuesta:**
Nada que no costara ya, pero exige construir el barredor en Go, para que de vez en cuando Go revise
los eventos que están pending en MySQL y los pase a Redis.
