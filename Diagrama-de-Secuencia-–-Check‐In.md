# 🟦 Diagrama de Secuencia – Check-In

El siguiente diagrama describe el proceso dinámico del **Check-In**, una de las operaciones fundamentales del sistema en un hotel.  
Este flujo muestra cómo la reserva pasa a estado "En uso" y cómo la habitación queda ocupada oficialmente en el sistema.

---

# 🟩 Participantes

### 🧑‍💼 Recepcionista  
Empleado encargado de validar y registrar la llegada del huésped.

### 🖥️ Interfaz Web  
Pantalla donde se identifican reservas y se confirma el Check-In.

### 🧩 API Reservas  
Permite consultar el estado actual de la reserva.

### 🧩 API Check-In  
Módulo específico que registra la entrada del cliente.

### 🧩 Repositorio Check-In  
Guarda el registro del Check-In en la base de datos.

### 🧩 API Habitaciones  
Actualiza el estado de la habitación a “OCUPADA”.

### ✉️ API Notificaciones  
Envía correo al cliente confirmando su llegada.

---

# 🟩 Explicación Paso a Paso

1. **El recepcionista busca la reserva** mediante la Interfaz Web.  
2. La interfaz solicita los datos a la API de Reservas.  
3. Una vez verificada la reserva, el recepcionista confirma el Check-In.  
4. La API de Check-In valida que la reserva esté **CONFIRMADA**.  
5. Se registra el Check-In en la base de datos.  
6. Se marca la habitación como **OCUPADA**.  
7. Se envía un correo notificando el Check-In.  
8. El sistema muestra al recepcionista la confirmación final.

---

# 🟩 Diagrama UML – Secuencia

<img width="1320" height="655" alt="image" src="https://github.com/user-attachments/assets/fbdd7f45-1391-4a2f-ae5d-b22cad24f19d" />
---

# 🟩 Resumen

Este diagrama demuestra:
- Validación de reserva  
- Registro formal del Check-In  
- Cambio del estado de la habitación  
- Comunicación con base de datos  
- Envío de notificaciones  
- Retroalimentación al recepcionista  


---
