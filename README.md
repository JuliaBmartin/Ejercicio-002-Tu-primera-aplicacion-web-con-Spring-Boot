# Spring Boot: Tu primera aplicación web con Spring MVC

Este proyecto es una aplicación web práctica diseñada para aprender a construir interfaces de usuario dinámicas utilizando el ecosistema de
**Spring Boot**. Se centra en el patrón de diseño **Modelo-Vista-Controlador (MVC)**.

## 📋 Resumen del Ejercicio

La aplicación permite gestionar un catálogo de productos a través de una interfaz web, conectando la lógica de negocio con vistas interactivas.

### Tecnologías y Conceptos Implementados:

1.  **Spring MVC:**
*   Uso de `@Controller` para gestionar las peticiones HTTP.
*   Mapeo de rutas dinámicas con `@GetMapping` y `@PostMapping`.
*   Transferencia de datos del controlador a la vista mediante el objeto `Model`.
2.  **Thymeleaf:**
*   Motor de plantillas para renderizar HTML dinámico en el lado del servidor.
*   Uso de fragmentos y sintaxis `th:each`, `th:text` y `th:href`.
3.  **Bootstrap 5:**
    *   Integración de estilos CSS externos para proporcionar un diseño moderno y responsivo sin esfuerzo manual.
4.  **Gestión de Formularios:**
    *   Creación de productos mediante formularios HTML vinculados a objetos Java usando `@ModelAttribute`.
5.  **Patrón Repository:**
    *   Simulación de persistencia de datos para separar la lógica de acceso a datos de la capa de presentación.
---
## 🚀 Funcionalidades de la Aplicación
*   **Listado de Productos:** Visualización de todos los productos en una tabla estilizada.
*   **Detalle de Producto:** Vista individual para cada producto.
*   **Creación de Productos:** Formulario para añadir nuevos elementos al catálogo.
*   **Navegación:** Enlaces dinámicos para editar, ver y borrar (operaciones CRUD).
---
## 🏗️ Estructura del Proyecto
*   `Product`: Entidad que representa los datos del negocio.
*   `ProductRepository`: Capa de datos (simulada).
*   `ProductController`: El cerebro de la aplicación que coordina los datos y las vistas.
*   `templates/`: Carpeta que contiene las plantillas `.html` (Thymeleaf).
---
## 💡 Conclusiones
Este ejercicio demuestra lo sencillo que es crear una aplicación web robusta con Spring Boot, permitiendo separar claramente la lógica de
         negocio de la interfaz de usuario. Es el punto de partida ideal para entender cómo funcionan las aplicaciones web modernas en Java.