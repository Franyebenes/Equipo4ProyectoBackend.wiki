En esta página de la wiki, se explicará como se llevó a cabo la implementación de TDD en el proyecto.

# Declaración de uso de IA

Como no somos expertos en el uso de IA, ni sabemos como diseñar los prompts de forma adecuada, se le solicitó a Gemini que generara un prompt por defecto para poder diseñar los tests previos a la implementación del backend de cada HdU.

El prompt para crear el prompt fue el siguiente:

`
Buenas Gemini, estoy desarrollando esta práctica de 4º de ingeniería informática, especialización en ingeniería del software que abarca las asignaturas de Procesos, Gestión de proyectos, Calidad y Seguridad, como puedes ver en el enunciado, una gran parte de la práctica se tiene que desarrollar siguiendo una metodología TDD asistida por IA, yo no sé mucho de prompting, puedes generarme un prompt para que al pasarselo a una IA, adjuntando el enunciado, y la HdU con sus condiciones de aceptación, me devuelva primero un análisis de todos los posibles tests que pueden ser implementados, y a posteriori, el código de esto en Java para ser utilizado con JUnit? 
`

Y el prompt resultante (tras unos cambios marcados en negrita) fue el siguiente:
`
Actúa como un Ingeniero de Software Senior y Arquitecto de Pruebas experto en Java, Spring Framework, MongoDB y en la metodología Test Driven Development (TDD).

Actualmente estoy desarrollando "ESIBuy", una plataforma web de comercio electrónico segura y escalable. El proyecto tiene requisitos estrictos de calidad (cobertura de pruebas mínima del 60%, sin vulnerabilidades críticas, complejidad ciclomática controlada) y de seguridad. Se te ha adjuntado el enunciado de esta.

A continuación, te proporcionaré el contexto general de una Historia de Usuario (HdU) y sus Criterios de Aceptación. 

Tu tarea se divide en dos fases. Debes ejecutar ambas de forma secuencial:

**FASE 1: Análisis de Pruebas (Test Design)**
Antes de escribir ninguna línea de código, analiza la HdU y los criterios de aceptación. Genera una lista exhaustiva de todos los casos de prueba necesarios. Debes incluir:
1. Pruebas de los "Happy Paths" (caminos felices).
2. Pruebas de casos límite (edge cases) y validaciones de errores.
3. Pruebas orientadas a la seguridad (ej. control de acceso mediante el patrón RBAC, validación de inputs para evitar inyecciones, o políticas de contraseñas si aplica a la HdU).
4. Explicación breve de qué componentes deberán ser "mockeados" (ej. repositorios de MongoDB, servicios externos).
**5. Las pruebas deben de ir orientadas a funcionalidades reales de la aplicación, no a comportamientos triviales de los métodos**

**FASE 2: Generación de Código TDD (JUnit)**
Una vez detallado el análisis, genera el código Java correspondiente a los tests utilizando JUnit 5 y Mockito. 
Reglas estrictas para el código:
- Sigue el ciclo de TDD: Escribe los tests de forma que fallen inicialmente (esperando que luego yo implemente la lógica de negocio).
- Usa nombres descriptivos para los métodos de prueba (por ejemplo, el estándar `metodo_estado_resultadoEsperado` o `should_ExpectedBehavior_When_StateUnderTest`).
- Aplica el patrón "Given-When-Then" (Arrange-Act-Assert) dentro de cada test y sepáralo con comentarios.
- Minimiza la repetición de código usando `@BeforeEach` donde sea apropiado.
- NO generes el código de producción (lógica de negocio). Solo los tests.

**Ten en cuenta también que el código va a ser programado en español.**

---
**DATOS DE ENTRADA:**

**Contexto / Arquitectura:** Backend en Java con Spring Boot, base de datos MongoDB.
**Historia de Usuario (HdU):**
[INSERTA AQUÍ EL TÍTULO Y LA DESCRIPCIÓN DE LA HdU. Ej: Como cliente estándar quiero añadir productos al carrito para comprarlos más tarde]

**Criterios de Aceptación:**
[INSERTA AQUÍ LOS CRITERIOS DE ACEPTACIÓN. Ej: 1. Si el producto no tiene stock, debe lanzar una excepción. 2. El cliente debe estar autenticado...]

`


# Sprint 1 
Para el primer Sprint 1 se aplicó en estas 2 Historias de Usuario:

* HdU 2: Registro seguro en la plataforma
* HdU 3: Inicio de sesión

## HdU 2: Registro seguro en la plataforma

Tras leer la HdU, y comprender sus requisitos, se readaptó el prompt original, y se ejecutó en DeepSeek, activando el modo pensamiento profundo, debido a su alta capacidad de generación en versión gratuita, el prompt utilizado fue el siguiente:

