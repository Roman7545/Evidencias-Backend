# Investigación sobre Arquitectura de Software Aplicada al Desarrollo Backend

---

## 1. Fundamentos de arquitectura de software

* **¿Qué es la arquitectura de software?**
  Es la estructura fundamental de un sistema informático. Define sus componentes principales, las relaciones entre ellos, los patrones de comunicación que emplean y las decisiones de diseño de alto nivel que guían su construcción y evolución a lo largo del tiempo.

* **¿Cuál es su propósito dentro de un proyecto?**
  Establecer los cimientos técnicos antes de escribir código masivo para garantizar atributos de calidad (rendimiento, seguridad, disponibilidad, facilidad de prueba), reducir la deuda técnica, facilitar el trabajo en equipo sin colisiones y permitir que el sistema evolucione ante nuevos requerimientos del negocio sin colapsar.

* **¿Qué es un componente y qué es un módulo?**
  * **Componente:** Es una unidad de software física o desplegable e independiente que encapsula un conjunto de funcionalidades y expone interfaces bien definidas para interactuar con otros elementos (por ejemplo, un servicio de autenticación, un contenedor de base de datos o una API de pagos).
  * **Módulo:** Es una unidad lógica de organización a nivel de código fuente que agrupa funciones, clases o archivos relacionados bajo un mismo propósito dentro de un componente (por ejemplo, `user.controller.py` o el paquete `models/`).

* **¿Qué significa separar responsabilidades (*Separation of Concerns - SoC*)?**
  Es el principio de diseño que dicta dividir un programa en secciones distintas, de modo que cada sección aborde una única preocupación o tarea específica (por ejemplo, que el código que valida un formulario HTTP no contenga consultas SQL directas ni reglas de cálculo financiero).

* **¿Qué es la escalabilidad, mantenibilidad y reutilización del código?**
  * **Escalabilidad:** Capacidad del sistema para manejar un crecimiento en la carga de trabajo (más usuarios concurrentes, mayor volumen de datos) de manera eficiente, ya sea aumentando recursos de hardware (*escalado vertical*) o añadiendo más instancias del servidor (*escalado horizontal*).
  * **Mantenibilidad:** Facilidad con la que un sistema puede ser comprendido, corregido ante errores (*bugs*), adaptado a cambios del entorno o mejorado con nuevas funciones sin romper lo que ya funciona.
  * **Reutilización del código:** Capacidad de emplear módulos, funciones o componentes ya desarrollados y probados en distintas partes del mismo sistema o en proyectos diferentes, evitando reescribir lógica idéntica.

* **Diferencia entre arquitectura de software y estructura de carpetas de un proyecto**
  La **arquitectura de software** es el diseño conceptual y lógico que define *cómo interactúan* los componentes, qué reglas de dependencia existen y cómo fluyen los datos. La **estructura de carpetas** es simplemente la organización física de los directorios y archivos en el disco duro; es una manifestación visual que ayuda a reflejar la arquitectura, pero tener carpetas bien nombradas no garantiza una buena arquitectura si el código interno sigue fuertemente acoplado.

---

## 2. Tipos de arquitectura de software

