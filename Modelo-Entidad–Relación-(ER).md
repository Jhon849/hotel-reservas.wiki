# 🟦 Modelo Entidad–Relación (ER)

El Modelo ER representa la estructura de datos del **Sistema de Reservas para un Hotel**, mostrando las entidades principales que intervienen en el sistema, sus atributos y las relaciones entre ellas.

Este diagrama sirve como base para el diseño físico de la base de datos y permite comprender cómo se organiza la información.

---

# 🟩 Entidades Principales

### 🧩 Cliente
Almacena la información personal del cliente:
- idCliente (PK)
- nombre
- apellido
- correo
- telefono

### 🧩 Usuario
Empleado del hotel que gestiona reservas:
- idUsuario (PK)
- username
- password
- rol

### 🧩 Habitación
Representa las habitaciones del hotel:
- idHabitacion (PK)
- numero
- tipo
- precioNoche
- estado

### 🧩 Reserva
Entidad central del sistema.  
Incluye:
- idReserva (PK)
- fechaIngreso
- fechaSalida
- estado
- total  
Y llaves foráneas:
- idCliente (FK)
- idHabitacion (FK)
- idUsuario (FK)

### 🧩 Pago
Registra pagos asociados a reservas:
- idPago (PK)
- monto
- fechaPago
- metodo
- estado
- idReserva (FK)

### 🧩 CheckIn / CheckOut
Registra entrada y salida del huésped:
- idCheckIn / idCheckOut (PK)
- fecha
- idReserva (FK)

---

# 🟩 Diagrama ER

<img width="537" height="657" alt="image" src="https://github.com/user-attachments/assets/43c4a5f1-98e3-4b39-b022-86c39a5ca6ab" />

---

# 🟩 Relaciones Principales

- Un **Cliente** puede realizar varias **Reservas**.  
- Una **Habitación** puede estar en muchas reservas, pero una reserva solo contiene **una** habitación.  
- Un **Usuario** puede gestionar muchas reservas.  
- Una **Reserva** puede tener múltiples **Pagos**.  
- CheckIn y CheckOut están asociados **uno a uno** con una reserva.

---

