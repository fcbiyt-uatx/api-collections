# content-manager

Endpoints confirmados del Módulo 2 de ThesisFlow (contrato de API v0.2).

## Antes de probar

1. Levanta el infra (`docker compose up -d` en `ThesisFlow-Infra`: Postgres en 5443 y el procesador en 8000) y el GitLab local (8081).
   Tras actualizar el código del procesador, reconstrúyelo: `docker compose up -d --build python-processor`.
2. Arranca el backend desde su carpeta raíz (`mvn spring-boot:run`); lee su configuración de `.env`.
3. En Bruno, selecciona el entorno `local` y comprueba **Servicio → Health**: debe responder `UP`.

## Flujo para probar con archivos reales

En cada petición con carga (**Crear proyecto**, **Abrir propuesta**, **Registrar modificación** y las de **Utilidades**), elige tu archivo en
la pestaña Body, campo `originals` (o `file`): un `.docx` suelto o el `.zip` de un proyecto LaTeX. No hagas commit de la ruta del archivo elegido.

| Paso | Petición | Qué guarda para las siguientes |
|---|---|---|
| 1 | Proyectos → Crear proyecto | `projectId`, `modificationId`, `baselineModificationId` |
| 2 | Propuestas de cambio → Abrir propuesta | `changeRequestId`, `modificationId`, `baseModificationId` |
| 3 | Propuestas de cambio → Registrar modificación (opcional, repetible) | `iterationId`, `modificationId` |
| 4 | Contenido → Baseline / Documento / Originales / Imagen | `mediaName` (la primera imagen del MDX) |
| 5 | Contenido → Comparar modificaciones | `comparisonEtag` |
| 6 | Propuestas de cambio → Consolidar **o** Descartar | Consolidar guarda `baselineModificationId` |

Esos ids son variables temporales: se pierden al cerrar Bruno.

- **Una sola propuesta activa por proyecto.** Para abrir otra, consolida o descarta la anterior y ejecuta *Ayudas → Nuevo changeRequestId*.
  Para otro proyecto, *Ayudas → Nuevo projectId*.
- **Consolidar tarda** hasta ~30 s (GitLab necesita ~10 s para marcar la propuesta como fusionable) y crear un proyecto puede tardar ~20 s
  la primera vez: si la petición se corta, revisa el *timeout* de la petición (pestaña Settings) y el de las preferencias de Bruno.
- **Idempotencia:** reenviar *Crear proyecto* o *Abrir propuesta* con los mismos ids devuelve la respuesta original sin crear nada.
  En *Registrar modificación* pon la variable de colección `reuseIterationId` en `true` para repetir la misma `Idempotency-Key` (no subas ese cambio).
- **Baseline (extensión al contrato):** *Contenido → Baseline: MDX de main* y *Baseline: originales de main* devuelven lo último aprobado (el `.mdx` y el `.docx`/`.zip`) sin necesidad de conocer su `modificationId`; una propuesta abierta no lo cambia, solo consolidar. `X-Modification-Id` dice qué modificación es, y con `If-None-Match` responde 304 si no cambió.
- **Imágenes y originales:** para guardar el archivo, descarga la respuesta desde el panel de respuesta.
- **Matriz de cambios (provisional):** *Comparar modificaciones* devuelve los bloques que cambiaron entre la base de la propuesta y su
  última carga, calculados con el comparador del visor del Módulo 1. Usa archivos distintos al crear el proyecto y al abrir la propuesta.
- El MDX que genera el procesador cumple el contrato de formato MDX v1.2; la utilidad *Convertir y validar MDX* muestra lo que detecte el
  validador de M1. Los proyectos creados con la versión anterior del conversor conservan el formato viejo: para probar la comparación crea
  un proyecto nuevo.

## No incluido

La estructura definitiva de la matriz de cambios (#21), el PDF y eliminar proyecto (v1.0).
