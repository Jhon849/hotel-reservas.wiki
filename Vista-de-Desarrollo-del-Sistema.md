# 🏗️ Vista de Desarrollo del Sistema

La *Vista de Desarrollo* muestra cómo está organizado internamente el Sistema de Reservas para Hotel desde una perspectiva de arquitectura de software.  
Esta vista detalla las **capas**, **módulos**, **componentes** y **paquetes** que conforman la estructura lógica del código.

Su propósito es facilitar el entendimiento del sistema y mostrar cómo se distribuye la lógica interna para asegurar mantenibilidad, escalabilidad y claridad en el desarrollo.

---

## 🎯 Objetivo de esta Vista

La vista de desarrollo permite:

- Identificar la estructura interna del sistema  
- Visualizar los componentes principales  
- Entender el flujo interno entre capas  
- Mostrar la separación entre controladores, servicios y repositorios  
- Documentar cómo está organizado el código fuente

---

## 🧱 Arquitectura por Capas

El sistema sigue una arquitectura **multicapa**, donde cada módulo cumple una responsabilidad clara:

| Capa | Descripción |
|------|-------------|
| **Presentación (Front-End)** | Interfaz web utilizada por el usuario (HTML/CSS/JS). |
| **Controladores (API REST)** | Reciben solicitudes del cliente y gestionan endpoints. |
| **Servicios (Lógica de Negocio)** | Implementan reglas de negocio del sistema. |
| **Persistencia (Repositorios)** | Acceso directo a la base de datos mediante DAOs/Repositories. |
| **Base de Datos** | Almacena la información del sistema (clientes, reservas, habitaciones, pagos). |

---

## 🔄 Flujo Interno General

1. El usuario realiza una acción desde la **Interfaz Web**  
2. El **Controlador** recibe la petición  
3. El **Servicio** procesa la lógica  
4. El **Repositorio** accede a la base de datos  
5. Se devuelve una respuesta al usuario  

Esta separación en capas permite un sistema mucho más mantenible y escalable.

---

## 📝 Resumen

La vista de desarrollo permite comprender:

- Cómo está estructurado el sistema internamente  
- Cómo se comunican los módulos  
- Qué responsabilidades cumple cada paquete  
- Una visión profesional de la arquitectura del código  
<img width="799" height="654" alt="image" src="https://github.com/user-attachments/assets/3bba70f5-717c-4736-80b3-3ed394de40d6" />