`
Actúa como un Ingeniero de Software Senior y Arquitecto de Pruebas experto en Java, Spring Framework, MongoDB y en la metodología Test Driven Development (TDD).

Actualmente estoy desarrollando "ESIBuy", una plataforma web de comercio electrónico segura y escalable. El proyecto tiene requisitos estrictos de calidad (cobertura de pruebas mínima del 60%, sin vulnerabilidades críticas, complejidad ciclomática controlada) y de seguridad. Se te ha adjuntado el enunciado de esta.

A continuación, te proporcionaré el contexto general de una Historia de Usuario (HdU) y sus Criterios de Aceptación. 

Tu tarea se divide en dos fases. Debes ejecutar ambas de forma secuencial:

**FASE 1: Análisis de Pruebas (Test Design)**
Antes de escribir ninguna línea de código, analiza la HdU y los criterios de aceptación. Genera una lista exhaustiva de todos los casos de prueba necesarios para cubrir las necesidades de la HdU. Debes incluir:
1. Pruebas de los "Happy Paths" (caminos felices).
2. Pruebas de casos límite (edge cases) y validaciones de errores.
3. Pruebas orientadas a la seguridad (ej. control de acceso mediante el patrón RBAC, validación de inputs para evitar inyecciones, o políticas de contraseñas si aplica a la HdU).
4. Explicación breve de qué componentes deberán ser "mockeados" (ej. repositorios de MongoDB, servicios externos).
5. Las pruebas deben de ir orientadas a funcionalidades reales de la aplicación, no a comportamientos triviales de los métodos

**FASE 2: Generación de Código TDD (JUnit)**
Una vez detallado el análisis, genera el código Java correspondiente a los tests utilizando JUnit 5 y Mockito. 
Reglas estrictas para el código:
- Sigue el ciclo de TDD: Escribe los tests de forma que fallen inicialmente (esperando que luego yo implemente la lógica de negocio).
- Usa nombres descriptivos para los métodos de prueba (por ejemplo, el estándar `metodo_estado_resultadoEsperado` o `should_ExpectedBehavior_When_StateUnderTest`).
- Aplica el patrón "Given-When-Then" (Arrange-Act-Assert) dentro de cada test y sepáralo con comentarios.
- Minimiza la repetición de código usando `@BeforeEach` donde sea apropiado.
- NO generes el código de producción (lógica de negocio). Solo los tests.

**Ten en cuenta también que el código va a ser programado en español.**

---
**DATOS DE ENTRADA:**

**Contexto / Arquitectura:** Backend en Java con Spring Boot, base de datos MongoDB.
**Historia de Usuario (HdU):**
Registro en la plataforma: Como visitante, quiero registrarme en el sistema creando una cuenta con contraseña segura para acceder a la plataforma

**Criterios de Aceptación:**
* > El visitante puede acceder al formulario de registro sin estar autenticado.
* > El formulario permite introducir los datos necesarios para crear una cuenta.
* > El sistema valida que los campos obligatorios estén correctamente cumplimentados.
* > El sistema exige una contraseña que cumpla los requisitos de seguridad establecidos.
* > El sistema no permite registrar una cuenta si los datos introducidos no son válidos.
* > El sistema comprueba que el usuario no esté ya registrado.
* > Cuando el registro es correcto, la cuenta se crea correctamente en el sistema.
* > La contraseña se almacena de forma segura y no en texto plano.
* > Tras registrarse correctamente, el usuario recibe confirmación de que su cuenta ha sido creada.

**MÁS INFORMACIÓN:**

Te paso unos apuntes con información de los formularios con sus campos obligatorios, para tener en cuenta SOLO los que afecten al registro de usuarios, respecto a la foto hemos optado por elección de avatares
Las variables y nombres de métodos deben de estar en español

Campos de registro cliente (* obligatorios):
- Nombre*
- Apellidos*
- Fecha de nacimiento* -> formato necesario -> check para solo permitir mayores de edad
- dni* -> no hace falta checkear que sea correcto
- email* -> único -> comprobar que es un email correcto y existe -> NO EDITABLE A FUTURO
- teléfono -> comprobar que sean 9 números y sin letra (prefijos no) -> no hace falta check en backend (preguntar LE)
- Imagen -> o subir foto o elegir avatar (creo que es mejor esta por seguridad), y si no elige se le pone una por defecto

- Contraseña -> indicar cuál es el formato de contraseña
- Repetir contraseña

- Tipo de usuario (normal, premium)
Gestión Validaciones
- Las validaciones deben de ser usables -> que los posibles errores de registro se comuniquen (da igual que salga al completar un campo o todos a la vez al intentar enviar

Campos de registro cliente (* obligatorios):
* Nombre*
* Apellidos*
* Categoría principal -> Luego se podrán añadir más
* Nombre general
- DNI/NIF
- email* -> idem cliente
- Teléfono
- Imagen -> mismas opciones cliente, pero imagen por defecto que sea diferente

- Contraseña
- Repetir contraseña

Dar de alta administradores:
- Nombre*
- Apellidos*
- email*
- sede a la que se vincula -> campo de adorno a efectos prácticos, pero que tiene que estar 
- Fecha de incorporación a la compañía* -> puede ser registrada automáticamente por el sistema, y aparecer -> NO EDITABLE
- Contraseña 
- Repetir Contraseña

El formulario de alta puede ser el mismo que el de edición

Para el formulario de edición/modificar datos en perfil
- Cambios de contraseña (incluido admins) solo se pueden hacer desde el menú de recuperar contraseña
- En vendedor, modificar categoría sprint 2 y el nombre comercial solo si es único

El admin aparece activado por defecto

Alta de productos:
- Nombre*
- Categoría* -> La elegimos de entre las disponibles. Posibilidad de que pueda tener varias categorías (para flexeo por nota, no es obligatorio)
- Stock -> si no metemos, empieza con stock 0
- Descripción

Hemos decidido dividir los paquetes por capas, esta es la estructura, solo tenemos el código del home implementado::



    Directorio: C:\Users\Manuel\Documents\GitHub\Equipo4Proyecto\esibuy-backend\src\main\java\com\esibuy\esibuy_backend


Mode                 LastWriteTime         Length Name                                                                                                        
----                 -------------         ------ ----                                                                                                        
-a----        29/09/2026     12:34            345 EsibuyBackendApplication.java                                                                               


    Directorio: C:\Users\Manuel\Documents\GitHub\Equipo4Proyecto\esibuy-backend\src\main\java\com\esibuy\esibuy_backend\controlador


Mode                 LastWriteTime         Length Name                                                                                                        
----                 -------------         ------ ----                                                                                                        
-a----        30/09/2026     14:14            824 ControladorAuth.java                                                                                        
-a----        30/09/2026     14:14            793 ControladorHome.java                                                                                        


    Directorio: C:\Users\Manuel\Documents\GitHub\Equipo4Proyecto\esibuy-backend\src\main\java\com\esibuy\esibuy_backend\dto


Mode                 LastWriteTime         Length Name                                                                                                        
----                 -------------         ------ ----                                                                                                        
-a----        30/09/2026     14:14            111 ContactoDTO.java                                                                                            
-a----        30/09/2026     14:14            249 HomeInfoDTO.java                                                                                            


    Directorio: C:\Users\Manuel\Documents\GitHub\Equipo4Proyecto\esibuy-backend\src\main\java\com\esibuy\esibuy_backend\servicio


Mode                 LastWriteTime         Length Name                                                                                                        
----                 -------------         ------ ----                                                                                                        
-a----        30/09/2026     14:14            844 ServicioHome.java                                                                                          

El script con las colecciones de la BBDD se te ha adjuntado en .txt



`

