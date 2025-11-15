# 🟦 Diagrama de Secuencia – Realizar Reserva

El diagrama de secuencia muestra el flujo dinámico del proceso para **realizar una reserva** dentro del Sistema de Reservas para un Hotel.  
Este diagrama representa cómo interactúan los actores y componentes del sistema para completar la operación.

---

# 🟩 Participantes

### 👤 Cliente  
Usuario que desea reservar una habitación.

### 🖥️ Interfaz Web  
Pantalla donde el cliente selecciona habitaciones y confirma la reserva.

### 🧩 API Reservas  
Servicio que coordina todo el proceso de creación de la reserva.

### 🧩 API Habitaciones  
Valida disponibilidad de la habitación seleccionada.

### 💳 API Pagos  
Gestiona el inicio del pago.

### 🌐 Pasarela de Pago  
Servicio externo que aprueba o rechaza transacciones.

### ✉️ API Notificaciones  
Envía correos al cliente.

### 🗄️ Repositorio de Reservas  
Guarda la información final en la base de datos.

---

# 🟩 Explicación del Flujo

1. El cliente selecciona una habitación.  
2. El sistema muestra la disponibilidad.  
3. El cliente confirma la reserva.  
4. La API de Reservas verifica disponibilidad con el módulo de habitaciones.  
5. Si está disponible, se inicia el proceso de pago.  
6. Se envía la solicitud a la pasarela externa.  
7. Si el pago es aprobado → se guarda la reserva.  
8. Se envía un correo de confirmación.  
9. La interfaz muestra el comprobante al cliente.

Este flujo representa **el caso de uso principal** del sistema.

---

# 🟩 Diagrama UML

<img width="1244" height="697" alt="image" src="https://github.com/user-attachments/assets/a54cffd4-103e-489f-a087-34e6ae761f3d" />

---

# 🟩 Resumen

El diagrama demuestra:
- Interacción cliente–sistema  
- Validación de disponibilidad  
- Integración con pasarela de pago  
- Envío de notificaciones  
- Registro final en base de datos  

---