| Tipo de Arquitectura | Funcionamiento y Características | Ventajas | Desventajas | Situaciones de Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Monolítica** | Toda la aplicación (interfaz, lógica de negocio y acceso a datos) se construye, empaqueta y despliega como una única unidad ejecutable sobre un mismo proceso o servidor. | • Desarrollo inicial rápido y sencillo.<br>• Despliegue y pruebas end-to-end simples.<br>• Comunicación interna en memoria (latencia mínima). | • Difícil de escalar partes específicas de forma independiente.<br>• Un fallo crítico puede derribar todo el sistema.<br>• Acoplamiento alto a medida que crece el código. | Startups en etapa temprana (MVP), aplicaciones pequeñas o medianas con equipos de desarrollo reducidos. |
| **En Capas (*N-Tier*)** | Divide el sistema horizontalmente en niveles jerárquicos con roles fijos: **Presentación** (rutas/controladores), **Lógica de Negocio** (servicios) y **Acceso a Datos** (modelos/repositorios). Cada capa solo se comunica con la inmediata inferior. | • Clara separación de responsabilidades.<br>• Fácil de entender, estandarizar y mantener.<br>• Permite cambiar la base de datos sin alterar las rutas. | • Puede generar código repetitivo (*boilerplate*) al pasar datos entre capas.<br>• Si no se controla, puede derivar en una arquitectura "lasaña" rígida. | Aplicaciones empresariales estándar, sistemas CRUD, plataformas administrativas y APIs REST tradicionales. |
| **Cliente-Servidor** | Modelo distribuido donde un **Cliente** (navegador web, app móvil) envía peticiones a través de la red hacia un **Servidor**, el cual procesa la solicitud, consulta recursos y devuelve una respuesta. | • Centralización de datos, seguridad y lógica de negocio.<br>• Múltiples tipos de clientes (web, iOS, Android) consumen el mismo backend. | • El servidor puede convertirse en un cuello de botella o punto único de fallo.<br>• Requiere conectividad de red constante. | Prácticamente cualquier aplicación web moderna, aplicaciones móviles conectadas a internet y sistemas en la nube. |
| **Microservicios** | La aplicación se fragmenta en múltiples servicios pequeños, autónomos y desplegables de forma independiente, cada uno enfocado en un dominio de negocio específico y con su propia base de datos, comunicándose vía HTTP/REST o mensajería. | • Escalabilidad granular (escalas solo el servicio con más tráfico).<br>• Independencia tecnológica (un servicio en Python, otro en Node.js/Go).<br>• Aislamiento de fallos. | • Alta complejidad operativa (orquestación, redes, monitoreo distribuido).<br>• Consistencia de datos difícil de gestionar (transacciones distribuidas). | Sistemas de gran escala con alto tráfico y equipos grandes e independientes (ej. plataformas de streaming, e-commerce masivos). |
| **Hexagonal (Puertos y Adaptadores)** | Coloca la **Lógica de Negocio (Dominio)** en el centro, totalmente aislada del mundo exterior. La comunicación hacia afuera (bases de datos, APIs) y hacia adentro (HTTP, CLI) ocurre mediante **Puertos** (interfaces) y **Adaptadores** (implementaciones concretas). | • Independencia total de frameworks, bases de datos y librerías externas.<br>• Altísima facilidad para pruebas unitarias aisladas. | • Curva de aprendizaje pronunciada.<br>• Requiere escribir muchas interfaces y adaptadores, lo cual es excesivo para proyectos simples. | Sistemas complejos con reglas de negocio críticas y larga vida útil donde se prevé cambiar tecnologías externas en el futuro. |

---

## 3. Arquitectura aplicada al desarrollo backend

### Responsabilidad de cada componente interno

1. **Rutas y Endpoints:** Definen los puntos de entrada públicos de la aplicación (URLs y métodos HTTP como `GET /api/usuarios`) y dirigen cada petición entrante hacia el controlador correspondiente.
2. **Controladores (*Controllers*):** Actúan como intermediarios HTTP. Extraen los datos de la petición (`body`, `params`, `headers`), invocan las validaciones, delegan la ejecución a la capa de servicios y formatean la respuesta HTTP con su código de estado (`200`, `201`, `400`, etc.).
3. **Servicios y Lógica de Negocio (*Services*):** Contienen el núcleo funcional de la aplicación. Aplican las reglas del negocio (ej. verificar si un correo ya está registrado, encriptar contraseñas, calcular totales) sin saber nada sobre protocolos HTTP ni consultas SQL crudas.
4. **Modelos y Acceso a Datos (*Models / Repositories*):** Representan las entidades de la base de datos y encapsulan todas las operaciones de lectura y escritura (consultas SQL o mediante un ORM), aislando el motor de base de datos del resto del código.
5. **Validaciones (*Validators / Schemas*):** Verifican que los datos entrantes cumplan con el formato, tipo, longitud y reglas requeridas antes de llegar a la lógica de negocio, rechazando entradas maliciosas o incompletas.
6. **Manejo de Errores y Excepciones (*Error Handlers / Middlewares*):** Interceptan fallos inesperados o errores controlados en cualquier punto del flujo para evitar que el servidor se detenga, registran el incidente en logs y devuelven respuestas JSON limpias y seguras sin exponer trazas internas del servidor.
7. **Configuración y Variables de Entorno:** Centralizan parámetros sensibles o cambiantes según el entorno (desarrollo, pruebas, producción), como credenciales de base de datos, puertos y llaves secretas, cargándolos desde archivos `.env` o variables del sistema operativo.
8. **Comunicación con Bases de Datos y Servicios Externos:** Módulos o clientes dedicados que gestionan conexiones persistentes (*connection pools*) hacia motores SQL/NoSQL o realizan peticiones HTTP hacia APIs de terceros (pasarelas de pago, envío de correos).

