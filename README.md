# Maktub — Tienda online + API común

Esto es el proyecto de **Puesta en Producción Segura (UT1)**. Se trata de una tienda online de ropa y complementos hecha con **Laravel 12** y **SQLite**, que además incluye la **API común** de seis rutas, un cliente web estático y una batería de pruebas automáticas con **PHPUnit**.

> **Equipo:** Rafa · Nacho · Víctor · Darío · Daniel
>
> El proyecto está adaptado de la tienda del curso anterior. Hemos actualizado la autoría y la documentación a los cinco miembros actuales del grupo.

---

## Tecnologías y versiones

Como se puede ver en la tabla, cada capa tiene su herramienta y su versión concreta:

| Capa | Tecnología / versión |
|---|---|
| Lenguaje del servidor | PHP 8.3.36 (compatible con PHP 8.2+) |
| Framework | Laravel 12.72.0 |
| Base de datos | SQLite 3 (`database/database.sqlite`) |
| Pruebas | PHPUnit 11.5 (integrado en Laravel) |
| Cliente web | HTML5 + CSS3 + JavaScript vanilla (`fetch`) |
| Contenedor | Docker + Docker Compose (Laravel Sail runtime 8.5) |
| Servidor local | `php artisan serve --port=8080` |
| Servidor en contenedor | Apache del runtime Sail, publicado en el puerto **8080** |

Antes de seguir, conviene tener claros algunos términos. **Laravel** es el framework de PHP que se encarga de gestionar las rutas, la base de datos y las vistas. **SQLite** es un sistema de bases de datos integrado en un solo fichero, que utilizamos para guardar todos los datos de la aplicación. **PHPUnit** es la herramienta de pruebas que permite comprobar de forma automática que la API responde como esperamos.

---

## Funcionalidades

En este apartado se permite ver todo lo que hace la aplicación, separado por partes.

### Tienda web (Blade)

La tienda está hecha con **Blade**, el motor de plantillas de Laravel, que se encarga de generar el HTML con los datos de la base de datos. Lo que hace esta parte es:

- **Página de inicio:** nos muestra los productos destacados por género.
- **Catálogo:** permite filtrar los productos por género y categoría.
- **Ficha de producto:** nos muestra las imágenes, las tallas y el stock de cada producto.
- **Cuenta de cliente:** permite registrarse, iniciar sesión, usar el carrito, aplicar descuentos, pagar y consultar el historial de pedidos.
- **Panel de administración:** gestiona los pedidos, el stock y los usuarios.

Esto facilita la gestión de la tienda, ya que el administrador puede controlar todo desde el mismo panel.

### API común (JSON)

La API es la parte que permite que otros programas consulten y modifiquen los datos. Todas las respuestas van en **JSON**, un formato de texto sencillo que se usa para intercambiar datos entre aplicaciones. En este apartado se permite:

- **Registro y login:** crear una cuenta e iniciar sesión para obtener un token.
- **CRUD de elementos privados:** CRUD significa crear, leer, actualizar y borrar. Cada usuario puede listar, crear, modificar y borrar sus propios elementos.
- **Aislamiento total entre usuarios:** cada uno solo ve y modifica lo suyo.
- **Logout:** ruta extra que se encarga de invalidar el token.

### Cliente web estático

El cliente estático es una página que consume la API sin necesidad de recargar la tienda. Lo que hace esta parte es:

- **`public/cliente/index.html`:** permite registro, login, logout y CRUD de elementos.
- **Comunicación con la API:** usa `fetch`, que es la función de JavaScript para hacer peticiones HTTP, junto con `Content-Type: application/json` y `JSON.stringify`.
- **Pintado seguro:** pinta los datos con `textContent` (nunca `innerHTML`) para evitar **XSS**, que es un tipo de ataque en el que se inyecta código en la página.
- **Diseño adaptable:** se ve bien a **360 px** de ancho (móvil) y en escritorio.

Así es más fácil probar la API desde el navegador, sin tener que usar `curl` ni otra herramienta.

