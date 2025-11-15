# 🟦 Vista Funcional del Sistema

La vista funcional describe cómo se organiza internamente el **Sistema de Reservas para un Hotel**, dividiéndolo en módulos o componentes lógicos. Cada módulo agrupa funciones relacionadas y permite comprender cómo se estructura el sistema desde una perspectiva de diseño.

Esta vista ayuda a:

- Identificar responsabilidades internas  
- Entender la arquitectura funcional del sistema  
- Visualizar qué componentes colaboran entre sí  

---

## 🟩 Diagrama UML – Vista Funcional (Componentes)

A continuación se presenta el diagrama que organiza el sistema en módulos funcionales.

<img width="1751" height="458" alt="image" src="https://github.com/user-attachments/assets/1672f563-e153-4791-85c9-b05e0880a337" />


---

## 🔎 Descripción de los Componentes

### 🟦 1. Módulo de Gestión de Clientes
- Registrar nuevos clientes  
- Actualizar datos  
- Consultar información  

### 🟩 2. Módulo de Disponibilidad
- Consultar disponibilidad de habitaciones  
- Filtrar por rango de fechas  
- Validar reglas de ocupación  

### 🟧 3. Módulo de Reservas
- Crear, modificar y cancelar reservas  
- Generar comprobantes  
- Asociar habitación con cliente  

### 🟪 4. Módulo de Pagos
- Procesar pagos en línea  
- Integración con la pasarela de pago  
- Validación y confirmación de transacciones  

### 🟫 5. Módulo de Check-In / Check-Out
- Registrar entrada del huésped  
- Registrar salida del huésped  
- Cambiar estado de la habitación  

### 🟨 6. Módulo de Administración del Hotel
- Gestión de habitaciones  
- Gestión de tarifas  
- Gestión de reportes internos  

---

## 📌 Conclusión

La vista funcional organiza el sistema en **componentes independientes pero colaborativos**, lo cual facilita la mantenibilidad, el desarrollo modular y la escalabilidad del sistema.

Cada módulo cumple un rol claro dentro de la solución general.

---
