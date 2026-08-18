# Prueba Técnica: Ingeniero de Soporte N3 - Diagnóstico de Microservicios

## Escenario
Se ha reportado una caída crítica en el portal de clientes. El equipo de Nivel 2 escaló el caso indicando que, tras el último despliegue, el servicio no responde correctamente. Tu misión es estabilizar el entorno, identificar las fallas y asegurar la comunicación entre los componentes.

## Arquitectura del Entorno
El sistema consta de tres capas corriendo en contenedores Docker:
1. **nginx-proxy**: Balanceador de carga y punto de entrada (Puerto 8080).
2. **api-service**: Lógica de negocio (Node.js).
3. **database**: Motor de base de datos (PostgreSQL).

---

## Instrucciones para el Candidato

### 1. Preparación
Asegúrate de tener instalado **Docker** y **Docker Compose** y bajar los archivos necesarios de este repositorio.

### 2. Ejecución del Incidente
Inicia el entorno ejecutando el siguiente comando en tu terminal:
```bash
docker-compose up -d
```

### 3. Entrega
1. Debe hacer un Pull request al repositorio para que el propietario del repo pueda ver los cambios.
2. Si desea puede hacer un fork del proyecto.
3. También es válido crear un repo completamente nuevo y subir allí los archivos corregidos. Debe enviar el Link de su repo a la persona que lo ha estado acompañando en el proceso de selección
4. En el archivo readme.md debe subir las notas con la explicación o justificación de los cambios efectuados para que el proyecto pueda correr. Es decir documente cómo ha resuelto el incidente y resalte las partes donde tuvo que hacer las modificaciones.

#### Plus
Agrega un healthcheck para que la API no se conecte a la base de datos sin que este servicio de Postgres esté listo.


# SOLUCION APLICADA
Al iniciar el proyecto ejecutando el comando `docker compose up -d`, el entorno no logró levantar correctamente y presentó varios fallos en la comunicación de los microservicios. A continuación detallo cada uno de los problemas encontrados, la razón por la que ocurrían y los cambios que realicé en el código para solucionarlos.

## 1. Fallo al crear la API por límite de memoria
* **Lo que pasó:** Al ejecutar `docker compose up -d`, la terminal mostró el siguiente error:
  `Error response from daemon: Minimum memory limit allowed is 6MB`
  El contenedor de la API no se creó y no pudo iniciar porque dependía de ella.
* **Por qué ocurrió:** En el archivo `docker-compose.yml`, el servicio `api-service` tenía configurada una memoria de `5M`. Docker tiene una regla donde no permite crear contenedores con menos de 6MB de RAM. Además, Node.js v18 necesita al menos entre 30MB y 50MB para poder arrancar sin cerrarse por falta de memoria.
* **Cómo se solucionó:** Abrí el archivo `docker-compose.yml` y cambié el límite de memoria en el servicio de la API de `memory: 5M` a `memory: 128M`. Con esto Docker permitió crear el contenedor y le dio suficiente espacio a Node.js para ejecutarse sin problemas.

## 2. Error 502 Bad Gateway al consultar el puerto 8080
* **Lo que pasó:** Una vez que los contenedores lograron iniciar, probé ingresar desde el navegador a `http://localhost:8080` (o usando `curl.exe -i http://localhost:8080`), pero me devolvió una pantalla con el error `502 Bad Gateway`. Al revisar los logs con `docker compose logs nginx-proxy`, vi la línea:
  `connect() failed (111: Connection refused) while connecting to upstream http://172.18.0.2:8080/`
* **Por qué ocurrió:** Nginx recibe las peticiones en el puerto 8080 y debe reenviarlas al puerto donde escucha la API. En el archivo `nginx.conf`, Nginx estaba configurado para buscar a la API en el puerto 8080 (`server api-service:8080;`), pero en `docker-compose.yml` la API estaba configurada para escuchar en el puerto 4500 (`target_output: 4500`). Como nadie estaba escuchando en el puerto 8080 dentro de la API, la conexión fue rechazada.
* **Cómo se solucionó:** Abrí el archivo `nginx.conf` y modifiqué la línea dentro del bloque `upstream` para cambiar el puerto de `8080` a `4500`. Luego reinicié el servicio de Nginx y al probar de nuevo, el error 502 desapareció.

## 3. Mensaje "Bd No conectada" (Error 503)
* **Lo que pasó:** Después de arreglar el puerto en Nginx, volví a probar la conexión a `http://localhost:8080`. Esta vez Nginx sí logró comunicarse con la API, pero la API respondió con un error 503 que decía `<h1>Bd No contectada</h1>`.
* **Por qué ocurrió:** En `docker-compose.yml`, la API tenía la variable de entorno `DB_HOST: 'localhost'`. Dentro de un contenedor en Docker, la palabra `localhost` apunta al mismo contenedor donde corre la API, donde no existe ninguna base de datos. PostgreSQL está corriendo en otro contenedor separado llamado `database`.
* **Cómo se solucionó:** En `docker-compose.yml`, dentro de las variables del servicio `api-service`, cambié `DB_HOST: 'localhost'` por `DB_HOST: 'database'`. En Docker Compose, los contenedores se comunican usando el nombre de su servicio en la red interna, por lo que al poner `'database'`, Docker redirige la conexión hacia el contenedor de PostgreSQL.

## 4. Requisito Plus: Evitar errores de conexión en arranques en frío (Healthcheck)
* **Lo que pasó:** Al reiniciar todo desde cero con `docker compose down -v` y `docker compose up -d`, la base de datos tarda unos segundos en inicializar sus archivos antes de aceptar conexiones. Si la API intenta conectarse inmediatamente durante los primeros segundos, el sistema responde temporalmente con "Bd No conectada".
* **Por qué ocurrió:** La propiedad `depends_on` por defecto solo espera a que el contenedor de la base de datos se cree, pero no espera a que PostgreSQL esté totalmente listo para recibir peticiones en el puerto 5432.
* **Cómo se solucionó:** Implementé un chequeo de salud (`healthcheck`) en el servicio de la base de datos usando la herramienta `pg_isready` para que verifique cada 5 segundos si la base de datos ya acepta conexiones. Luego, en el servicio de la API, configuré `depends_on` con la condición `service_healthy`. De esta forma, la API no se enciende hasta que el chequeo de la base de datos confirme que ya está lista.

## Verificación Final
Al aplicar todos estos cambios y volver a consultar `http://localhost:8080`, el sistema respondió correctamente con un estado 200 OK y el mensaje:
`<h1>Ingeniero de Soporte</h1><label>Has resuelto el incidente</label>`