# 🧩 Casos de Uso del Sistema

Los **casos de uso** describen cómo interactúan los actores con el sistema para lograr un objetivo.

---

## 👥 1. Actores Identificados

| Actor               | Rol en el sistema                                  |
|---------------------|----------------------------------------------------|
| 🧑‍💼 **Cliente**        | Consulta disponibilidad, realiza reservas y paga   |
| 🛎️ **Recepcionista**    | Gestiona check-in y check-out                      |
| 🧑‍🔧 **Administrador**   | Configura habitaciones y tarifas                  |
| 💳 **Pasarela de Pago** | Procesa transacciones de pago                     |

---

## 📄 2. Lista de Casos de Uso

- **CU01 – Registrarse como cliente**  
- **CU02 – Iniciar sesión**  
- **CU03 – Consultar disponibilidad**  
- **CU04 – Realizar reserva**  
- **CU05 – Realizar pago en línea**  
- **CU06 – Consultar reservas propias**  
- **CU07 – Registrar check-in**  
- **CU08 – Registrar check-out**  
- **CU09 – Gestionar habitaciones**  
- **CU10 – Gestionar tarifas**

---

# 📝 3. Descripción Detallada de Casos de Uso

---

## 🔵 CU03 – Consultar Disponibilidad

**Actor principal:** Cliente  
**Descripción:**  
El cliente consulta qué habitaciones están disponibles entre dos fechas específicas.

**Precondiciones:**  
- El cliente accede al sistema.

**Postcondiciones:**  
- El sistema muestra habitaciones disponibles.

**Flujo principal:**
1. El cliente ingresa fecha de entrada y salida.
2. El sistema valida las fechas.
3. El sistema consulta disponibilidad.
4. El sistema muestra habitaciones disponibles.

---

## 🔵 CU04 – Realizar Reserva

**Actor principal:** Cliente  
**Descripción:**  
El cliente registra una reserva seleccionando una habitación disponible.

**Precondiciones:**  
- La disponibilidad ha sido consultada.

**Postcondiciones:**  
- La reserva queda registrada.

**Flujo principal:**
1. El cliente selecciona una habitación.
2. Ingresa sus datos (si no tiene cuenta).
3. El sistema genera la reserva.
4. El sistema muestra el resumen de la reserva.

---

## 🔵 CU07 – Registrar Check-In

**Actor principal:** Recepcionista  
**Descripción:**  
El recepcionista registra el ingreso del huésped.

**Precondiciones:**  
- Debe existir una reserva confirmada.

**Postcondiciones:**  
- La habitación pasa a estado “Ocupada”.

**Flujo principal:**
1. El recepcionista busca la reserva.
2. Confirma la llegada del cliente.
3. El sistema actualiza estado de reserva y habitación.

---

## 🔵 CU08 – Registrar Check-Out

**Actor principal:** Recepcionista  
**Descripción:**  
El recepcionista registra la salida del cliente.

**Precondiciones:**  
- La habitación debe estar “Ocupada”.

**Postcondiciones:**  
- La habitación vuelve a “Disponible”.
- Se registra fin de la estancia.

**Flujo principal:**
1. El recepcionista selecciona la reserva activa.
2. Confirma el check-out.
3. El sistema actualiza estados.

---

## Más casos de uso por documentar…
En entregas posteriores se añadirán más descripciones detalladas.