### Ejemplo de organización de un proyecto backend en Python (FastAPI)

```text
backend_usuarios/
├── app/
│   ├── config/
│   │   └── settings.py          # Lectura de variables de entorno (.env)
│   ├── routes/
│   │   └── user_routes.py       # Definición de endpoints (/users)
│   ├── controllers/
│   │   └── user_controller.py   # Manejo de Request y Response HTTP
│   ├── schemas/
│   │   └── user_schema.py       # Validación de datos de entrada/salida (Pydantic)
│   ├── services/
│   │   └── user_service.py      # Lógica de negocio (hash de password, reglas)
│   ├── repositories/
│   │   └── user_repository.py   # Consultas SQL / ORM hacia MySQL
│   ├── models/
│   │   └── user_model.py        # Definición de la tabla/entidad Usuario
│   ├── middlewares/
│   │   └── error_handler.py     # Captura centralizada de excepciones
│   └── database/
│       └── connection.py        # Configuración de conexión y pool a MySQL
├── .env                         # Credenciales locales (ignorado en Git)
├── .gitignore
├── requirements.txt             # Dependencias del proyecto
└── main.py                      # Punto de entrada que inicializa la app
```

---

## 4. Tecnologías y herramientas dentro de una arquitectura

* **PHP y Python:** Lenguajes de programación ejecutados del lado del servidor encargados de implementar toda la lógica del backend (procesamiento de peticiones, reglas de negocio, autenticación y comunicación con bases de datos) mediante frameworks como Laravel/Symfony (PHP) o FastAPI/Django/Flask (Python).
* **MySQL:** Sistema de gestión de bases de datos relacionales (RDBMS). Su función es almacenar, estructurar, indexar y garantizar la integridad transaccional (ACID) de la información persistente del sistema mediante tablas y consultas SQL.
* **Docker y Docker Compose:**
  * **Docker:** Empaqueta la aplicación y todas sus dependencias en **contenedores** aislados y portables, asegurando que el código funcione exactamente igual en la computadora del desarrollador y en el servidor de producción.
  * **Docker Compose:** Herramienta de orquestación local que permite definir y levantar múltiples contenedores conectados entre sí mediante un único archivo `docker-compose.yml` (por ejemplo, levantando simultáneamente el contenedor de Python, el de MySQL y el de Nginx).
* **Git y GitHub:**
  * **Git:** Sistema de control de versiones distribuido que registra el historial de cambios en el código fuente, permitiendo crear ramas (*branches*), revertir errores y fusionar avances.
  * **GitHub:** Plataforma en la nube que aloja repositorios Git para facilitar la colaboración entre desarrolladores, revisión de código (*Pull Requests*) e integración continua.
* **Postman:** Cliente HTTP utilizado durante el desarrollo y pruebas para construir, enviar y automatizar peticiones (`GET`, `POST`, `PUT`, `DELETE`) hacia los endpoints del backend, inspeccionando cabeceras, cuerpos JSON y códigos de respuesta sin necesidad de tener una interfaz gráfica terminada.
* **Apache o Nginx:** Servidores web que actúan como **proxy inverso** y punto de contacto inicial con internet. Reciben las solicitudes HTTP/HTTPS de los clientes, gestionan certificados SSL, sirven archivos estáticos y distribuyen o balancean el tráfico hacia los procesos internos de la aplicación en Python o PHP.

