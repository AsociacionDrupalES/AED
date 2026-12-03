# Web de la Asociación Española de Drupal

Código de [asociaciondrupal.es](https://asociaciondrupal.es). El entorno local
funciona con [DDEV](https://ddev.com).

## Requisitos

- [DDEV](https://ddev.readthedocs.io/en/stable/users/install/) y un proveedor
  de Docker (Docker Desktop, OrbStack, Colima…).
- Una copia de la base de datos (ver más abajo).

## Base de datos

El sitio no se puede instalar desde cero: **necesitas una copia de la base de
datos** para trabajar en local.

La base de datos no se incluye en el repositorio. Para conseguir una copia,
pídesela a un miembro de la AED. Recibirás un fichero `.sql.gz` ya anonimizado.

Guárdalo, por ejemplo, en `UTIL/aed.sql.gz`. Los ficheros `*.sql` y `*.sql.gz`
están en `.gitignore`, así que nunca se subirán al repositorio: **no los
compartas ni los subas a ningún otro sitio**, ya que contienen datos de la
asociación.

## Puesta en marcha

```shell
# Arrancar el proyecto e instalar dependencias.
ddev start
ddev composer install

# Importar la base de datos.
ddev import-db --file=UTIL/aed.sql.gz

# Ejecutar actualizaciones pendientes e importar la configuración del código.
ddev drush deploy

# Acceder al sitio como administrador.
ddev drush uli
```

El sitio queda disponible en <https://aed.ddev.site>.

### Imágenes y ficheros

Los ficheros subidos (`web/sites/default/files`) no están en el repositorio.
Para cargarlos bajo demanda desde producción, activa Stage File Proxy (está
excluido de la configuración exportada, así que no afecta a producción):

```shell
ddev drush -y en stage_file_proxy
ddev drush -y cset stage_file_proxy.settings origin https://asociaciondrupal.es
```

### Ajustes locales

Si necesitas ajustes propios, crea `web/sites/default/settings.local.php`
(está en `.gitignore`). Tienes un ejemplo en `UTIL/example.settings.local.php`.
No hace falta configurar la conexión a la base de datos: DDEV la gestiona en
`settings.ddev.php`.

## Compilar CSS

El tema personalizado está en `web/themes/custom/aed_th`. Para compilar el CSS:

```shell
ddev composer compile-css
```

## Configuración

La configuración se guarda en `config/sync`. Tras hacer cambios en la
interfaz, expórtalos y súbelos junto con el código:

```shell
ddev drush cex
```

## Cómo contribuir

Cualquiera que tenga un momento puede contribuir. En
[las issues del repositorio](https://github.com/AsociacionDrupalES/AED/issues)
están las tareas pendientes. Si quieres hacer alguna, pídela con un comentario,
haz un fork del repositorio y abre un pull request.

- Flujo de trabajo con Git: [GitHub flow](https://docs.github.com/es/get-started/using-github/github-flow).
- Rama principal y de producción: `master`. Crea tu rama a partir de `master`
  y abre el pull request contra ella.

Si tienes dudas, consulta la
[guía paso a paso para contribuir a la web de la AED](https://github.com/AsociacionDrupalES/AED/wiki/Gu%C3%ADa-paso-a-paso-para-contribuir-a-la-web-de-la-AED).
