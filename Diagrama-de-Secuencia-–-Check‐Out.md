# 🟦 Diagrama de Secuencia – Check-Out

El siguiente diagrama representa el proceso dinámico del **Check-Out**, que se realiza cuando el huésped abandona el hotel.  
Este flujo permite actualizar el estado de la reserva y liberar la habitación para que pueda ser utilizada nuevamente.

---

# 🟩 Participantes

### 🧑‍💼 Recepcionista
Empleado que confirma la salida del huésped.

### 🖥️ Interfaz Web
Permite visualizar la reserva y ejecutar la acción de Check-Out.

### 🧩 API Reservas
Permite consultar y validar el estado actual de la reserva.

### 🧩 API Check-Out
Registra formalmente la salida del huésped.

### 🗄️ Repositorio Check-Out
Guarda el registro del Check-Out en la base de datos.

### 🧩 API Habitaciones
Cambia el estado de la habitación a **DISPONIBLE**.

### ✉️ API Notificaciones
Envía correo electrónico de despedida/confirmación.

---

# 🟩 Explicación Paso a Paso

1. El recepcionista busca la reserva desde la Interfaz Web.  
2. La Interfaz solicita los detalles a la API de Reservas.  
3. Una vez verificada, el recepcionista confirma el Check-Out.  
4. La API de Check-Out valida que la reserva esté en estado **“EN USO”**.  
5. Se registra el Check-Out en la base de datos.  
6. Se libera la habitación marcándola como **DISPONIBLE**.  
7. Se envía un correo electrónico al cliente notificando la salida.  
8. Se muestra un mensaje final de confirmación al recepcionista.

---

# 🟩 Diagrama UML – Secuencia

<img width="1346" height="655" alt="image" src="https://github.com/user-attachments/assets/26c10448-ca45-4f38-a675-41a1151ae31f" />

---

# 🟩 Resumen

El Check-Out completa el ciclo de estancia del huésped, asegurando:
- Control del estado de reserva  
- Liberación de la habitación  
- Registro histórico del Check-Out  
- Notificación al cliente  
- Flujo claro y automatizado para el personal del hotel  

---
