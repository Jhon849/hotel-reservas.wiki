# 🟦 Vista de Contexto del Sistema

La vista de contexto describe el entorno general en el que funciona el **Sistema de Reservas para un Hotel**.  
Este diagrama permite identificar qué actores externos interactúan con el sistema y qué sistemas ajenos intervienen en los procesos principales.

El objetivo es definir claramente los **límites del sistema (scope)** y las **interacciones externas más importantes**.

---

## 🟩 Diagrama UML – Vista de Contexto

A continuación se muestra el diagrama que representa al sistema y a los actores que se relacionan con él.

<img width="542" height="343" alt="image" src="https://github.com/user-attachments/assets/82d8c400-a248-49bd-a1e7-23267f09f9b3" />


---

## 🔎 Interpretación del Diagrama

- **Cliente:**  
  Interactúa con el sistema para consultar disponibilidad, realizar reservas y efectuar pagos en línea.

- **Recepcionista:**  
  Es el responsable de registrar el ingreso (*check-in*) y la salida (*check-out*) de los huéspedes.

- **Administrador:**  
  Se encarga de gestionar habitaciones, tarifas y configuraciones internas del sistema.

- **Pasarela de Pago:**  
  Es un sistema externo que procesa los pagos iniciados por los clientes desde el Sistema de Reservas.

Este modelo permite comprender de forma clara qué elementos se encuentran **dentro del sistema** y cuáles pertenecen a su **entorno externo**.

---


