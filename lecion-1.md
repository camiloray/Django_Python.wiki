

***
![image](https://github.com/user-attachments/assets/a9bc87bd-f8d4-413c-86be-a85bd22dda52)


### Introducción a Django y el desarrollo de aplicaciones Web

**Qué es Django?**

Django es un Framework de alto nivel para el desarrollo de aplicaciones Web en Python.

**Algunas características de Django**

* Administración: Django incluye un potente sistema de administración que permite crear una interfaz de administración personalizada para gestionar los datos de la aplicación.

* Seguridad: Django incorpora características de seguridad para proteger las aplicaciones web contra amenazas comunes, como inyección de código SQL, ataques de falsificación de solicitudes entre sitios (CSRF) y ataques de scripts entre sitios (XSS)

* ORM (Object-Relational Mapping): Django proporciona un ORM que permite a los desarrolladores interactuar con la base de datos utilizando código Python en lugar de escribir consultas SQL directamente.

* Sistema de URL: Django cuenta con un sistema de URL que permite mapear URLs a vistas y controladores correspondientes.

* Plantillas: Django proporciona un sistema de plantillas que permite separar la lógica de presentación del código Python.

**Arquitectura de Django**

Django trabaja bajo la arquitectura MVT Modelo-Vista-Plantilla. Esta arquitectura es similar a la reconocida MVC Modelo Vista Controlador.

En la arquitectura MVT contamos claramente con 3 componentes esenciales:

* Model - Modelo: Define la estructura de los datos y proporciona métodos para acceder y manipularlos. En Django, los modelos están diseñados para interactuar con la base de datos mediante el uso del ORM (Object-Relational Mapping).

* View - Vista: En Django, una vista es una función o una clase que recibe una solicitud HTTP y devuelve una respuesta. La vista puede acceder a los datos del modelo, realizar operaciones y preparar los datos para su representación en la plantilla.

* Template - Plantilla: La plantilla define la presentación de los datos y cómo se mostrarán al usuario. Las plantillas pueden acceder a los datos proporcionados por la vista y mostrarlos dinámicamente a través de lenguajes de marcado reconocidos como el HTML.

* URLs: El mapeador URL se usa para redirigir las peticiones HTTP a la vista apropiada basándose en la URL de la petición.
![image](https://github.com/user-attachments/assets/5a20270c-45ac-4dae-b473-d09a47a39322)
