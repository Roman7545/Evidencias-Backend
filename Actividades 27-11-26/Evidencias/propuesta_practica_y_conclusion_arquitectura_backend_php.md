# Ejercicio Práctico: Propuesta de Arquitectura para un Sistema de Administración de Usuarios

## 1. Descripción breve de la aplicación y sus funcionalidades

**UserCore API** es un servicio backend RESTful desarrollado en **PHP 8.3** diseñado para gestionar el ciclo de vida, perfiles y control de acceso de usuarios dentro de una plataforma web o móvil.

### Funcionalidades principales:

* **Registro de usuarios:** Creación de nuevas cuentas con validación estricta de datos de entrada y encriptación unidireccional de contraseñas (`password_hash` con `PASSWORD_BCRYPT`).

* **Autenticación y autorización:** Inicio de sesión mediante credenciales y emisión de tokens **JWT** (*JSON Web Tokens*) para proteger rutas privadas.

* **Consulta de usuarios:** Obtención del perfil del usuario autenticado y listado paginado/filtrado de cuentas registradas (restringido a roles administrativos).

* **Actualización de perfiles:** Edición de datos personales (nombre, correo, rol) y cambio seguro de contraseña.

* **Desactivación o eliminación lógica (*Soft Delete*):** Inhabilitación de cuentas sin destruir el historial referencial en la base de datos.

## 2. Tipo de arquitectura seleccionado y justificación

* **Arquitectura seleccionada:** **Arquitectura Monolítica Modular en Capas (*Layered Architecture*)** bajo un modelo **Cliente-Servidor**, ejecutada dentro de contenedores Docker.

* **Justificación de la elección:**

  1. **Adecuación al alcance del dominio:** Al tratarse de un sistema enfocado en un dominio acotado (administración de usuarios e identidad) con un número manejable de entidades, una arquitectura de microservicios agregaría complejidad innecesaria en red, latencia y orquestación.

  2. **Separación clara de responsabilidades:** Organizar el backend en capas (Presentación, Lógica de Negocio y Acceso a Datos) evita mezclar el manejo del protocolo HTTP con reglas de seguridad o consultas SQL.

  3. **Facilidad de mantenimiento y pruebas:** Permite probar la lógica de negocio de manera aislada con PHPUnit y reemplazar componentes técnicos (como cambiar el motor de base de datos o agregar caché) sin reescribir las rutas ni los controladores.

  4. **Escalabilidad pragmática:** Al ser una API sin estado (*stateless* mediante JWT), puede escalarse horizontalmente levantando múltiples réplicas del contenedor PHP-FPM detrás de Nginx cuando aumente el tráfico.

## 3. Diagrama de componentes y flujo de comunicación

*(Nota: Este diagrama complementa la versión gráfica actualizada en `diagrama_arquitectura.html`).*

```mermaid
flowchart TB
    Client["Cliente Frontend / API Consumer<br/>(Web · App Móvil · Postman)"]
    
    subgraph Docker["🐳 Entorno Orquestado con Docker Compose (Red Interna)"]
        Nginx["Contenedor 1: Nginx (Reverse Proxy)<br/>Puertos 80 / 443"]
        
        subgraph Backend["Contenedor 2: Backend API (PHP 8.3 + PHP-FPM)"]
            direction TB
            Cap1["1. Capa de Presentación<br/>(Front Controller, Rutas, Middlewares JWT/Errores, Controladores, Validadores)"]
            Cap2["2. Capa de Lógica de Negocio<br/>(UserService / AuthService: Reglas, password_hash, JWT)"]
            Cap3["3. Capa de Acceso a Datos<br/>(UserRepository + Modelos / Entidades + PDO)"]
            
            Cap1 -->|"DTOs / Datos validados"| Cap2
            Cap2 -->|"Entidades de dominio"| Cap3
        end
        
        MySQL[("Contenedor 3: Base de Datos MySQL 8.0<br/>Tabla: users (Puerto 3306)")]
    end

    Client -->|"HTTPS / JSON (REST API)"| Nginx
    Nginx -->|"FastCGI Interno (:9000)"| Cap1
    Cap3 -->|"TCP/IP (:3306) · Driver PDO MySQL"| MySQL
```

## 4. Estructura de carpetas y archivos del proyecto

