# 📄 Requerimientos del Sistema

## ✔ 1. Requerimientos Funcionales (RF)

Los **requerimientos funcionales** describen *qué debe hacer* el sistema.

### 🔵 RF1. Gestión de Clientes
- Registrar clientes.
- Consultar información de clientes.
- Actualizar información básica.

### 🔵 RF2. Consultar Disponibilidad
- Permitir seleccionar fecha de entrada y salida.
- Mostrar habitaciones disponibles en ese rango.

### 🔵 RF3. Gestión de Reservas
- Crear reservas.
- Modificar reservas existentes.
- Cancelar reservas.
- Generar comprobante de reserva.

### 🔵 RF4. Pagos en Línea
- Integrar una pasarela de pago externa.
- Registrar pagos exitosos.
- Marcar reservas como pagadas.

### 🔵 RF5. Check-In
- Registrar ingreso del cliente.
- Cambiar estado de la habitación a "Ocupada".

### 🔵 RF6. Check-Out
- Registrar salida del cliente.
- Cambiar habitación a "Disponible".

### 🔵 RF7. Gestión de Habitaciones
- Crear tipos de habitación.
- Definir tarifas.
- Cambiar estados (Disponible/Ocupada/Mantenimiento).

---

## ✔ 2. Requerimientos No Funcionales (RNF)

Los **RNF** describen *cómo debe funcionar* el sistema.

### 🟣 RNF1. Usabilidad
- Interfaz intuitiva para usuarios no técnicos.

### 🟣 RNF2. Seguridad
- Cifrado de contraseñas.
- Comunicación protegida.
- Validación de datos.

### 🟣 RNF3. Disponibilidad
- El sistema debe estar funcional 24/7.

### 🟣 RNF4. Rendimiento
- Respuesta menor a 2 segundos en operaciones comunes.

### 🟣 RNF5. Escalabilidad
- Capacidad para manejar más usuarios sin perder rendimiento.

### 🟣 RNF6. Mantenibilidad
- Código modular y documentado.

---

## ✔ 3. Suposiciones
- Los clientes tienen acceso a Internet.
- Se usará una pasarela de pago estable.
- El hotel tiene flujo normal de reservas.

---

## ✔ 4. Restricciones
- El sistema deberá ser web.
- La pasarela de pago será externa.
- Los datos deben cumplir políticas de privacidad.

---
