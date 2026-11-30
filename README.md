# Plataforma MOOC

Video de sustentación de la Entrega 5: [https://youtu.be/DydquqKVInE](https://youtu.be/DydquqKVInE)

## Integrantes

- Juan David Guzman Casadiego
- Laura Fernanda Martinez Galindo
- Tatiana Luna Perez Suancha
- Maria Alejandra Rojas Garzon

## Descripción

Plataforma web de cursos masivos abiertos en línea (proyecto del curso Cloud).
Administradores, profesores y estudiantes; jerarquía Curso → Módulo → Unidad →
Recurso; multimedia con procesamiento asíncrono a HLS; quizzes calificados en
servidor; progreso validado e insignias digitales verificables.

## Estado

Cobertura del alcance mínimo (sección 5.1 del enunciado):

| # | Punto | Estado |
|---|---|---|
| 1 | Registro, verificación de correo, sesiones revocables y recuperación | Completo, con pruebas de integración |
| 2 | Gestión administrativa de usuarios | Completo: usuarios, roles, estados, sesiones (ver y cerrar), consulta de la bitácora inmutable y protección del último administrador activo |
| 3 | Autoría, jerarquía y versiones | Completo: jerarquía de cuatro niveles con `stable_id`, ordenamiento, previsualización, validación exhaustiva de publicación y versiones publicadas inmutables. Un curso publicado no se edita: hay que despublicarlo, y el borrador que se abre entonces parte de la versión retirada |
| 4 | Editor de bloques con autosave y Markdown canónico | Completo en lo que el MVP delimita: bloques de encabezado, párrafo, lista, código y aviso, con autoguardado y recuperación del borrador local. La ida y vuelta AST ↔ Markdown cubre ese subconjunto, no el Markdown extendido entero |
| 5 | Carga multimedia | Completo: multipart directa reanudable durante 24 h, checksum SHA-256 extremo a extremo, MIME real deducido de los bytes y escaneo antimalware. Los mismos controles se aplican a la subida simple |
| 6 | Procesamiento asíncrono a HLS | Completo: worker asynq con FFmpeg sin upscaling, original conservado, toma exclusiva del trabajo, reintentos con backoff, dead-letter queue con alerta y entrega autorizada por CDN |
| 7 | Visor PDF y reproducción adaptativa | Completo: reproductor HLS adaptativo que reanuda desde la última posición reportada, visor PDF y entrega autorizada de cada tipo de recurso |
| 8 | Quizzes | Completo: autoría, snapshot congelado al iniciar, guardado parcial, calificación en servidor, envío idempotente, expiración y retroalimentación según la política. La clave correcta nunca sale del servidor |
| 9 | Progreso e insignias | Completo: avance calculado en servidor a partir de heartbeats y permanencia, rechazo auditado de porcentajes enviados por el cliente, aprobación por criterios e insignia única con imagen SVG y URL pública de verificación |
| 10 | Catálogo, inscripción, retiro y reinscripción | Completo: búsqueda por texto y filtros por categoría y nivel, inscripción, retiro y reinscripción conservando progreso |

De las restricciones técnicas (sección 7) están resueltas `/api/v1`, OpenAPI
3.1 al día con la implementación, errores uniformes, `Idempotency-Key` y
protección CSRF. Siguen pendientes cursores, ETag, OpenTelemetry, el cifrado
en reposo y la gestión externa de secretos.

### Alcance opcional (sección 5.2)

| Punto | Estado |
|---|---|
| Conversión de PPTX y ODP a PDF con previsualización | Completo: worker con LibreOffice headless, original conservado, visor de PDF existente |
| Iframes restringidos: lista blanca, sandbox y política de permisos | Completo, con administración de la lista y auditoría de las altas y bajas |
| Editor completo: tablas, fórmulas, tareas e historial de revisiones | Completo: ocho tipos de bloque con 29 pruebas de ida y vuelta, e historial numerado, atribuido y restaurable |
| Borradores de actualización con clasificación de cambios y migración de progreso | Completo: alcance menor/mayor según si cambia lo exigido, y migración de las inscripciones al publicar |
| Panel administrativo con métricas y resultados agregados por quiz | Completo: estado de la plataforma e informe por evaluación con distribución por opción |
| Coautoría básica, exportación de datos personales e internacionalización | Completo: coeditores que no reparten acceso, descarga de datos propios, y la interfaz entera en español e inglés |
| Subtítulos, transcripciones, foros asíncronos y Open Badges 3.0 | Completo: WebVTT con transcripción derivada, foro por curso o lección, y credencial verificable firmada con Ed25519 |

Cuatro notas sobre decisiones que conviene conocer antes de la demostración:

- **La internacionalización cubre la interfaz, no el contenido de los cursos.**
  Las 463 cadenas de las pantallas están en español y en inglés, y el catálogo
  va tipado contra las claves del español: añadir un texto sin traducirlo es un
  error de compilación, no una frase suelta en el idioma equivocado. Lo que no
  se traduce es lo que escribe cada profesor —ya declara su propio idioma en
  `course_versions.language`— ni los identificadores del dominio que la
  interfaz enseña tal cual (el rol de una cuenta, la acción de una entrada de
  auditoría): traducirlos rompería la correspondencia con lo que la API acepta.
  Las fechas y las horas sí siguen al idioma elegido, porque 14/09 y 09/14 no
  son un detalle estético.
- **Los `.ppt` heredados no se aceptan**, y no es un olvido: son contenedores
  OLE y el escáner antimalware los rechaza por admitir macros. El alcance pide
  PPTX y ODP, que son ZIP.
- **La credencial Open Badges se firma solo si hay `BADGE_SIGNING_KEY`.** Sin
  ella la plataforma arranca igual y las insignias siguen siendo verificables
  por su URL pública; lo único que no se ofrece es la credencial portátil. No
  se genera una clave al vuelo como sustituto: cada reinicio produciría otra y
  lo firmado antes dejaría de verificarse.
- **Una insignia revocada no se emite como credencial.** Una credencial firmada
  no se puede desdecir; para el estado está la URL pública de verificación, que
  sigue respondiendo y dice que ya no vale.

```bash
# Clave de firma para las credenciales (Ed25519, en base64):
openssl genpkey -algorithm ed25519 -outform DER | base64 -w0
```

### Verificación de las cargas

Todo binario entra por el mismo sitio, se haya subido de una vez o por partes:
al confirmar, la API recorre el objeto **una sola vez** y con esa lectura
calcula el SHA-256, olfatea el tipo real por los primeros bytes y lo pasa por
el escáner. Si algo no cuadra, el objeto se borra del almacén y la respuesta es
`422` con el motivo en `error.code`:

| `error.code` | Qué ocurrió |
|---|---|
| `checksum_mismatch` | El hash que calculó el navegador no coincide con el objeto almacenado |
| `mime_mismatch` | El contenido real no corresponde al tipo del recurso (un HTML subido como PDF) |
| `malware_detected` | El escaneo reconoció el archivo |
| `presentation_format_unsupported` | El ZIP no es un PPTX ni un ODP reconocible |
| `media_container_unrecognized` | El archivo no empieza por una firma de audio o vídeo conocida |
| `upload_missing` | No hay objeto en la clave, o está vacío |
| `scanner_unavailable` (503) | No se pudo escanear. La carga se rechaza: dar por limpio lo que no se escaneó convertiría apagar el antivirus en una vía de entrada |

El escáner tiene dos motores. El **integrado** siempre opera: reconoce el
vector de prueba estándar (EICAR) y bloquea ejecutables nativos, scripts con
shebang y documentos OLE con macros. No lleva firmas, así que no sustituye a un
antivirus. Con `CLAMAV_ADDR` apuntando a un clamd se usan los dos, y ese es el
camino de producción:

```bash
docker compose --profile antivirus up -d clamav   # tarda: descarga las firmas
CLAMAV_ADDR=clamav:3310 docker compose up -d api
```

### Reanudar una subida

La reanudación no la da el endpoint por sí sola. Si el navegador se cierra a
media subida, el identificador de la carga se pierde y las partes que ya
llegaron quedan huérfanas, así que el cliente guarda ese identificador en
`localStorage` y al volver pregunta a
`GET …/multipart/parts` qué partes tiene el almacén antes de enviar nada.

Lo que no sobrevive es el archivo: ningún navegador permite releer un `File`
de una sesión anterior. Por eso la interfaz ofrece «Reanudar subida» y pide
elegir de nuevo el mismo archivo; si el nombre o el tamaño no coinciden, la
carga previa se descarta en vez de producir un objeto mezclado.

Una condición del despliegue que conviene no descubrir en la demostración: el
navegador solo ve la cabecera `ETag` de cada parte si el almacén la publica en
`Access-Control-Expose-Headers`. Sin ella la subida falla al cerrar, porque el
`ETag` es lo que permite ensamblar; el cliente lo detecta y lo dice con ese
mismo mensaje en vez de fallar más adelante con un error opaco.

### El host del almacén: interno frente al del navegador

La API habla con MinIO por el nombre de la red del compose (`minio:9000`), pero
las URLs prefirmadas —la de subida y la de descarga— las abre el **navegador**,
que no resuelve ese nombre. Firmar contra el host interno produce exactamente
esto:

```
PUT http://minio:9000/mooc/resources/.../original?X-Amz-Signature=...
net::ERR_NAME_NOT_RESOLVED
```

No se arregla reescribiendo la URL después de firmarla: la firma SigV4 cubre la
cabecera `Host`, así que cambiar el host invalida la firma. Por eso hay dos
clientes: uno interno, que transfiere bytes, y otro que solo firma, apuntando a
`S3_PUBLIC_ENDPOINT` (por defecto `localhost:${MINIO_API_PORT}`). El cliente de
firma lleva la región fijada a propósito, porque si no minio-go la descubriría
con una petición real contra un host que desde el contenedor no resuelve.

Un fallo de subida arrastra al de publicación: sin objeto, el recurso se queda
en `processing_status != ready`, y publicar responde `422` con el motivo
`hay recursos visibles que aún no terminan de procesarse`. Si aparece ese 422,
la causa suele estar una pantalla más atrás, en la subida.

### Entrega del contenido multimedia

`S3_PUBLIC_URL` fija la base pública desde la que se sirven los objetos, que en
producción es el CDN. Con ella configurada, `GET /resources/{id}/content`
devuelve la URL del manifiesto en el CDN; sin ella, devuelve una URL firmada de
15 minutos.

Dos condiciones del despliegue que conviene no descubrir en la demostración:

- **Los segmentos y las listas de variante los pide el reproductor con rutas
  relativas al manifiesto**, y una URL relativa no hereda la firma de aquella
  contra la que se resuelve, así que su autorización la resuelve el CDN. Sin
  CDN delante, el prefijo `hls/` del bucket debe ser legible por el
  reproductor: firmar solo el manifiesto deja el vídeo en un `403` en cuanto
  hls.js pasa de la primera línea, con el recurso marcado `ready` y la
  pantalla en negro. En el compose lo resuelve el servicio `minio-init`, que
  abre a lectura anónima únicamente ese prefijo; los originales, los PDF y las
  descargas se siguen firmando uno a uno. En Cloud Storage, con acceso
  uniforme, no se puede abrir un solo prefijo: los derivados van a un bucket
  aparte (`S3_BUCKET_HLS`) con las mismas claves, y el resto se queda en uno
  privado. Ver [deploy/gcp/README.md](deploy/gcp/README.md#hls-sin-firma-bucket-separado).
- **El origen del frontend debe estar permitido por CORS en el almacenamiento
  o el CDN.** Safari reproduce HLS de forma nativa y no lo necesita, pero el
  resto de navegadores usan hls.js, que lee el manifiesto y los segmentos por
  fetch y queda bloqueado sin `Access-Control-Allow-Origin`.

### Reanudar la reproducción

`PUT /resources/{id}/position` registra el segundo donde reanudar. Es una
comodidad reportada por el cliente y **no acredita avance**: el progreso lo
calcula el servidor a partir de heartbeats y eventos de apertura, así que la
posición vive en su propia columna y no toca el estado ni el tiempo acreditado.
Se guarda contra el `stable_id` del recurso, de modo que sobrevive a la
publicación de una versión nueva.

## Estructura del repositorio

```
.
|-- backend/            Monolito modular en Go (API) + workers independientes
|   |-- cmd/api/            Punto de entrada de la API REST (/api/v1)
|   |-- cmd/worker/         Punto de entrada de los workers asíncronos
|   |-- internal/config/    Lectura de variables de entorno
|   |-- internal/domain/    Entidades y reglas de negocio (sin framework ni cloud)
|   |-- internal/platform/  Adaptadores: HTTP, PostgreSQL, Redis, S3/MinIO, cola
|   `-- migrations/         Migraciones SQL de PostgreSQL
|-- frontend/           Next.js 16 (App Router), React 18, TypeScript y CSS propio
|-- docs/               OpenAPI, arquitectura local, Entregas 2 a 5 (`docs/entrega2/` … `docs/entrega5/`)
|-- postman/            Colección que recorre los nueve segmentos de la demostración
|-- load/               k6: Etapa 1, Escenarios 1 y 2 de capacidad, métricas
|-- deploy/             Despliegue en GCP: Terraform, scripts y un compose por VM
|-- capacity-planning/  Informe de carga, bitácora de costos y evidencias
`-- docker-compose.yml  Postgres, Redis, MinIO, Mailpit, API, workers y frontend
```

Cada subproyecto tiene su propio README con el detalle.

## Arquitectura

- **Backend**: Go, monolito modular con el dominio desacoplado del framework
  HTTP y del proveedor cloud; workers independientes sin estado local.
- **Persistencia**: PostgreSQL como fuente de verdad transaccional; Redis para
  el límite de tasa y la cola (asynq).

  El enunciado (sección 4) pide además que Redis lleve las sesiones y la
  caché, y aquí no las lleva. Las sesiones viven en PostgreSQL, en una tabla
  con su hash de token, su vencimiento y su propietario: es lo que hace que
  revocarlas sea transaccional y que sobrevivan a un reinicio de Redis, que
  para «revocación inmediata» pesa más que el ahorro de latencia. Caché no hay
  ninguna, sin más: con los p95 medidos —de 2 a 7 ms— no habría añadido nada
  que no fuera una fuente de datos rancios. Las dos son desviaciones
  conscientes de la regla, no olvidos, pero desviaciones al fin.
- **Almacenamiento de objetos**: S3/MinIO para originales, derivados HLS, PDFs
  e imágenes de insignias; ningún binario vive en la base relacional.
- **Frontend**: Next.js con TypeScript. El navegador llama directamente a la
  API en Go (`NEXT_PUBLIC_API_URL`), sin proxy de por medio; el backend tiene
  CORS habilitado para el origen del frontend y las cookies de sesión viajan
  con `credentials: "include"`.
- **Despliegue**: Docker Compose en local. En GCP (Entrega 2), dos VM
  `e2-small`, Cloud SQL, Cloud Storage y Artifact Registry, descritas con
  Terraform: [deploy/gcp/README.md](deploy/gcp/README.md). Informe de
  arquitectura: [docs/entrega2/Documento Arquitectura.docx](docs/entrega2/Documento%20Arquitectura.docx).
  Arranque, operación y evidencias: [docs/entrega2/](docs/entrega2/README.md).
  Diagramas editables: [Lucidchart (Componentes y Despliegue)](https://lucid.app/lucidchart/1c00f036-9065-4244-9826-2940e73c8cae/edit?invitationId=inv_9b2b7680-21a7-46b8-990e-630dac55cde2).
  **El HLS se sirve desde un bucket público de solo lectura**; el
  enunciado lo admite y hay que decirlo en la sustentación.

## Cómo levantar el entorno local

```bash
cp .env.example .env
docker compose up --build
```

| Servicio | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API | http://localhost:8080/api/v1/health |
| MinIO (S3) | http://localhost:9100 — consola http://localhost:9101 |
| Mailpit | http://localhost:8025 |

Los puertos de MinIO son configurables con `MINIO_API_PORT` y
`MINIO_CONSOLE_PORT` en el `.env`, porque 9000/9001 suelen estar ocupados por
otros proyectos.

### Escalar instancias

```bash
docker compose up -d --scale worker=3
```

## Verificación

```bash
cd backend
go vet ./... && go build ./...
TEST_DATABASE_URL="postgres://mooc:mooc@localhost:5432/mooc?sslmode=disable" \
TEST_REDIS_ADDR=localhost:6379 go test ./...

cd ../frontend
npm ci && npm run lint && npm run typecheck && npm test && npm run build
```

Sin `TEST_DATABASE_URL` y `TEST_REDIS_ADDR`, las pruebas de integración se
omiten en lugar de fallar y solo corren las unitarias.

El frontend trae además 29 pruebas de ida y vuelta entre el AST del editor de
bloques y el Markdown extendido canónico, una por tipo de nodo, que es lo que
recomienda la sección 11 del enunciado. Lo que fijan no es que el Markdown
vuelva letra por letra —eso obligaría a conservar las grafías alternativas que
el formato admite— sino que la forma canónica sea un punto fijo: convertir dos
veces da lo mismo que una, que es lo que importa cuando un documento se abre y
se guarda muchas veces.

El backend trae 259 pruebas: las de dominio corren siempre y las de integración
ejercen la API contra PostgreSQL y Redis reales, porque lo que verifican
—unicidad, consumo atómico de tokens, revocación inmediata, inmutabilidad de
una versión publicada, alcance de cada mutación a su propia versión, toma
exclusiva de un trabajo de transcodificación, límites de tasa e inmutabilidad
de la auditoría— vive en esos adaptadores y un doble de prueba no lo
demostraría.

Dos paquetes de prueba comparten esa base y empiezan vaciando las mismas
tablas, y `go test ./...` ejecuta los paquetes en paralelo. Se serializan con
un cerrojo consultivo de PostgreSQL (`internal/platform/postgres/pgtest`);
sin él la suite fallaba de forma intermitente, con pruebas que pasaban al
ejecutarlas aisladas —justo lo que el enunciado no admite, porque un requisito
solo se acredita con pruebas reproducibles—.

Dos cosas no se ejercitan contra su infraestructura real:

- **La transcodificación**, que exige FFmpeg y almacenamiento de objetos. Sí se
  prueba todo lo que la rodea, que es donde estaban los fallos: la exclusión
  mutua entre entregas, la conservación del original, la lista maestra HLS y la
  alerta al agotar los reintentos.
- **La firma de objetos contra MinIO**, que tiene sus propias pruebas sobre el
  cliente real (`internal/platform/storage/firma_test.go`). Las de carga usan
  un almacén en memoria, porque lo que verifican —integridad, MIME real,
  antimalware y reanudación— es lógica de la API, y exigir MinIO levantado
  dejaría ese control sin pruebas en la práctica.

### Recorrido manual del flujo de identidad

Con el compose levantado, los enlaces de verificación y recuperación llegan a
Mailpit (http://localhost:8025). La API nunca devuelve esos tokens en la
respuesta HTTP: hacerlo permitiría activar cuentas ajenas.

1. Crear una cuenta en http://localhost:3000/registro
2. Abrir el enlace del correo en Mailpit para activarla
3. Entrar en http://localhost:3000/login
4. Revisar y revocar sesiones en http://localhost:3000/cuenta/sesiones

Para la autoría y la administración hace falta un profesor o un administrador,
que por diseño no se crean por registro público: un administrador invita
profesores desde http://localhost:3000/admin, y el primer administrador se
siembra con `ADMIN_EMAIL` y `ADMIN_PASSWORD` en el `.env`.

## Entrega 5 — Funciones serverless e infraestructura como código

* **Análisis de oportunidades serverless y cambio implementado** (transcodificación de audio en una Cloud Function de 2ª generación activada por Pub/Sub): [docs/entrega5/README.md](docs/entrega5/README.md).
* **Diagrama:** [docs/entrega5/arquitectura.png](docs/entrega5/arquitectura.png).
* **Código de la función:** [backend/funciones/audio/](backend/funciones/audio/). **Terraform:** [deploy/gcp/terraform/](deploy/gcp/terraform/) ([funcion.tf](deploy/gcp/terraform/funcion.tf)).
* **Evidencias:** [docs/entrega5/evidencias.md](docs/entrega5/evidencias.md).
* **Video de sustentación:** [https://youtu.be/DydquqKVInE](https://youtu.be/DydquqKVInE)

## Entrega 4 — Cloud Run y Cloud Pub/Sub

* **URL de la aplicación:** [https://136.82.109.164.sslip.io/](https://136.82.109.164.sslip.io/) (frontend) y [`/api/v1/health`](https://136.82.109.164.sslip.io/api/v1/health) (backend), en Cloud Run detrás del balanceador.
* **Guía de despliegue, configuración de servicios, Pub/Sub y permisos:** [docs/entrega4/README.md](docs/entrega4/README.md).
* **Diagrama:** [docs/entrega4/arquitectura.png](docs/entrega4/arquitectura.png).
* **Evidencias (URLs, límites, recorrido de una tarea, escalamiento):** [docs/entrega4/evidencias.md](docs/entrega4/evidencias.md).
* **Video de sustentación:** [https://youtu.be/mtxQV3lMSkEy](https://youtu.be/mtxQV3lMSkEy)

## Entrega 3 — Aplicación elástica IaaS

* **URL de la aplicación (frontend y API detrás del balanceador):** [https://136.82.109.164.sslip.io/](https://136.82.109.164.sslip.io/)
* **Verificación funcional del frontend:** [docs/entrega3/frontend-verificacion.md](docs/entrega3/frontend-verificacion.md) *(Matriz de rutas, flujos de estudiante y profesor, recorrido conectado en GCP, 5 estados de interfaz y control de acceso por rol)*.
* **Deuda técnica y calidad de código:** [docs/entrega3/deuda-tecnica.md](docs/entrega3/deuda-tecnica.md) *(Diagnóstico formal, SonarQube 10.7, análisis de código e inventario de deuda)*.
* **Documento formal de arquitectura (PDF):** [docs/entrega3/Documento.pdf](docs/entrega3/Documento.pdf).
* **Índice y evidencias de Entrega 3:** [docs/entrega3/](docs/entrega3/README.md).

## Entrega 2 — Despliegue en GCP y Capacidad

* **🌐 URL de la Aplicación en Producción:** [https://34.28.87.172.sslip.io/](https://34.28.87.172.sslip.io/) (`/api/v1/health` responde `{"status":"ok"}`).
* **🎥 Video de Sustentación:** [https://www.youtube.com/watch?v=M2FF9Pv12gE](https://www.youtube.com/watch?v=M2FF9Pv12gE) *(accesible para el equipo docente; duración máxima 20 min)*.
* **📑 Documento de Arquitectura:** [`docs/entrega2/Documento Arquitectura.docx`](docs/entrega2/Documento%20Arquitectura.docx) *(Informe formal completo con los 9 componentes, modelo de despliegue en GCP, decisiones de diseño y capacidad)*.
* **📊 Informe de Capacidad y Pruebas de Carga:** [`capacity-planning/pruebas_de_carga_entrega2.md`](capacity-planning/pruebas_de_carga_entrega2.md) (Evidencias: [`capacity-planning/evidencias/`](capacity-planning/evidencias/); orden de ejecución: [`docs/entrega2/capacidad-corridas.md`](docs/entrega2/capacidad-corridas.md)).
* **🧪 Evidencias de despliegue (ítems 14–19):** [`docs/entrega2/evidencias.md`](docs/entrega2/evidencias.md).
* **⚙️ Arranque y operación:** [`docs/entrega2/arranque.md`](docs/entrega2/arranque.md), [`docs/entrega2/operacion.md`](docs/entrega2/operacion.md).
* **💰 Estimación Oficial de Costos:** [`docs/entrega2/Costos - Proyecto Entrega 2.pdf`](docs/entrega2/Costos%20-%20Proyecto%20Entrega%202.pdf) *(Cálculo oficial de Google Cloud Pricing Calculator: \$87.32 USD/mes)*.
* **📐 Diagramas Editables de Arquitectura:**
  * **Lucidchart Editable:** [Diagrama de Componentes y Despliegue en Lucidchart](https://lucid.app/lucidchart/1c00f036-9065-4244-9826-2940e73c8cae/edit?invitationId=inv_9b2b7680-21a7-46b8-990e-630dac55cde2)
  * **Archivo Fuente en Repositorio:** [`docs/entrega2/Diagramas.vsdx`](docs/entrega2/Diagramas.vsdx) (Imágenes: [`Diagrama_Componentes.png`](docs/entrega2/Diagrama_Componentes.png), [`Diagrama_Despliegue.png`](docs/entrega2/Diagrama_Despliegue.png))
  * *Cómo visualizar/editar el archivo `.vsdx`:*
    1. **Web (Sin instalación):** Abrir en [draw.io](https://app.diagrams.net/) mediante la opción *Abrir diagrama existente*.
    2. **Lucidchart:** Importar archivo `.vsdx` en el menú *+ Nuevo -> Importar*.
    3. **Microsoft Visio:** Abrir directamente con la app de escritorio de Visio.
* **🔐 Procedimiento de Acceso Docente:** Por lineamientos de seguridad, no se publican credenciales en este repositorio. Las credenciales de acceso para el equipo docente han sido provistas mediante el canal privado dispuesto para el curso.

---

## Instrucciones de Despliegue y Ejecución desde Cero en GCP

Para recrear y desplegar toda la infraestructura en Google Cloud Platform sin exponer secretos:

```bash
# 1. Autenticación y configuración del proyecto en GCP
gcloud auth application-default login
gcloud config set project <ID_DEL_PROYECTO_GCP>

# 2. Despliegue de infraestructura con Terraform
cd deploy/gcp/terraform
terraform init
terraform plan -out=tfplan.binary
terraform apply tfplan.binary

# 3. Consultar endpoints y outputs generados
terraform output

# 4. Desplegar los servicios y contenedores en las VMs
cd ../
./remoto.sh web 'sudo /opt/mooc/actual/deploy/gcp/en-vm.sh arrancar'
./remoto.sh worker 'sudo /opt/mooc/actual/deploy/gcp/en-vm.sh arrancar'

# 5. Sembrar datos de prueba para navegación y carga
./remoto.sh web 'SEED_ENROLL=0 SEED_STUDENTS=400 SEED_TEACHERS=3 sudo /opt/mooc/actual/deploy/gcp/en-vm.sh sembrar'
```

---

## Demostración de aceptación y prueba de carga

Hay **dos** pruebas de carga, y no se mezclan:

| Dónde | Script | Qué acredita | Resultado |
|---|---|---|---|
| Docker Compose / CI (Entrega 1, §10) | `load/etapa1.js` | Condición de aceptación en local | 42.075 peticiones, **0 %** de error, p95 de 2–5 ms. [`load/README.md`](load/README.md) |
| GCP (Entrega 2) | `load/escenario1.js` y `escenario2.js` | Caracterización bajo e2-small + Cloud SQL | Escenario 1: 142.493 peticiones, **9,92 %** de error, p95 catálogo **1280 ms**. Éxito no; saturación y parada sí. [`capacity-planning/pruebas_de_carga_entrega2.md`](capacity-planning/pruebas_de_carga_entrega2.md) |

Los nueve segmentos funcionales se verifican con Playwright y con la colección de Postman en [`postman/`](postman/README.md) (55 peticiones y 113 aserciones). Eso **no** sustituye a k6.

En local, Compose sigue siendo el entorno de desarrollo y de la Etapa 1:

```bash
cp .env.example .env
docker compose up -d --build
docker compose --profile carga run --rm seed   # 500 cuentas, un curso, sesiones
docker compose --profile carga run --rm k6     # prueba de carga de Etapa 1
```

En GCP, sembrar e inscribir dentro del recorrido (Escenario 1):

```bash
# en el Web Server, o vía Actions → sembrar
SEED_ENROLL=0 SEED_STUDENTS=400 SEED_TEACHERS=3 sudo /opt/mooc/actual/deploy/gcp/en-vm.sh sembrar
# en la máquina del generador (no en las e2-small)
deploy/gcp/remoto.sh web 'sudo cat /opt/mooc/salida/escenario.json' > load/salida/escenario.json
load/perfiles/generar.sh
BASE_URL=https://34.28.87.172.sslip.io WORKER_CONCURRENCY=2 load/correr.sh escenario1
```

**MinIO se descarga del fork comunitario `pgsty`, que no es una imagen oficial.**
MinIO dejó de publicar imágenes con descarga anónima: Docker Hub responde «pull
access denied» y quay.io, «unauthorized». Eso dejó el CI sin poder levantar la
plataforma. Se usa solo en local y en CI, con datos de prueba, porque en GCP el
almacenamiento es Cloud Storage. El compose apunta a él a través de
`MINIO_IMAGE` y `MINIO_MC_IMAGE`, para que otra mudanza sea un cambio en el
`.env` y no una edición del compose.

Las imágenes llevan versión fija —`mailpit:v1.22`, `clamav:1.4.3`, `k6:1.8.1`,
`nginx:1.27-alpine` y las dos de MinIO— porque una etiqueta móvil hace que dos
ejecuciones del mismo commit puedan no ser la misma cosa.

La API dejó de publicar el puerto 8080 en el host: ahora lo hace un proxy nginx
y las instancias quedan detrás, así que `docker compose up -d --scale api=3`
funciona y el escalamiento a múltiples instancias que pide el criterio de
arquitectura se puede demostrar en lugar de afirmarse. El límite de tasa sigue
contando por IP real, porque la API ya leía `X-Forwarded-For`.

Los umbrales de la prueba de carga —y por qué son esos, dado que el enunciado
fija 2.000 usuarios concurrentes pero ningún p95— están en
[`load/README.md`](load/README.md). k6 sale con código distinto de cero si
alguno se incumple, así que sirven para colgar de ellos un paso de CI.

## Condición de aceptación (sección 10) — Entrega 1, Compose

El enunciado exige cuatro cosas para aceptar la **Etapa 1**. Estado real, medido **en Docker Compose / CI**, no en las VM de GCP:

| Condición | Estado |
|---|---|
| Los nueve flujos críticos superan pruebas **E2E** | **Cubierto.** 34 pruebas en `frontend/e2e/`, una carpeta por segmento, contra la plataforma levantada |
| **Prueba de carga** de Etapa 1 sin incumplimientos críticos | **Ejecutada y superada en local.** 42.075 peticiones en 4 min, 0 % de error, p95 de 2 ms (catálogo), 5 ms (consumo), 5 ms (quiz) y 277 ms (login). Ver [`load/README.md`](load/README.md). **No es la corrida de GCP.** |
| **Auditoría de accesibilidad** sin incumplimientos críticos | **Cubierta.** axe-core sobre WCAG 2.2 A y AA en 13 pantallas, en español y en inglés: cero violaciones |
| **CI** completo antes de la demostración | **Cubierto.** [`.github/workflows/ci.yml`](.github/workflows/ci.yml): build, lint, análisis de seguridad, migraciones, pruebas, E2E, accesibilidad y carga |

La caracterización en GCP (Entrega 2) es otra medición: Escenario 1 con **9,92 %** de error HTTP. Informe: [`capacity-planning/pruebas_de_carga_entrega2.md`](capacity-planning/pruebas_de_carga_entrega2.md).

```bash
cd frontend && npx playwright install chromium   # solo la primera vez
cd frontend && npm run e2e                       # los nueve flujos y la accesibilidad
```

Las E2E necesitan la plataforma en marcha y levantan un navegador de verdad: no
simulan la API. Las credenciales del administrador salen del `.env` de la raíz
(`ADMIN_EMAIL` y `ADMIN_PASSWORD`, las mismas con las que la API lo siembra al
arrancar); `E2E_ADMIN_EMAIL` y `E2E_ADMIN_PASSWORD` solo hacen falta para
apuntar a otra cuenta, y es lo que hace CI.

Antes de correr la suite entera hay que descomentar
`AUTH_RATE_LIMIT_PER_MINUTE=300` en el `.env` y reiniciar la API
(`docker compose up -d api`). Toda la suite sale de una misma IP y con el valor
de producción (10) las pruebas se ahogan entre ellas: el síntoma son veintitantos
429 que parecen un fallo del producto. Por lo mismo, dos ejecuciones seguidas
necesitan un minuto de pausa, porque `99-limite-de-tasa` agota el presupuesto a
propósito.

### Por qué Next va en 16 y no en 14

El paso de análisis de seguridad del CI tumbó la rama: `next@14.2.35` arrastra
más de veinte advisories, varios críticos —ejecución remota en el optimizador
de imágenes con AVIF, SSRF en rewrites, envenenamiento de caché en respuestas
de React Server Components, XSS en App Router— y `postcss`, que entra como
dependencia suya, otros cuatro de severidad alta.

No había forma de arreglarlo sin subir de versión mayor: se comprobó que
`15.5.25` todavía deja uno crítico y que solo `16.3.5` los cierra todos. Next
16 acepta React 18, así que el salto no obligó a migrar React. Lo que sí
arrastró fue ESLint 9 con configuración plana, porque `eslint-config-next@16`
lo exige, y la desaparición de `next lint`, que ahora es `eslint .`.

El salto se validó con la suite completa —34 pruebas E2E, la auditoría de
accesibilidad, las 29 unitarias y la compilación—, que es exactamente para lo
que estaba. Ninguna falló.

Dos cosas se corrigieron de paso, porque el episodio las puso a la vista:

- **El Dockerfile del frontend ignoraba el lockfile** (`COPY package.json` y
  `npm install`), así que la imagen desplegada resolvía versiones frescas y
  podía no ser la que validaron las pruebas. Ahora copia `package-lock.json` y
  usa `npm ci`.
- **`next` pasa a `^16.3.5` en vez de un pin exacto.** Un pin exacto es
  justamente cómo `14.2.35` se quedó quieto mientras acumulaba advisories; con
  el lockfile y `npm ci`, la reproducibilidad no depende de congelar el rango.

Para que no vuelva a pasar, `.github/dependabot.yml` vigila npm, Go, las
imágenes base de los contenedores y las propias acciones del pipeline. Los
parches y las versiones menores llegan agrupados en un PR semanal; las mayores
van sueltas y **no se ignoran**, precisamente porque la corrección de estos
advisories era una mayor.

Falta un paso que no se puede dar desde el repositorio: encender
**Dependabot alerts** y **Dependabot security updates** en
Settings → Code security. El archivo configura las actualizaciones de versión;
las de seguridad son las que avisan en cuanto aparece un advisory, sin esperar
al lunes.

### Lo que encontraron estas pruebas

No son decorativas. En la primera pasada destaparon tres defectos que ni las
259 pruebas de backend ni las 29 de frontend podían ver, porque ninguna
cruzaba la frontera entre el navegador y la API:

- **Un profesor no podía añadir ningún recurso.** El editor mandaba el cuerpo
  en PascalCase (`Type`, `Title`) y la API lo declara en snake_case, así que
  toda creación de recurso respondía 400. Es el flujo central de la autoría, y
  estaba roto. Las pruebas de backend no lo veían porque llaman a la API con
  el cuerpo correcto; las de frontend, porque solo cubren la conversión de
  Markdown.
- **La casilla de «opción correcta» de un quiz no tenía etiqueta.** Un profesor
  que redacte con lector de pantalla no podía saber cuál de las casillas marca
  la respuesta buena. axe lo clasifica como crítico.
- **Contraste insuficiente** en el botón de mostrar contraseña: 3,67:1 sobre
  blanco, por debajo del 4,5:1 que exige WCAG 2.2 AA.

Los tres están corregidos, y cada uno tiene ahora una prueba que falla si
vuelve.

## Versionado de datos

Queda `data/` con su `.gitignore` heredado del repositorio original, que
reservaba el directorio para conjuntos de datos versionados con
[DVC](https://dvc.org). La configuración de DVC ya no está, así que hoy es solo
un directorio reservado, puede eliminarse sin afectar a la aplicación.