Se le pidió que ejecutase cada fase en una iteracción distinta.

### Fase de diseño

La salida fue la siguiente:

`
FASE 1: Análisis de Pruebas (Test Design)
Historia de Usuario: Registro en la plataforma
Actor: Visitante
Objetivo: Crear una cuenta con contraseña segura para acceder a la plataforma.

1. Pruebas de "Happy Paths" (Caminos Felices)
Estos tests verifican que el flujo principal de registro funciona correctamente bajo condiciones ideales.

CP-01: Registro exitoso con datos mínimos válidos.

Descripción: Verifica que un visitante puede registrarse proporcionando un email válido, una contraseña que cumple la política de seguridad, nombre y apellidos. Se debe verificar que el usuario se guarda en la base de datos (MongoDB), que la contraseña se hashea y que se devuelve una confirmación.

CP-02: Registro exitoso con datos opcionales completos.

Descripción: Verifica que el sistema permite y almacena correctamente campos opcionales definidos en el esquema de MongoDB (dni, birthDate, phone con formato correcto, avatarUrl, etc.) sin afectar negativamente el flujo de registro.

CP-03: Asignación automática de rol por defecto.

Descripción: Verifica que, al registrarse, el sistema asigna automáticamente el rol CUSTOMER (o PREMIUM si el flujo lo permite) al nuevo usuario, sin que el visitante pueda inyectar roles desde la petición.

CP-04: Envío de confirmación tras registro exitoso.

Descripción: Verifica que, tras crear la cuenta correctamente, se invoca al servicio de notificaciones (mockeado) para enviar el correo/mensaje de confirmación al usuario.

2. Pruebas de Casos Límite y Validaciones de Errores (Edge Cases)
Estos tests aseguran que el sistema rechaza datos inválidos, incompletos o duplicados.

CP-05: Intento de registro con email ya existente.

Descripción: Verifica que el sistema lanza una excepción o devuelve un error controlado (ej. UsuarioYaExisteException) cuando el email proporcionado ya se encuentra registrado en la colección users. (Validación de índice único).

CP-06: Intento de registro con campos obligatorios vacíos o nulos.

Descripción: Verifica que el sistema rechaza el registro si faltan campos requeridos por el validador de MongoDB (email, passwordHash, roles, profile.firstName, profile.lastName).

CP-07: Intento de registro con formato de email inválido.

Descripción: Verifica que el sistema rechaza emails que no cumplen con el formato estándar (ej. "[correo.com](https://correo.com/)", "correo@", sin arroba).

CP-08: Intento de registro con teléfono inválido.

Descripción: Verifica que si se proporciona un teléfono, este debe cumplir estrictamente con el patrón de MongoDB ^[0-9]{9}$ (exactamente 9 dígitos numéricos). Se deben probar casos como 8 dígitos, 10 dígitos o inclusión de letras.

CP-09: Intento de registro con contraseña débil.

Descripción: Verifica que el sistema rechaza contraseñas que no cumplen los requisitos de seguridad establecidos (ej. longitud menor a 8 caracteres, sin mayúsculas, sin números o sin caracteres especiales).

CP-10: Intento de registro con roles vacíos o inválidos.

Descripción: Verifica que el sistema rechaza la creación de un usuario si el array de roles está vacío o contiene un rol que no está en el enum permitido (ADMIN, SELLER, CUSTOMER, PREMIUM), en caso de que el backend reciba esta información directamente.

3. Pruebas Orientadas a la Seguridad
Estos tests validan que se cumplen las políticas de seguridad exigidas en el enunciado.

CP-11: Verificación de hashing de contraseña.

Descripción: Verifica que la contraseña proporcionada por el usuario es procesada por el PasswordEncoder (ej. BCrypt) antes de ser almacenada. El test debe asegurar que el campo passwordHash en el objeto guardado NO contiene la contraseña en texto plano.

CP-12: Prevención de inyección NoSQL en el registro.

Descripción: Verifica que el sistema rechaza o sanea correctamente entradas maliciosas en el campo email o contraseña (ej. enviar un JSON con operadores de MongoDB como {"$gt": ""} o {"$ne": null}) para evitar ataques de inyección NoSQL.

CP-13: Prevención de escalada de privilegios (RBAC).

Descripción: Verifica que si un visitante malintencionado intenta enviar en el payload de registro un rol como ADMIN o SELLER, el sistema lo ignora y le asigna forzosamente el rol por defecto (CUSTOMER).

CP-14: Validación de estado inicial del usuario.

Descripción: Verifica que el estado (status) del usuario recién creado se establece correctamente en ACTIVE (o PENDING si requiere verificación por email), pero nunca en BLOCKED.

4. Componentes a Mockear (Estrategia de Mocking)
Para aislar la lógica de negocio y seguir el enfoque TDD, se utilizarán mocks (Mockito) para las siguientes dependencias:

UsuarioRepositorio (UserRepository): Interfaz de Spring Data MongoDB. Se mockearán métodos como findByEmail(String email) (para simular si el usuario ya existe) y save(Usuario usuario) (para simular la persistencia exitosa).

PasswordEncoder: Componente de Spring Security. Se mockeará el método encode(CharSequence rawPassword) para simular el hashing de la contraseña sin depender de la implementación real de BCrypt durante las pruebas unitarias.

ValidadorContrasena (o similar): Si la política de contraseñas se implementa como un servicio externo, se mockeará para simular si una contraseña es válida o no.

ServicioNotificacion: Se mockeará el método encargado de enviar el correo de confirmación para verificar que se llama con los parámetros correctos, sin enviar correos reales durante las pruebas.

MongoTemplate / MongoDatabase: (Si se usa para validaciones de esquema manuales). Aunque normalmente el repositorio abstrae esto, si se prueba la validación del $jsonSchema, se podría necesitar mockear la capa de acceso a datos de bajo nivel.
`

Se le redirigió pasándole la estructura de carpetas por capas del resto del proyecto, los apuntes de clase donde se especificaba los datos que eran obligatorios y cuáles, que respecto a la foto se había optado por selección de avatares, y que los nombres de variables, y roles tienen que estar en español.
