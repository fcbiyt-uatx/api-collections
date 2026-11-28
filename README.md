# api-collections

Colecciones de [Bruno](https://www.usebruno.com/) de las APIs del equipo, versionadas con git.

## Estructura

```text
workspace.yml        Espacio de trabajo que agrupa las colecciones
collections/
  content-manager/   ThesisFlow · Content Manager (Módulo 2, contrato v0.2)
    environments/    Entornos (local)
```

| Colección | Servicio | Repositorio del código |
|---|---|---|
| `content-manager` | Backend de contenido (8080) y procesador (8000) | `fcbiyt-uatx/thesisflow-backend` |

## Empezar

1. Instala Bruno 4.4 o posterior (las colecciones usan el formato OpenCollection YAML).
2. Clona el repositorio:

   ```bash
   git clone https://github.com/fcbiyt-uatx/api-collections.git
   ```

3. En Bruno, abre como espacio de trabajo la carpeta clonada (la que contiene `workspace.yml`). Si prefieres una sola colección, abre su carpeta dentro de `collections/`.
4. Selecciona el entorno `local`.
5. Levanta los servicios (consulta el README del repositorio del código) y prueba **Servicio → Health**.

## Colaborar

1. Actualiza `main` y crea una rama: `git switch -c feat/nombre-del-cambio`.
2. Edita en Bruno y revisa el diff antes de hacer commit.
3. Abre un pull request hacia `main`.

Antes de hacer commit:

- **Sin secretos.** No escribas tokens ni contraseñas en la colección ni en los entornos. Márcalos como variable secreta en Bruno o léelos de un `.env` (ignorado por git).
- **Sin rutas locales.** Si adjuntas un archivo en una petición (`originals`, `file`) y la guardas, su ruta queda escrita en el `.yml`. Deja ese campo vacío en el commit.
- **Ids como variables temporales.** Guarda los valores que genera una prueba con `bru.setVar`, no en variables de colección o de entorno.
- **Scripts con la API de Bruno** (`bru`, `res`, `test`, `expect`). Si importas desde Postman, revisa que no quede `pm.*`.

## Agregar una API

1. Crea la colección dentro de `collections/<nombre-del-servicio>/`.
2. Agrégala a `workspace.yml` con ruta relativa:

   ```yaml
   - name: "Nombre visible"
     path: "collections/<nombre-del-servicio>"
   ```

3. Define al menos el entorno `local` y documenta el propósito de la colección en su pestaña de documentación.
4. Añade su fila en la tabla de este README.
