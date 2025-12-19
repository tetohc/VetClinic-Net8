# 🧩 Proyecto Académico – Arquitectura MVC Extendida

Este repositorio contiene el desarrollo de una aplicación web académica construida con **.NET 8 y C# 12**, siguiendo el patrón **MVC**.  
El proyecto implementa una arquitectura modular, segura y escalable, evolucionando desde una simulación interna de datos (**Fase 1**) hasta el consumo de un **API RESTful independiente** (**Fase 2**).

---

## 🧱 Arquitectura

La aplicación está basada en el patrón MVC, extendido con capas adicionales para mejorar la claridad, seguridad y mantenibilidad:

- **ViewModels**: usados exclusivamente en la vista y el controlador para validar y presentar datos.
- **Entities (Modelo del dominio)**: encapsulados dentro de los Managers, representan la lógica del sistema.
- **Managers**: manejan la lógica de negocio y el acceso a datos (simulados en Fase 1, consumidos vía API en Fase 2).
- **Helpers**: encapsulan lógica transversal como navegación, carga de ubicaciones y acciones CRUD genéricas.
- **Mapper**: transforma datos entre ViewModels y Entities, filtrando propiedades sensibles y adaptando estructuras.
- **Controllers**: en Fase 2, delegan las operaciones CRUD al **API RESTful** mediante llamadas HTTP.

---

## 🎯 Objetivos del proyecto

- Aplicar principios de **SOLID** y **Arquitectura Limpia**.
- Separar responsabilidades para facilitar la escalabilidad.
- Evitar exposición directa de entidades en la vista.
- Evolucionar de un sistema con persistencia simulada hacia un sistema conectado a servicios RESTful.
- Implementar una interfaz accesible, responsiva y dinámica usando Razor, Bootstrap 5.1, CSS3, JS (AJAX) y jQuery.

---

## 📌 Fases del proyecto

### 🔹 Fase 1 – Simulación con listas internas
Veterinaria **“Te chineo tu lomito”**.  
Se implementaron CRUDs completos para:

- Empleados  
- Mascotas (sin relación con clientes en esta fase)  
- Clientes  
- Procedimientos  

Restricciones:
- ❌ Sin bases de datos reales (persistencia simulada con listas internas).  
- ❌ Sin librerías externas ni plugins JS.  
- ❌ Sin APIs externas.  
- ❌ Sin Entity Framework ni LINQ avanzado.  
- ✅ Bootstrap 5.1 permitido.  

---

### 🔹 Fase 2 – Consumo de API RESTful
Se migró la lógica de persistencia hacia un **backend independiente** que expone servicios RESTful.  
El frontend MVC consume estos servicios mediante llamadas HTTP.

Servicios disponibles en el API:
- **Empleados** → CRUD completo.  
- **Mascotas** → CRUD completo, ahora asociadas a clientes.  
- **Clientes** → CRUD completo, con relación N:M con mascotas.  
- **Procedimientos_Mascotas** → CRUD completo, relacionados con cliente y mascota.  
- **Reportes** → Generación de reportes dinámicos (ej. clientes que requieren vacunación anual).  

👉 Backend API: [Repositorio/API Backend](https://github.com/tetohc/VetClinic.API.DotNet8.git)

---

### 🔹 Fase 3 – Persistencia en base de datos
El backend evoluciona para almacenar la información en una base de datos normalizada (mínimo hasta 2FN).  
El frontend no requiere cambios en esta fase, ya que sigue consumiendo los mismos servicios RESTful.

---

## 🚀 Tecnologías utilizadas

| 🛠️ Categoría        | ⚡ Tecnologías |
|----------------------|----------------|
| **Lenguaje**         | C# 12 |
| **Framework**        | .NET 8 |
| **Arquitectura**     | MVC extendido con ViewModels, Managers, Helpers y Mappers |
| **Frontend**         | Razor Pages, Bootstrap 5.1 |
| **Estilos**          | CSS3, Bootstrap Utilities |
| **Interactividad**   | JavaScript (AJAX), jQuery |
| **UI/UX**            | Diseño responsivo, navegación dinámica |

---

## 🖼️ Material visual

A continuación se presentan capturas de pantalla que ilustran la arquitectura y el funcionamiento de la aplicación desde la perspectiva del usuario:

---

### 📌 Mapa conceptual – Arquitectura MVC Extendida

Representa la estructura del sistema, incluyendo ViewModels, Entities, Managers, Helpers, Mapper, y su interacción dentro del patrón MVC.

![Mapa Conceptual](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/VetClinic/diagram-architecture-mvc.png)

---

### 🖼️ Vista principal de la aplicación

Pantalla inicial con navegación accesible, diseño responsivo y estructura clara. Construida con Razor y Bootstrap 5.1.

![Vista principal](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/VetClinic/home.png)

---

### 🖼️ Gestión de procedimientos

Ejemplo de vista de gestión con tabla de registros, acciones CRUD integradas (editar, eliminar) y diseño modular.

![Gestión de procedimientos](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/VetClinic/table.png)

---

### 🖼️ Vista de búsqueda

Formulario con campos de texto y dropdowns, con interacción dinámica mediante AJAX.

![Vista de búsqueda](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/VetClinic/search.png)

---

### 🖼️ Validación en tiempo real

Mensajes de error mostrados al enviar un formulario incompleto, utilizando `asp-validation-for`, `ValidationSummary` y atributos `[Required]` en el ViewModel.

![Validación](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/VetClinic/validations.png)

---

### 🖼️ Vista de detalle de procedimiento

Pantalla que muestra la información completa de un procedimiento seleccionado, con diseño limpio y uso de íconos SVG personalizados.

![Detalle de procedimiento](https://raw.githubusercontent.com/tetohc/MediaResources/refs/heads/main/images/covers/VetClinic/detail.png)


