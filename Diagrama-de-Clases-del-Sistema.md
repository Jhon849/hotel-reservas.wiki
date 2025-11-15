# 🟦 Diagrama de Clases del Sistema

Este diagrama representa la estructura interna del **Sistema de Reservas para un Hotel** tal como fue diseñada durante el desarrollo del proyecto.  
Las clases y relaciones aquí mostradas reflejan cómo se maneja la información dentro del sistema y cómo se conectan los diferentes elementos del dominio.

---

## 🟩 Descripción del Modelo

### 🧩 Cliente
Representa a los usuarios que realizan reservas.  
Incluye métodos que permiten registrar clientes, actualizar sus datos y consultar sus reservas.

### 🧩 Usuario
Empleado del hotel (administrador o recepcionista).  
Gestiona reservas desde la aplicación interna del sistema.

### 🧩 Habitacion
Estructura de datos que define número, tipo, precio y estado de la habitación.

### 🧩 Reserva
Entidad principal del sistema.  
Relaciona cliente, habitación, fechas y pagos.  
Contiene métodos propios como:
- Calcular el precio total  
- Confirmar la reserva  
- Cancelar la reserva  

### 🧩 Pago
Registra los pagos realizados dentro del sistema: monto, fecha, método y estado.

### 🧩 Check-In / Check-Out
Registra el ingreso y salida del huésped.

---

## 🟩 Principales Relaciones

- Un **Cliente** puede tener varias **Reservas**.  
- Cada **Reserva** corresponde a una **Habitación**.  
- Una **Reserva** puede tener múltiples **Pagos**.  
- La entrada y salida del huésped se registran como **CheckIn** y **CheckOut** asociados a la reserva.  
- Un **Usuario** del sistema puede gestionar varias reservas.

---

## 🟩 Diagrama UML

<img width="1059" height="865" alt="image" src="https://github.com/user-attachments/assets/4e9cb91a-79be-4691-a209-a91336b2faae" />


---

## 🟩 Resumen General

Este modelo sirve como base para:
- La implementación del backend  
- El diseño de la base de datos  
- Los diagramas de secuencia  
- La lógica de negocio del sistema  


---