---

## API común

Laravel añade el prefijo **`/api`** de forma automática, por eso las rutas de la tabla se escriben sin él. Todas las respuestas son JSON.

| Método | Ruta | Autenticación | Códigos esperados |
|---|---|---|---|
| `POST` | `/api/register` | No | `201` creado, `400` datos no válidos, `409` ya existe |
| `POST` | `/api/login` | No | `200` correcto, `401` credenciales no válidas |
| `GET` | `/api/items` | Token Bearer | `200`, `401` sin sesión |
| `POST` | `/api/items` | Token Bearer | `201`, `400` datos no válidos, `401` sin sesión |
| `PUT` | `/api/items/{id}` | Token Bearer | `200`, `400`, `401`, `403`/`404` si es de otro o no existe |
| `DELETE` | `/api/items/{id}` | Token Bearer | `204`, `401`, `403`/`404` si es de otro o no existe |
| `POST` | `/api/logout` | Token Bearer | `204` (ruta extra para cerrar sesión) |

### Campos admitidos

En este apartado se permite ver los campos que acepta cada ruta y sus límites:

- **Registro/login:** `username` y `password`. También se aceptan los alias `usuario` y `clave` para mantener compatibilidad con los ejemplos de la guía de inicio.
- **Elementos:** `title` y `text`. También se aceptan `titulo` y `texto`.
- **Longitudes máximas:** `username` 50 caracteres, `password` 100 (mínimo 8), `title` 100 y `text` 1000.

### Credencial de sesión elegida

He elegido un **token opaco Bearer** en lugar de una cookie de sesión. Un token es una cadena aleatoria que identifica al usuario, y Bearer indica que se envía en la cabecera de cada petición. El funcionamiento es este:

1. `POST /api/login` devuelve un token de 64 caracteres hexadecimales (256 bits de entropía, generado con `random_bytes(32)`).
2. El cliente lo envía en cada petición protegida:

   ```http
   Authorization: Bearer <token>
   ```

3. En la tabla `api_tokens` **solo se guarda el hash SHA-256** del token, nunca el token en claro. El hash es una huella digital que no se puede revertir, así que si alguien obtiene la base de datos no puede reutilizar los tokens. El token caduca a los **7 días** y `POST /api/logout` lo elimina.
4. El cliente estático guarda el token en `localStorage` y lo elimina al cerrar sesión.

Esta elección evita depender de cookies y de **CSRF** en la API, que es un ataque que aprovecha la sesión del usuario para enviar peticiones sin su permiso. Además, permite que el cliente estático funcione igual en local y dentro del contenedor. El riesgo de XSS se reduce usando `textContent` para todos los datos que vienen del servidor.

### Ejemplos rápidos

Estos comandos permiten probar la API desde la terminal con **curl**, una herramienta que se encarga de hacer peticiones HTTP:

```bash
# Registro
curl -X POST http://localhost:8080/api/register \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"username":"ana","password":"Clave-1234"}'

# Login (guarda el token de la respuesta)
curl -X POST http://localhost:8080/api/login \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"username":"ana","password":"Clave-1234"}'

# Listar mis elementos
curl http://localhost:8080/api/items \
  -H "Accept: application/json" \
  -H "Authorization: Bearer TOKEN"

# Crear un elemento
curl -X POST http://localhost:8080/api/items \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{"title":"Mi elemento","text":"Texto del elemento"}'
```

> **Importante:** la validación se hace a mano con `Validator::make()` para devolver **`400`** en los datos inválidos. La validación automática de Laravel devolvería `422`, que no forma parte de la API común.

---

## Seguridad: riesgos de PHP/Laravel y mitigaciones

En esta tabla se recogen los riesgos principales y cómo los hemos mitigado en Maktub:

| Riesgo | Cómo se ha mitigado en Maktub |
|---|---|
| **Inyección SQL** | Usamos Eloquent y Query Builder, que generan consultas preparadas con parámetros. No concatenamos datos del usuario en SQL. Las migraciones definen las tablas y sus restricciones. |
| **XSS (Cross-Site Scripting)** | Blade escapa automáticamente con `{{ }}`. El cliente estático usa `textContent` y `createElement`, nunca `innerHTML`, para pintar los datos de la API. |
| **CSRF** | Los formularios web de Laravel llevan `@csrf`. La API no usa cookies de sesión, ya que autentica con `Authorization: Bearer`, así que no es vulnerable a CSRF basado en cookies. |
| **Contraseñas en claro** | Usamos `Hash::make()` (bcrypt, coste 12) y el cast `hashed` del modelo `User`. La contraseña está en `$hidden` y nunca se devuelve en JSON. |
| **Asignación masiva** | Todos los modelos usan listas blancas `$fillable`; no se usa `$guarded = []`. |
| **Control de acceso roto** | Cada consulta de elementos filtra por `user_id`. Si intentas modificar o borrar un elemento ajeno, la API devuelve `403` (o `404` si no existe). Hay pruebas automáticas que lo verifican. |
| **Fuga de información en errores** | `APP_DEBUG=false`; además, un manejador de excepciones para `/api/*` devuelve mensajes genéricos en JSON, sin trazas, rutas internas ni SQL. |
| **Robo de credenciales de sesión** | Token aleatorio de 256 bits, guardado solo como hash SHA-256, con caducidad de 7 días e invalidación en el logout. |
| **Fuerza bruta en login/registro** | Limitamos las peticiones con `throttle:60,1`, es decir, 60 intentos por minuto y por IP. |
| **Datos sensibles en el repositorio** | `.env` está ignorado y `.env.example` no contiene claves reales. `.gitignore` excluye `vendor/`, `node_modules/`, `venv/`, `__pycache__/` y `*.sqlite`. |
| **Dependencias desactualizadas** | `composer.lock` fija las versiones y actualizamos el árbol de dependencias (Laravel 12.72.0, Guzzle, Symfony, etc.). `composer audit` no encuentra avisos de seguridad en la fecha de la entrega. Conviene repetirlo en cada fase. |
| **Exposición del contenedor** | El contenedor publica únicamente el puerto 8080. En producción real habría que añadir HTTPS, cabeceras de seguridad y un servidor de base de datos dedicado. |

**Mejoras pendientes para fases posteriores:** CSP estricta, HTTPS obligatorio, rotación de tokens por dispositivo, registro de auditoría y revisión con ASVS/Top Ten (UT3).

---

## Instalación y arranque en el puerto 8080

### Requisitos

Para arrancar el proyecto hay que tener instalado lo siguiente:

| Recurso | Versión |
|---|---|
| PHP | 8.2 o superior, con las extensiones `pdo_sqlite` y `sqlite3` |
| Composer | 2.x |
| Node.js (solo para recompilar assets) | 20 o superior |
| Docker (opcional) | Docker Desktop + Docker Compose |

Comprueba que SQLite está disponible con estos comandos:

```bash
php -m | findstr sqlite     # Windows
php -m | grep sqlite        # Linux/Mac
```

Deben aparecer `pdo_sqlite` y `sqlite3`. Si no aparecen, descomenta `extension=pdo_sqlite` y `extension=sqlite3` en tu `php.ini` y reinicia la terminal.

### Arranque local (sin Docker)

Estos son los pasos que seguimos para arrancar el proyecto en local:

```bash
cd D:\Clase\PPS\Proyecto\Maktub

composer install
copy .env.example .env          # Linux/Mac: cp .env.example .env
php artisan key:generate
php artisan migrate --seed      # crea tablas, admin, productos y usuarios de prueba
php artisan storage:link        # necesario para las imágenes de productos

php artisan serve --port=8080
```

Una vez arrancado, podemos entrar en:

- **Tienda:** <http://localhost:8080>
- **Cliente de la API común:** <http://localhost:8080/cliente/index.html>
- **API:** <http://localhost:8080/api>

### Arranque con Docker (puerto 8080)

