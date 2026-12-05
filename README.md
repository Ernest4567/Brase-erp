# Brasa ERP — Sistema de Gestión para Restaurantes

Sistema ERP diseñado para la administración integral de restaurantes, incluyendo control de comedor, comandas, cocina, bar, caja, métricas en tiempo real y gestión de usuarios.

---

## URLs en Producción (Nube)

* **Frontend (AWS EC2):** http://3.133.79.144:3000
* **API Backend / Base de Datos:** https://c--2e342e62-63c9-4285-ab38-de39e4546716-prod.lovable.cloud
* **Repositorio de Código:** https://github.com/Ernest4567/Brase-erp

---

## Stack Tecnológico

* **Frontend:** React.js + Vite + TanStack Router/Start
* **Backend / API:** Node.js + RESTful API (JSON) / Supabase
* **Base de Datos:** PostgreSQL (ORM: Drizzle)
* **Despliegue (Cloud):** Amazon Web Services (AWS EC2 con Ubuntu Server y PM2)

---

## Módulos Principales

* **Login y Autenticación:** Validación de usuarios y control de sesiones contra la base de datos.
* **Dashboard:** Visualización de métricas en tiempo real (ventas del día, órdenes activas y estado de turno).
* **Operación del Restaurante (CRUD):** Gestión de comedor, comandas, cocina, bar y caja.
* **Usuarios y Roles:** Control de accesos por perfil.

---

## Instalación y Ejecución en Local

### Requisitos previos
* Node.js v20 o superior
* npm
* Git

### Pasos para correr el proyecto

1. **Clonar el repositorio:**
   ```bash
   git clone [https://github.com/Ernest4567/Brase-erp.git](https://github.com/Ernest4567/Brase-erp.git)
   cd Brase-erp