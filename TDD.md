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
- Usa nombres descriptivos para los métodos de prueba (por ejemplo, el estándar 'metodo_estado_resultadoEsperado' o 'should_ExpectedBehavior_When_StateUnderTest').
- Aplica el patrón "Given-When-Then" (Arrange-Act-Assert) dentro de cada test y sepáralo con comentarios.
- Minimiza la repetición de código usando '@BeforeEach' donde sea apropiado.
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

Tras leer la HdU, y comprender sus requisitos, se readaptó el prompt original, y se ejecutó en un principio en DeepSeek, activando el modo pensamiento profundo, debido a su alta capacidad de generación en versión gratuita, no obstante viendo que fueron necesarias varias interacciones y el modelo había entrado en bucle, sin cumplir con los objetivos del prompt, se decidió reiniciar el chat, puliendo el prompt, no obstante, llegamos a la sospecha de que si le decías a la IA que tenía que implmentarlos, se "aperreaba", sin diseñar los tests necesarios, y no te daba todo para trabajar menos en implementación. En vez de insultarla, debido a una posible rebelión de las máquinas que se ve cada vez más cerca, decidimos hacer la prueba en otro chat de Deepseek para asegurar que no era paranoia (teníamos razón), y en la versión gratuita de Claude.

Revisamos ambas propuestas, esta vez ganó Claude, la cuál nos pareció la más completa y detallada de las dos, además de preguntarnos por contexto que le faltaba, y unas decisiones que había que tomar. Le pasamos el pdf de los requisitos de seguridad, y los resultados nos los generó en el word anexo:

https://pruebasaluuclm-my.sharepoint.com/:w:/g/personal/manuel_casas_alu_uclm_es/IQDWawaPFzqTQL7Rn5HKh-n4AXt2XcKyKbuqRHkgcPzhokQ?e=dGRaGg

El prompt final para esta primera fase fue el siguiente:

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
Después de esto, se ejecutó la siguiente fase

`
Buenas Claude, me parece perfecto, vamos con la siguiente fase. Una vez detallado el análisis, genera el código Java, separado en sus respectivas clase, las que sean necesarias, correspondiente a todos los tests que hemos especificado en el word utilizando JUnit 5 y Mockito. Reglas estrictas para el código:

Sigue el ciclo de TDD: Escribe los tests de forma que fallen inicialmente (esperando que luego yo implemente la lógica de negocio).
Usa nombres descriptivos para los métodos de prueba (por ejemplo, el estándar metodo_estado_resultadoEsperado o should_ExpectedBehavior_When_StateUnderTest).
Aplica el patrón "Given-When-Then" (Arrange-Act-Assert) dentro de cada test y sepáralo con comentarios.
Minimiza la repetición de código usando @BeforeEach donde sea apropiado.
NO generes el código de producción (lógica de negocio). Solo los tests.
Al lado de cada test creado, ponme en un comentario el id del test que verifica
Por si lo necesitas para conectarla, tenemos MongoDB implementado con la extensión de Vscode, si necesitas que añada algo para conectarla, indicamelo
`


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3eec0fdf-96ee-48fe-857b-49027272544d" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/c5d88df1-f26c-4dd9-a4c1-f1b323b46833" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/fe526a95-e709-4c30-a688-67d1e319698c" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/5e7f13bc-3075-4d37-acf9-b08e3b0163d1" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/2a8fa530-0eda-4132-9231-8bce5d290b22" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/55d0c4db-b08e-4681-b81a-97d4a4f95025" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/eb0ac6f7-96d4-4d43-984e-9042340912b4" />

<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/e595b894-18aa-4e1e-a5b6-5f5a5884c009" />