**Docker** es la herramienta que permite ejecutar la aplicación dentro de un contenedor, que es un entorno aislado con todo lo necesario para que funcione. **Docker Compose** se encarga de levantar los contenedores definidos en `compose.yaml`:

```bash
cd D:\Clase\PPS\Proyecto\Maktub

copy .env.example .env          # Linux/Mac: cp .env.example .env
php artisan key:generate

docker compose up -d
docker compose exec laravel.test php artisan migrate --seed --force
docker compose exec laravel.test php artisan storage:link
```

La aplicación responde en **<http://localhost:8080>**. El puerto se controla con `APP_PORT=8080` en `.env` y en `compose.yaml` (`'${APP_PORT:-8080}:80'`).

También puedes usar los scripts incluidos:

- `iniciar-docker.bat` (Windows CMD)
- `iniciar-docker.ps1` (PowerShell)

### Persistencia de datos

`compose.yaml` monta el proyecto completo como **volumen bind**, que es un enlace directo entre una carpeta del host y una del contenedor (`.:/var/www/html`). La base de datos `database/database.sqlite` vive en el host, así que **los datos se conservan** al parar o reiniciar el contenedor (`docker compose stop`, `docker compose restart` o `docker compose down`). Solo se pierden si se borra el fichero SQLite a mano.

Los **seeders** son las clases que se encargan de rellenar la base de datos con datos de prueba. Usan `updateOrCreate`, por lo que se pueden ejecutar varias veces sin duplicar usuarios ni elementos.

---

## Usuarios de prueba

La contraseña común para los cinco usuarios de la API es **`Maktub-2026`**, guardada con hash bcrypt en la base de datos.

| Usuario | Contraseña | Elementos propios |
|---|---|---|
| `rafa` | `Maktub-2026` | Chaqueta Maktub Denim · Camiseta algodón orgánico |
| `nacho` | `Maktub-2026` | Sudadera Maktub Logo · Pantalón cargo beige |
| `victor` | `Maktub-2026` | Gorra Maktub · Bufanda de lana |
| `dario` | `Maktub-2026` | Mochila Maktub Urban · Gafas de sol polarizadas |
| `daniel` | `Maktub-2026` | Zapatillas Maktub Street · Cinturón de cuero |

Además, el seeder mantiene el administrador de la tienda web:

| Rol | Email | Contraseña |
|---|---|---|
| Administrador | `admin@tienda.test` | `password` |

> El administrador entra por la tienda web (`/login`), no por la API, ya que su usuario no tiene `username`. Los usuarios de prueba de la API se crean en `ApiDemoSeeder`.

---

## Estructura relevante

El árbol nos muestra los ficheros más importantes del proyecto:

```text
Maktub/
├── app/
│   ├── Http/
│   │   ├── Controllers/Api/
│   │   │   ├── AuthController.php        # register, login, logout
│   │   │   └── ItemController.php        # CRUD de elementos privados
│   │   └── Middleware/
│   │       └── AuthenticateApiToken.php  # valida Authorization: Bearer
│   └── Models/
│       ├── Item.php                      # elemento (user_id, title, text)
│       └── ApiToken.php                  # hash del token + caducidad
├── database/
│   ├── migrations/                       # usuarios, items y api_tokens
│   ├── seeders/ApiDemoSeeder.php         # 4 usuarios + 8 elementos de prueba
│   └── database.sqlite                   # BD local (ignorada por Git)
├── public/cliente/                       # cliente estático HTML/CSS/JS
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── routes/
│   ├── api.php                           # 6 rutas de la API común + logout
│   └── web.php                           # tienda web
├── tests/Feature/Api/                    # pruebas automáticas de la API
│   ├── AuthApiTest.php
│   ├── ItemsApiTest.php
│   └── ApiTestHelpers.php
├── PRUEBAS.md                            # plan de pruebas y resultados
├── compose.yaml                          # Docker en el puerto 8080
└── README.md
```

---

## Rutas principales