### ¿Cómo se relacionan y trabajan en conjunto?
Durante el desarrollo, los programadores escriben el código del backend en **Python o PHP**, gestionando sus versiones con **Git** y sincronizando el trabajo en **GitHub**. Para ejecutar el entorno sin conflictos de instalación, **Docker Compose** levanta tres contenedores conectados en una red interna: uno con **Nginx** (que recibe el tráfico externo en el puerto 80/443), otro con el código de **Python/PHP** y un tercero con **MySQL** para persistir los datos. Finalmente, los desarrolladores utilizan **Postman** para enviar peticiones HTTP a Nginx, el cual las redirige al backend para procesarlas, consultar MySQL y validar que cada endpoint responda correctamente.

---

## 5. Comunicación entre componentes

* **¿Qué es una API?**
  Una *Application Programming Interface* (Interfaz de Programación de Aplicaciones) es un conjunto de definiciones, contratos y protocolos que permite que dos componentes de software se comuniquen e intercambien datos de forma estandarizada sin conocer la implementación interna del otro.

* **¿Qué es una API REST?**
  Es una API que sigue los principios arquitectónicos *REST (Representational State Transfer)*. Opera sobre el protocolo HTTP, trata los datos como **recursos** identificados por URLs únicas (ej. `/api/productos/15`), es **sin estado (*stateless*)** (cada petición contiene toda la información necesaria para ser entendida sin depender de sesiones previas en memoria del servidor) y utiliza los métodos estándar de HTTP para operar sobre dichos recursos.

* **¿Qué son los métodos HTTP: GET, POST, PUT, PATCH y DELETE?**
  * **GET:** Solicita la representación o consulta de uno o varios recursos sin modificar datos en el servidor.
  * **POST:** Envía datos al servidor para crear un nuevo recurso.
  * **PUT:** Reemplaza por completo un recurso existente con los nuevos datos enviados.
  * **PATCH:** Aplica modificaciones parciales a un recurso existente (solo actualiza los campos enviados).
  * **DELETE:** Elimina un recurso específico identificado por su URL.

* **¿Qué es JSON y por qué se utiliza para intercambiar información?**
  *JSON (JavaScript Object Notation)* es un formato ligero de intercambio de datos basado en texto plano estructurado mediante pares clave-valor y arreglos. Se utiliza como estándar en APIs modernas porque es muy fácil de leer para humanos, ligero en ancho de banda comparado con XML y nativo o directamente parseable en prácticamente todos los lenguajes de programación.

* **¿Cómo se comunica el backend con una base de datos?**
  A través de un protocolo de red específico del motor de base de datos (por ejemplo, el protocolo binario de MySQL en el puerto TCP `3306`) utilizando un **driver o conector** oficial y, frecuentemente, un **ORM** (*Object-Relational Mapping* como SQLAlchemy o Eloquent). El backend abre una conexión autenticada (o toma una de un *pool* de conexiones), envía sentencias SQL parametrizadas y recibe filas de resultados que transforma en objetos del lenguaje.

* **¿Cómo se comunican dos servicios backend?**
  * **Comunicación síncrona:** Un servicio realiza una petición directa al otro y espera su respuesta inmediata mediante APIs **REST (HTTP/JSON)** o **gRPC** (protocolo binario de alto rendimiento).
  * **Comunicación asíncrona:** Un servicio publica un evento o mensaje en un *broker* de mensajería (como **RabbitMQ** o **Apache Kafka**) y otro servicio lo consume y procesa en segundo plano sin bloquear al remitente.

* **¿Qué son las solicitudes y respuestas HTTP?**
  * **Solicitud (*HTTP Request*):** Mensaje enviado por el cliente compuesto por: una línea de petición (método + ruta + versión HTTP), **cabeceras (*Headers*)** con metadatos (tipo de contenido, tokens de autenticación) y un **cuerpo (*Body*)** opcional con los datos en JSON.
  * **Respuesta (*HTTP Response*):** Mensaje devuelto por el servidor compuesto por: un **código de estado** numérico (`200 OK`, `201 Created`, `404 Not Found`, `500 Internal Server Error`), cabeceras de respuesta y un cuerpo con el resultado o mensaje de error en JSON.

