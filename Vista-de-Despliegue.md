# 🟦 Vista de Despliegue del Sistema

La Vista de Despliegue describe cómo se distribuyen físicamente los componentes del **Sistema de Reservas para un Hotel**, mostrando los nodos donde se ejecuta el software y cómo se comunican entre sí.

Este modelo permite entender la infraestructura necesaria para que el sistema funcione correctamente, desde los dispositivos de los usuarios hasta los servicios externos utilizados por la aplicación.

---

# 🟩 Nodos Principales del Sistema

## 💻 1. Dispositivos Cliente
Incluye los dispositivos utilizados por los usuarios:
- Computadoras personales o laptops.
- Navegadores web modernos (Chrome, Firefox, Edge).
- Conexión a Internet vía HTTPS.

## 📱 2. Dispositivos Móviles
- Teléfonos inteligentes.
- Interfaz web adaptable (responsive).
- Acceso mediante navegador móvil.

## 🌐 3. Servidor Web
Responsable de entregar la interfaz visual del sistema:
- Servidor HTTP (Apache o Nginx).
- Ejecuta HTML, CSS y JavaScript.
- Atiende solicitudes HTTPS de usuarios.

## ⚙️ 4. Servidor de Aplicación
Gestiona la lógica y procesamiento del sistema:
- Implementado con Java / Spring Boot.
- Exposición de API REST (JSON).
- Módulos principales:
  - Gestión de Clientes
  - Gestión de Habitaciones
  - Gestión de Reservas
  - Gestión de Pagos
- Recursos (ejemplo):
  - RAM: 8 GB  
  - CPU: 4 núcleos

## 🗄️ 5. Servidor de Base de Datos
Almacena toda la información del hotel:
- Motor relacional: **MySQL o PostgreSQL**.
- RAM aproximada: 8 GB.
- Almacenamiento: 500 GB.
- Acceso exclusivo desde el servidor de aplicación.

## 🔗 6. Servicios Externos
Servicios externos integrados al sistema:
- **Pasarela de pago** (Stripe / PagoU).
- **Servidor SMTP** (envío de correos).

---

# 🟩 Diagrama UML – Vista de Despliegue

A continuación se presenta el diagrama generado con PlantUML:

<img width="1177" height="870" alt="image" src="https://github.com/user-attachments/assets/ad853fe3-e99c-4e70-a324-6d5d4aec529f" />

---

# 🟩 Flujo General de Comunicación

- El **Cliente** y **Dispositivo Móvil** acceden al sistema por **HTTPS**.
- El **Servidor Web** entrega la interfaz web.
- El **Servidor Web** se comunica con el **Servidor de Aplicación** por API REST.
- El **Servidor de Aplicación** consulta y modifica datos a través del **Servidor de Base de Datos**.
- Los **Servicios Externos** se usan para pagos y envío de correos.

---

# 🟩 Resumen

La arquitectura de despliegue es sencilla pero profesional, basada en una estructura típica de aplicaciones web modernas:

**Clientes → Servidor Web → Servidor de Aplicación → Base de Datos → Servicios Externos**

Este modelo garantiza:
- Seguridad mediante HTTPS  
- Separación clara de responsabilidades  
- Escalabilidad  
- Facilidad de mantenimiento  

---