| Método | URI | Acceso |
|---|---|---|
| `GET` | `/` | Público |
| `GET` | `/catalogo/{genero?}/{categoria?}` | Público |
| `GET` | `/producto/{id}` | Público |
| `GET/POST` | `/login` y `/registro` | Invitados |
| `POST` | `/logout` | Autenticado en la web |
| `GET` | `/cliente/index.html` | Público (cliente estático) |
| `GET/POST` | `/api/register` y `/api/login` | Público (JSON) |
| `GET/POST` | `/api/items` | Token Bearer |
| `PUT/DELETE` | `/api/items/{id}` | Token Bearer |
| `POST` | `/api/logout` | Token Bearer |

---

## Cómo ejecutar las pruebas

Todas las pruebas se ejecutan con **un único comando**:

```bash
php artisan test
```

### Pasos exactos para que otro grupo las repita

1. Instala **PHP 8.2+** con `pdo_sqlite` y `sqlite3` habilitados, y **Composer 2.x**. Comprueba las extensiones:

   ```bash
   php -m | findstr sqlite     # Windows
   php -m | grep sqlite        # Linux/Mac
   ```

2. Clona o entra en el proyecto:

   ```bash
   cd D:\Clase\PPS\Proyecto\Maktub
   ```

3. Instala las dependencias PHP:

   ```bash
   composer install
   ```

4. Si no existe `.env`, créalo y genera la clave:

   ```bash
   copy .env.example .env      # Linux/Mac: cp .env.example .env
   php artisan key:generate
   ```

5. Ejecuta la suite:

   ```bash
   php artisan test
   ```

Resultado esperado:

```text
Tests:    37 passed (147 assertions)
```

Notas:

- `phpunit.xml` configura **SQLite en memoria** (`DB_DATABASE=:memory:`), así que no hace falta migrar ni sembrar la base de datos local antes de probar.
- Cada prueba crea sus propios usuarios con nombres aleatorios únicos y usa `RefreshDatabase`, por lo que **se puede ejecutar muchas veces seguidas** sin que falle por «usuario ya existe».
- Todas las peticiones de prueba envían `Accept: application/json`.
- También se puede usar `composer test`, que limpia la caché de configuración y ejecuta `php artisan test`.
- Para ejecutar solo un grupo: `php artisan test --filter=ItemsApiTest`.

El detalle de cada caso (entrada, resultado esperado, qué comprueba y resultado obtenido) está en **[`PRUEBAS.md`](PRUEBAS.md)**.

---

## Resumen del plan de pruebas

`PRUEBAS.md` cubre lo siguiente:

- Las seis rutas de la API con casos correctos.
- Valores límite: `username` de 50/51 caracteres, `title` de 100/101 y `text` de 1000/1001.
- Datos no válidos: campos vacíos, tipos incorrectos, textos demasiado largos, registro duplicado (`409`) y login incorrecto (`401`).
- Acceso ajeno: un usuario intenta ver, modificar y borrar elementos de otro (`403`/`404`).
- Rutas de elementos sin sesión (`401`).
- Comprobación de que los errores no incluyen trazas, rutas internas ni SQL.

---

## Solución de problemas

| Problema | Solución |
|---|---|
| `could not find driver` (SQLite) | Habilita `extension=pdo_sqlite` y `extension=sqlite3` en `php.ini`. |
| `No application encryption key` | Ejecuta `php artisan key:generate`. |
| Las imágenes de productos no se ven | Ejecuta `php artisan storage:link`. |
| El puerto 8080 está ocupado | Para el proceso que lo usa o cambia `APP_PORT` (Docker) / `--port` (artisan). |
| Cambios de configuración no se aplican | Ejecuta `php artisan config:clear`. |
| Docker no arranca | Comprueba que Docker Desktop está abierto y ejecuta `docker compose config` para validar el YAML. |

---

## Licencia y autoría

Proyecto académico de **Puesta en Producción Segura**. Licencia MIT.

**Autores:** Rafa · Nacho · Víctor · Darío · Daniel.