### Ejemplo del recorrido completo de una solicitud

1. **Cliente:** Una aplicación web envía una petición `GET /api/usuarios/42` con la cabecera `Accept: application/json`.
2. **Servidor Web (Nginx):** Recibe la petición en el puerto 443 y la reenvía al contenedor del backend en el puerto interno `8000`.
3. **Ruta y Controlador:** El router identifica `/api/usuarios/{id}` y ejecuta `get_user(42)` en el controlador.
4. **Servicio:** El controlador llama a `user_service.find_by_id(42)`, que verifica reglas de acceso.
5. **Repositorio / Base de Datos:** El repositorio ejecuta `SELECT id, nombre, email FROM usuarios WHERE id = 42;` hacia **MySQL** por el puerto `3306`.
6. **Retorno de Datos:** MySQL devuelve el registro encontrado; el repositorio lo convierte en un objeto `Usuario` y lo sube por las capas hasta el controlador.
7. **Respuesta HTTP:** El controlador serializa el objeto a JSON y devuelve una respuesta HTTP `200 OK` con el cuerpo `{"id": 42, "nombre": "Ana López", "email": "ana@ejemplo.com"}` hasta el cliente.

---

## 6. Buenas prácticas de arquitectura

* **Separación de responsabilidades:** Dividir el código en capas o módulos bien delimitados (rutas, controladores, servicios, repositorios) para que cambios en la interfaz HTTP o en la base de datos no afecten las reglas del negocio.
* **Principio de responsabilidad única (*SRP - Single Responsibility Principle*):** Cada clase, módulo o función debe tener una única razón para cambiar, encargándose exclusivamente de una tarea concreta.
* **Evitar duplicar código (*DRY - Don't Repeat Yourself*):** Extraer lógica repetitiva en funciones auxiliares, middlewares o servicios compartidos para que cualquier corrección o mejora se realice en un solo lugar.
* **Organización de archivos y carpetas:** Mantener una estructura coherente, predecible y estandarizada (agrupando por capa técnica o por dominio funcional) con nombres descriptivos que permitan a cualquier desarrollador localizar archivos rápidamente.
* **Manejo centralizado de errores:** Implementar un capturador global de excepciones que intercepte todos los errores, los clasifique (errores de validación, recursos no encontrados, fallos de servidor), registre detalles técnicos en logs internos y entregue mensajes seguros al cliente.
* **Validación de datos:** Nunca confiar en los datos provenientes del cliente; validar tipos, formatos, rangos y sanitizar entradas en el borde de la aplicación antes de ejecutar lógica o consultas SQL (previendo inyecciones SQL y datos corruptos).
* **Uso de variables de entorno para configuraciones sensibles:** Nunca escribir contraseñas, tokens JWT o llaves de API directamente en el código fuente (*hardcoding*). Almacenarlas en variables de entorno (`.env` excluido del repositorio Git).
* **Separación de la lógica de negocio del acceso a datos:** Mantener las consultas SQL/ORM aisladas en repositorios o modelos, permitiendo probar la lógica de negocio sin depender de una base de datos real y facilitando futuras migraciones de motor.
* **Documentación y pruebas del sistema:** Documentar los endpoints (mediante especificaciones OpenAPI/Swagger o colecciones de Postman) y escribir pruebas automatizadas (unitarias para servicios e integración para endpoints) para garantizar la estabilidad ante cambios futuros.

---

## Fuentes de consulta

* Bass, L., Clements, P., & Kazman, R. (2021). *Software Architecture in Practice* (4th ed.). Addison-Wesley Professional.
* Martin, R. C. (2017). *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall.
* Richards, M., & Ford, N. (2020). *Fundamentals of Software Architecture: An Engineering Approach*. O'Reilly Media.
* Fielding, R. T. (2000). *Architectural Styles and the Design of Network-based Software Architectures* (Doctoral dissertation, University of California, Irvine).
* Documentación oficial de FastAPI, Docker Compose y MySQL 8.0.