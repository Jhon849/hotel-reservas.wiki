# 🟦 Vista de Desarrollo del Sistema

La Vista de Desarrollo muestra cómo se organiza internamente el código del **Sistema de Reservas para un Hotel**.  
Se utiliza una arquitectura simple de tres capas, muy común en sistemas web modernos, lo cual facilita la comprensión, el mantenimiento y el desarrollo.

---

## 🟩 Estructura general del código

El sistema se organiza en cuatro partes principales:

### 🔹 1. Capa de Presentación (Controllers)
Recibe las solicitudes del usuario o la interfaz web.
- ClienteController  
- ReservaController  
- HabitacionController  
- PagoController  

**Cómo explicarlo:**  
> “Los controladores son la puerta de entrada del sistema. Reciben las peticiones y llaman a la lógica.”

---

### 🔹 2. Capa de Lógica de Negocio (Services)
Implementa las reglas del sistema.
- ClienteService  
- ReservaService  
- HabitacionService  
- PagoService  

**Cómo explicarlo:**  
> “Aquí van las reglas del negocio: cómo se crea una reserva, cómo se valida un pago, etc.”

---

### 🔹 3. Capa de Acceso a Datos (Repositories)
Se encarga de guardar y obtener información de la base de datos.
- ClienteRepository  
- ReservaRepository  
- HabitacionRepository  
- PagoRepository  

**Cómo explicarlo:**  
> “Esta capa conecta con la base de datos, guarda y recupera datos.”

---

### 🔹 4. Modelos del Dominio (Entities)
Son las clases que representan la información del sistema.
- Cliente  
- Reserva  
- Habitacion  
- Pago  

**Cómo explicarlo:**  
> “Los modelos son las cosas reales del sistema: clientes, habitaciones, reservas y pagos.”

---

### 🔹 5. Integración Externa
Conexión con servicios externos.
- PasarelaPagoAdapter  

**Cómo explicarlo:**  
> “Es la parte que se comunica con la pasarela de pago.”

---

## 🟩 Diagrama UML – Vista de Desarrollo (Simple)

<img width="1301" height="351" alt="image" src="https://github.com/user-attachments/assets/ca0b3009-4e8b-49b2-99a9-9c94a5f39f5b" />





