# 🟦 Diagrama de Secuencia – Pagar Reserva

Este diagrama describe el flujo dinámico del proceso para **pagar una reserva** dentro del Sistema de Reservas para un Hotel.  
Representa cómo interactúan los componentes del sistema para completar el pago y generar el comprobante.

---

# 🟩 Participantes del Proceso

### 👤 Cliente
Usuario que realiza el pago de su reserva.

### 🖥️ Interfaz Web
Pantalla desde donde se selecciona la reserva y se confirma el pago.

### 🧩 API Reservas
Permite consultar información de la reserva antes de pagar.

### 💳 API Pagos
Gestiona todo el proceso del pago.

### 🌐 Pasarela de Pago
Servicio externo responsable de validar y aprobar transacciones.

### 🗄️ Repositorio de Pagos
Guarda el registro del pago realizado.

### ✉️ API Notificaciones
Envía un correo de confirmación al cliente.

---

# 🟩 Explicación del Flujo

1. El cliente selecciona la reserva que desea pagar.
2. La Interfaz Web solicita los detalles a la API de Reservas.
3. El cliente confirma que desea pagar.
4. La API de Pagos inicia la transacción.
5. Se envía la operación a la Pasarela de Pago externa.
6. Si el pago es aprobado:
   - Se registra el pago en la base de datos.
   - Se actualiza el estado de la reserva a “PAGADA”.
   - Se envía un correo de confirmación al cliente.
7. Finalmente, se muestra el comprobante del pago en pantalla.

---

# 🟩 Diagrama UML – Secuencia

<img width="1342" height="655" alt="image" src="https://github.com/user-attachments/assets/4192378d-f12c-4b57-8985-16b6d308d52a" />

---

# 🟩 Resumen

Este diagrama representa el flujo completo del proceso de pago:
- Validación de datos  
- Integración con pasarela externa  
- Actualización de base de datos  
- Notificación por correo  
- Comprobante para el usuario  

---
