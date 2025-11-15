# 🟦 Vista de Despliegue del Sistema

La vista de despliegue muestra la arquitectura física del Sistema de Reservas para un Hotel, indicando **dónde se ejecutan los componentes** y cómo se comunican entre sí.  
Este modelo permite comprender la infraestructura mínima necesaria para que el sistema funcione en un entorno real.

---

## 🟩 Nodos Principales

### 💻 Cliente (Navegador Web)
- Accede al sistema por HTTPS.
- Visualiza la interfaz web.
- Realiza todas las operaciones del usuario.

### 🌐 Servidor Web
- Entrega la interfaz web (HTML, CSS, JavaScript).
- Manejado por Apache o Nginx.

### ⚙️ Servidor de Aplicación
- Expone la API REST.
- Procesa reservas, clientes, check-in/out.
- Ejecuta la lógica de negocio del sistema.

### 🗄️ Base de Datos
- Almacena habitaciones, usuarios, reservas y pagos.
- Accedido únicamente por el servidor de aplicación.

### 🔗 Servicios Externos
- Pasarela de Pago (p.ej., Stripe, PagoÚ)
- Servidor de correo SMTP para notificaciones

---

## 🟩 Diagrama UML – Vista de Despliegue

 <img width="452" height="605" alt="image" src="https://github.com/user-attachments/assets/b54036ac-9773-4364-9917-94dfa95fceeb" />

---

## 🔎 Resumen

Este despliegue sigue una arquitectura web tradicional:
- Cliente → Servidor Web → Servidor de Aplicación → Base de Datos  
- Servicios externos se consultan solo cuando es necesario (pagos, correos)


