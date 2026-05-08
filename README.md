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
docker compose up -d
```

### 3. Entrega
1. Debe hacer un Pull request al repositorio para que el propietario del repo pueda ver los cambios.
2. Si desea puede hacer un fork del proyecto.
3. También es válido crear un repo completamente nuevo y subir allí los archivos corregidos. Debe enviar el Link de su repo a la persona que lo ha estado acompañando en el proceso de selección
4. En el archivo readme.md debe subir las notas con la explicación o justificación de los cambios efectuados para que el proyecto pueda correr. Es decir documente cómo ha resuelto el incidente y resalte las partes donde tuvo que hacer las modificaciones.

#### Plus
Agrega un healthcheck para que la API no se conecte a la base de datos sin que este servicio de Postgres esté listo.

---

---

# Resolución del Incidente — Ingeniero N3

## Diagnóstico Inicial

Al ejecutar `docker compose up -d` por primera vez los servicios no levantaron correctamente:

- `lappiz-db-server` quedó en estado `Created` (nunca arrancó).
- `lappiz-api` falló durante la creación con un error de límite de memoria.
- `lappiz-proxy` no apareció — depende de `api-service`, que nunca llegó a existir.

![Diagnóstico inicial — error al arrancar](docs/screenshots/01_diagnostico_inicial.png)

Esto indicó una falla en la **fase de creación**, antes de cualquier comunicación entre servicios.

---

## Bugs Encontrados y Corregidos

---

### Bug #1 — Atributo `version` obsoleto e inválido

**Archivo:** `docker-compose.yml`, línea 1

**Síntoma:**
Cada ejecución de `docker compose` emitía el siguiente warning:
```
the attribute `version` is obsolete, it will be ignored, please remove it to avoid potential confusion
```

![Warning version obsoleto](docs/screenshots/01_diagnostico_inicial.png)

**Causa raíz:**
El atributo `version: '1'` es doblemente incorrecto:
1. En Docker Compose v2+, el atributo `version` fue **deprecado** y ya no tiene efecto.
2. El valor `'1'` **nunca fue un esquema válido** — las versiones válidas históricamente eran `'2'`, `'3'`, `'3.8'`, etc.

En versiones antiguas del CLI esto habría lanzado un error directo. En versiones modernas se ignora, pero genera ruido en cada comando, dificultando la detección de errores reales en logs de producción.

**Corrección:**
```diff
- version: '1'
```
Se eliminó la línea por completo. Docker Compose moderno no requiere declarar versión.

---

### Bug #2 — Límite de memoria insuficiente para Node.js

**Archivo:** `docker-compose.yml`, bloque `api-service`

**Síntoma:**
```
Error response from daemon: Minimum memory limit allowed is 6MB
```

![Error memory limit](docs/screenshots/01_diagnostico_inicial.png)

**Causa raíz:**
El servicio tenía configurado un límite de `5M` de RAM:
```yaml
deploy:
  resources:
    limits:
      memory: 5M
```
Docker rechaza cualquier límite inferior a 6 MB. Pero incluso 6 MB sería inviable: el runtime de Node.js requiere entre **50 y 100 MB** solo para inicializar. Con este límite, el proceso muere por OOM (Out of Memory) antes de escuchar en cualquier puerto.

**Corrección:**
```diff
-         memory: 5M
+         memory: 256M
```

Se aumentó el límite a `256M`, suficiente para que Node.js inicialice y atienda peticiones en una aplicación liviana.

Con ambos fixes aplicados, los tres servicios levantan y la red interna queda operativa:

![Tres contenedores en estado Up tras corregir bugs 1 y 2](docs/screenshots/F01_contenedores_corriendo.png)

---

### Bug #3 — Desincronización de puertos entre `api-service` y `nginx-proxy`

**Archivos:** `docker-compose.yml` y `nginx.conf`

**Síntoma:**
Al acceder a `http://localhost:8080`, nginx retornaba `502 Bad Gateway`.

