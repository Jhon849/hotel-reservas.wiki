# 📘 Diagrama de Desarrollo

El **Diagrama de Desarrollo** muestra cómo está organizado internamente el sistema, detallando las capas, módulos y componentes que forman el **Sistema de Reservas para Hotel**.  
Esta vista permite entender cómo se divide el código, qué responsabilidades tiene cada capa y cómo se comunican entre sí.

---

## 🧩 Descripción General

El sistema utiliza una arquitectura modular por capas, diseñada bajo buenas prácticas de Ingeniería de Software:

### **1️⃣ Capa de Presentación**
- Interfaz web utilizada por clientes, recepcionistas y administradores.
- Envía solicitudes a la API REST.

### **2️⃣ Capa de Controladores (API REST)**
- Expone endpoints del sistema.
- Recibe solicitudes del Front-End.
- Envía respuestas en formato JSON.

### **3️⃣ Capa de Servicios (Lógica de Negocio)**
- Contiene las reglas del negocio:
  - Validación de datos
  - Procesos de reserva
  - Gestión de pagos
  - Verificación de disponibilidad

### **4️⃣ Capa de Persistencia**
- Implementada mediante repositorios (DAOs).
- Accede directamente a la base de datos.

### **5️⃣ Base de Datos**
- Guarda información de clientes, reservas, habitaciones y pagos.

---

<img width="799" height="654" alt="image" src="https://github.com/user-attachments/assets/8035a70e-481b-4f62-81c4-982e6655cc3b" />