```text
usercore-backend/
├── docker/
│   ├── Dockerfile                 # Imagen de PHP 8.3-FPM + extensiones (pdo_mysql)
│   └── nginx.conf                 # Configuración del proxy inverso Nginx hacia PHP-FPM
├── public/
│   └── index.php                  # Front Controller (punto único de entrada HTTP)
├── src/
│   ├── Config/
│   │   ├── Settings.php           # Carga de variables de entorno ($_ENV)
│   │   └── Database.php           # Configuración de conexión PDO hacia MySQL
│   ├── Api/
│   │   ├── Routes/
│   │   │   ├── auth_routes.php    # Endpoints públicos de autenticación (/api/v1/auth)
│   │   │   └── user_routes.php    # Endpoints CRUD de usuarios (/api/v1/users)
│   │   ├── Controllers/
│   │   │   ├── AuthController.php # Controlador HTTP para login y tokens
│   │   │   └── UserController.php # Controlador HTTP para gestión de usuarios
│   │   └── Middlewares/
│   │       ├── AuthMiddleware.php # Verificación de firma y expiración de JWT
│   │       └── ErrorHandler.php   # Capturador global de excepciones y respuestas JSON
│   ├── Validators/
│   │   └── UserValidator.php      # Validación de datos de entrada (email, password)
│   ├── Services/
│   │   ├── AuthService.php        # Verificación de credenciales y generación de JWT
│   │   └── UserService.php        # Reglas de negocio (validación de unicidad, hashing)
│   ├── Repositories/
│   │   └── UserRepository.php     # Consultas SQL preparadas (PDO) aisladas hacia MySQL
│   └── Models/
│       └── User.php               # Entidad / DTO que representa la tabla `users`
├── tests/
│   ├── Unit/
│   │   └── UserServiceTest.php    # Pruebas unitarias de reglas de negocio (PHPUnit)
│   └── Integration/
│       └── UserApiTest.php        # Pruebas de integración de endpoints HTTP
├── vendor/                        # Dependencias instaladas por Composer (ignorado en Git)
├── .env.example                   # Plantilla documentada de variables de entorno
├── .gitignore                     # Exclusión de .env, vendor/ y archivos temporales
├── composer.json                  # Dependencias (firebase/php-jwt, vlucas/phpdotenv) y PSR-4
└── docker-compose.yml             # Orquestación de Nginx + PHP-FPM + MySQL
```

## 5. Descripción de la responsabilidad de cada componente

| Componente / Carpeta | Responsabilidad Principal |
| :--- | :--- |
| **`docker/nginx.conf`** | Actúa como puerta de entrada única al sistema. Recibe las peticiones HTTP/HTTPS externas, gestiona cabeceras de seguridad y reenvía las solicitudes PHP mediante FastCGI al contenedor PHP-FPM (`:9000`). |
| **`public/index.php`** | *Front Controller* de la aplicación. Inicializa el *autoloader* de Composer (`PSR-4`), carga las variables de entorno, registra el manejador global de errores y despacha la petición al enrutador. |
| **`src/Config/`** | Centraliza la lectura de variables de entorno (`.env`) para evitar credenciales expuestas en el código y administra la conexión persistente PDO hacia MySQL. |
| **`src/Api/Routes/`** | Define las rutas URL y métodos HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), enlazando cada endpoint con su controlador correspondiente. |
| **`src/Api/Middlewares/`** | Intercepta el flujo de las solicitudes para validar tokens JWT en rutas protegidas (`AuthMiddleware.php`) y captura cualquier excepción no controlada para devolver respuestas HTTP estandarizadas (`ErrorHandler.php`). |
| **`src/Validators/`** | Define las reglas de validación de entrada. Comprueba tipos, formatos de correo electrónico y longitud de contraseñas antes de que los datos lleguen al servicio. |
| **`src/Api/Controllers/`** | Traduce el contexto HTTP (cuerpo JSON, parámetros de ruta) en llamadas hacia la capa de servicios y construye la respuesta HTTP con el código de estado adecuado (`200`, `201`, `400`). |
| **`src/Services/`** | Contiene el núcleo de las reglas de negocio: verifica que no existan correos duplicados, aplica algoritmos de *hashing* (`password_hash`) a las contraseñas y coordina los procesos internos. |
| **`src/Repositories/`** | Abstrae el acceso a datos. Ejecuta las consultas SQL preparadas mediante **PDO**, aislando al resto de la aplicación de los detalles de la base de datos. |
| **`src/Models/`** | Representa la estructura de datos de la tabla `users` de MySQL mediante objetos PHP tipados, facilitando el mapeo limpio entre filas de base de datos y respuestas JSON. |

## 6. Tecnologías y herramientas utilizadas

* **Lenguaje y Gestor de Dependencias:** **PHP 8.3** junto con **Composer** (utilizando el estándar de autocarga `PSR-4` para una organización limpia de clases y espacios de nombres).

* **Base de Datos Relacional:** **MySQL 8.0** para garantizar integridad referencial, consistencia transaccional (ACID) e indexación eficiente de correos electrónicos e identificadores.

* **Acceso a Datos:** **PDO (*PHP Data Objects*)** con extensión `pdo_mysql` y consultas preparadas (`prepare` / `execute`) para prevenir inyecciones SQL.

* **Seguridad y Criptografía:** Función nativa `password_hash()` con algoritmo `PASSWORD_BCRYPT` para almacenar contraseñas cifradas con *salt*, `vlucas/phpdotenv` para gestión de entorno y `firebase/php-jwt` para sesiones sin estado.