![Error 502 Bad Gateway](docs/screenshots/02_bug_502.png)

**Causa raíz:**
Existía una contradicción entre la configuración de la API y la de nginx:

En `docker-compose.yml`, la API escuchaba en el puerto **4500**:
```yaml
environment:
  target_output: 4500
```

Pero en `nginx.conf`, el upstream apuntaba al puerto **8080**:
```nginx
upstream api_servers {
    server api-service:8080;
}
```

nginx intentaba conectarse a un puerto donde nadie escuchaba, generando el `502`.

**Corrección en `nginx.conf`:**
```diff
- server api-service:8080;
+ server api-service:4500;
```

---

### Bug #4 — `DB_HOST` apunta a `localhost` en lugar del servicio de base de datos

**Archivo:** `docker-compose.yml`, bloque `api-service`

**Síntoma:**
Con nginx ya apuntando al puerto correcto, la API respondía con `Bd No contectada`.

![Error BD no conectada](docs/screenshots/03_bug_bd_no_conectada.png)

**Causa raíz:**
```yaml
environment:
  DB_HOST: 'localhost'
```
Dentro de un contenedor Docker, `localhost` hace referencia al **propio contenedor**, no a otros servicios de la red. El servicio de base de datos corre en un contenedor separado, identificado en la red interna de Docker Compose por su nombre de servicio: `database`.

Al intentar conectarse a `localhost:5432`, la API no encontraba ningún proceso escuchando y retornaba error de conexión.

**Corrección:**
```diff
-     DB_HOST: 'localhost'
+     DB_HOST: 'database'
```

Con este fix, la API encuentra la base de datos y el incidente queda resuelto:

![API conectada — Has resuelto el incidente](docs/screenshots/F02_bd_conectada.png)

---

## Plus — Healthcheck para PostgreSQL

**Problema:**
Sin un healthcheck, `api-service` puede intentar conectarse a la base de datos antes de que PostgreSQL haya terminado de inicializarse. Esto produce errores de conexión intermitentes en los primeros segundos del arranque.

**Solución:**
Se agregó un healthcheck al servicio `database` usando `pg_isready`, la utilidad nativa de PostgreSQL para verificar disponibilidad. Se configuró `api-service` para esperar a que la base de datos reporte estado `healthy` antes de arrancar.

```diff
  database:
+   healthcheck:
+     test: ["CMD-SHELL", "pg_isready -U admin -d main_db"]
+     interval: 5s
+     timeout: 5s
+     retries: 5

  api-service:
+   depends_on:
+     database:
+       condition: service_healthy
```

![Healthcheck — database en estado healthy](docs/screenshots/F03_healthcheck.png)

---

## Verificación Final

Con todos los fixes aplicados, al ejecutar `docker compose up -d` los tres servicios levantan correctamente:

![docker compose ps — todos los servicios running](docs/screenshots/F04_verificacion_final.png)

Al acceder a `http://localhost:8080` desde el navegador:

![Resultado final — Has resuelto el incidente](docs/screenshots/F05_resultado_final.png)

---

## Resumen de Cambios

| # | Archivo | Cambio | Impacto |
|---|---------|--------|---------|
| 1 | `docker-compose.yml` | Eliminado atributo `version: '1'` | Elimina warning en cada comando |
| 2 | `docker-compose.yml` | `memory: 5M` → `memory: 256M` | Permite que Node.js arranque |
| 3 | `nginx.conf` | Puerto upstream `8080` → `4500` | nginx enruta correctamente a la API |
| 4 | `docker-compose.yml` | `DB_HOST: localhost` → `DB_HOST: database` | La API encuentra la base de datos |
| 5 | `docker-compose.yml` | Healthcheck en `database` + `depends_on` con `condition: service_healthy` | Arranque ordenado y sin errores de conexión |
