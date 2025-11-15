# 🟦 Diagrama de Componentes del Sistema

El diagrama de componentes permite visualizar cómo está organizado internamente el **Sistema de Reservas para un Hotel**, separando la aplicación en módulos con responsabilidades claras.  
Cada componente representa una parte funcional importante del sistema y la forma en que se comunican entre sí.

---

# 🟩 Descripción de Componentes

## 🧩 FrontEnd
**Interfaz Web (HTML / CSS / JS)**  
Permite al usuario interactuar con el sistema mediante un navegador web.  
Realiza llamadas a la API REST para consultar datos o ejecutar acciones.

---

## 🧩 Backend (API REST)

### ✔ Gestión de Clientes  
Registro, inicio de sesión, actualización de datos.

### ✔ Gestión de Habitaciones  
Disponibilidad, tipos y estado de habitaciones.

### ✔ Gestión de Reservas  
Creación, modificación, cancelación y consulta de reservas.

### ✔ Pagos  
Procesamiento de pagos en línea integrando una pasarela externa.

### ✔ Notificaciones  
Envío de correos electrónicos (confirmaciones, avisos, recordatorios).

### ✔ Persistencia (Repositorios / DAOs)  
Acceso a la base de datos.  
Interfaz entre los módulos del backend y el almacenamiento.

---

## 🧩 Base de Datos
**HotelDB**  
Contiene las tablas de clientes, habitaciones, reservas y pagos.

---

## 🧩 Servicios Externos
- **Pasarela de Pago**: procesa transacciones electrónicas.  
- **Correo SMTP**: envía correos a los clientes.

---

# 🟩 Diagrama UML – Componentes

<img width="1053" height="633" alt="image" src="https://github.com/user-attachments/assets/057e5ef9-4a89-4ef4-a7a5-1b39e1ba171f" />

---

# 🟩 Resumen

Este diseño muestra una arquitectura modular donde:
- El **FrontEnd** se comunica con el **Backend** mediante API REST.  
- Los módulos de negocio se organizan de forma independiente.  
- La **Persistencia** se encarga de la base de datos.  
- Los **Servicios Externos** manejan pagos y notificaciones.



---