* **Servidor Web y Contenedores:** **Nginx** conectado vía FastCGI a **PHP-FPM**; **Docker** y **Docker Compose** para empaquetar e interconectar los servicios de forma reproducible.

* **Control de Versiones y Pruebas:** **Git** y **GitHub** para control de código fuente; **Postman** y **PHPUnit** para pruebas funcionales y automatizadas de los endpoints.

## 7. Ejemplo del recorrido de una solicitud para registrar un usuario

A continuación se detalla paso a paso el flujo completo desde que un cliente solicita crear una cuenta hasta que el registro queda almacenado en **MySQL**:

1. **Envío de la solicitud (Cliente):**
   El cliente envía una petición `POST /api/v1/users` con cabecera `Content-Type: application/json`:

   ```json
   {
     "nombre": "Carlos Méndez",
     "email": "carlos.mendez@correo.com",
     "password": "PasswordSegura2026!"
   }
   ```

2. **Recepción y enrutamiento externo (Nginx → PHP-FPM):**
   Nginx recibe la solicitud en el puerto `80/443`, verifica las cabeceras HTTP y la reenvía por protocolo FastCGI en la red interna de Docker al contenedor `php-fpm` en el puerto `9000`, ejecutando `public/index.php`.

3. **Enrutamiento interno y validación (`user_routes.php` + `UserValidator.php`):**
   El enrutador dirige la petición hacia `UserController::register()`. Antes de procesar, `UserValidator::validateCreate($payload)` verifica que el JSON sea válido, que `nombre` no esté vacío, que `email` tenga formato válido y que `password` tenga mínimo 8 caracteres. *Si algún dato es inválido, se detiene el flujo y responde `422 Unprocessable Entity`.*

4. **Orquestación HTTP (`UserController.php`):**
   El controlador recibe el arreglo de datos ya validado y delega la operación llamando a `$this->userService->createUser($validatedData)`.

5. **Ejecución de reglas de negocio (`UserService.php`):**

   * Solicita al repositorio verificar mediante `findByEmail('carlos.mendez@correo.com')` si el correo ya está registrado. Si existe, lanza una excepción controlada `EmailAlreadyRegisteredException` (que `ErrorHandler` convierte en un HTTP `409 Conflict`).

   * Transforma `"PasswordSegura2026!"` en un hash irreversible mediante `password_hash($password, PASSWORD_BCRYPT)` (ejemplo: `$2y$10$eImiTXuWVxfM37uY4JANjQ...`).

6. **Persistencia en base de datos (`UserRepository.php` + `Database.php`):**
   El repositorio obtiene la conexión PDO y ejecuta la sentencia SQL parametrizada hacia el contenedor de **MySQL** a través del puerto TCP `3306`:

   ```sql
   INSERT INTO users (nombre, email, password_hash, activo, creado_en)
   VALUES (:nombre, :email, :password_hash, 1, NOW());
   ```

7. **Confirmación en MySQL:**
   MySQL valida la restricción `UNIQUE` del correo, escribe el registro en disco, obtiene el identificador autoincremental generado (`$pdo->lastInsertId()` → `105`) y confirma la transacción.

8. **Construcción de la respuesta HTTP:**
   El repositorio devuelve la entidad `User` creada al servicio y este al controlador. El controlador serializa el resultado a JSON (omitiendo campos sensibles para **nunca devolver el `password_hash`**) y responde al cliente con estado HTTP **`201 Created`**:

   ```json
   {
     "id": 105,
     "nombre": "Carlos Méndez",
     "email": "carlos.mendez@correo.com",
     "activo": true,
     "creado_en": "2026-11-27T09:50:00Z"
   }
   ```

## Conclusión

Para un proyecto real en producción —como una plataforma empresarial, sistema académico o aplicación comercial de mediana escala— implementaría una **Arquitectura Monolítica Modular en Capas** desplegada mediante contenedores **Docker**.

Esta decisión equilibra rigor técnico con eficiencia operativa: permite construir, depurar y desplegar el producto de manera ágil desde el inicio sin asumir la sobrecarga de infraestructura, latencia de red y complejidad de transacciones distribuidas que exigen los microservicios. Al mismo tiempo, mantener una separación estricta entre la capa HTTP (rutas y controladores), la lógica de negocio (servicios) y el acceso a datos (repositorios) garantiza que el código sea limpio, fácil de probar y escalable horizontalmente detrás de un servidor Nginx conforme crezca la demanda de usuarios.

## Guía rápida para integrar tus Evidencias

Para cumplir con el entregable final de evidencias en tu documento:

1. **Captura del diagrama:** Abre el archivo `diagrama_arquitectura.html` actualizado, haz clic en **"Descargar como Imagen PNG"** e inserta esa imagen en la sección 3 de tu entrega.

2. **Captura de la estructura:** Toma una captura de pantalla del árbol de carpetas de la sección 4 (o créalo localmente en VS Code y captura el explorador de archivos) para anexarlo como evidencia visual de la organización del proyecto.