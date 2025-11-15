# 🖥️ Vista de Despliegue del Sistema

La *Vista de Despliegue* describe cómo se distribuye físicamente el **Sistema de Reservas para Hotel** en diferentes nodos, servidores y servicios externos. Forma parte del modelo de arquitectura C4 y permite visualizar la infraestructura necesaria para la operación del sistema.

---

## 🎯 Objetivo de esta Vista

La vista de despliegue permite:

- Mostrar la distribución física del sistema
- Identificar servidores, contenedores y servicios involucrados
- Comprender el flujo de comunicación entre cada elemento
- Facilitar procesos de mantenimiento, escalabilidad y despliegue

---

## 🧱 Elementos del Despliegue

| Elemento | Función |
|----------|---------|
| **Cliente Web/Móvil** | Desde donde el usuario accede al sistema. |
| **Servidor Web** | Gestiona archivos estáticos (HTML/CSS/JS). |
| **Servidor de Aplicaciones (API REST)** | Procesa reglas de negocio y solicitudes. |
| **Servidor de Base de Datos** | Almacena toda la información del hotel. |
| **Pasarela de Pago** | Servicio externo encargado de validar y procesar los pagos. |

---

## 🌐 Infraestructura del Sistema

### 🔹 Capa Cliente
- Navegadores web (Chrome, Firefox, Edge, Safari)
- Aplicativo móvil (opcional)
- Comunicación cifrada usando **HTTPS**

### 🔹 Capa Servidores
- **Web Server**: sirve contenido estático
- **App Server**: ejecuta la lógica de negocio (API REST)
- **DB Server**: almacena datos del sistema

### 🔹 Capa Externa
- Pasarela de pago (servicio externo)
- Servidor SMTP (opcional) para envío de correos

---

## 📌 Resumen General

La vista de despliegue permite visualizar:

- Qué nodos intervienen
- Cómo fluye la comunicación entre ellos
- Qué recursos externos utiliza el sistema  
- La estructura física y lógica de la infraestructura

<img width="426" height="503" alt="image" src="https://github.com/user-attachments/assets/e5120ba0-647a-4f1d-bd3b-180d5c09c5a2" />

