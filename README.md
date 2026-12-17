# 🛒 TechStore
 
E-commerce de productos tecnológicos, desarrollado como proyecto final de la materia **TALLER WEB 2**.
 
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-database-CC2927)

<br>
 
## ✨ FUNCIONALIDADES
 
**Tienda**
- Catálogo con búsqueda, filtro por categoría, orden por precio y paginado
- Detalle de cada producto
- Carrito guardado por usuario
- Checkout con IVA (21 %) y elección del medio de pago (el pago es simulado)
- Historial de pedidos
- Tema claro y oscuro
 
**Cuentas**
- Registro e inicio de sesión con JWT
- Recuperación de contraseña por correo (cuenta de prueba de Ethereal)
- Roles `USER` y `ADMIN`
 
**Administración**
- Alta, modificación y baja lógica de productos

 <br>
 
<div align="center">
<h2>🎬 DEMOSTRACIÓN DEL PROYECTO 🎬</h2>

| CATÁLOGO | BÚSQUEDA |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/Mikaaaaaaaaaaaaaaaaaaaaaaaaa/tech-store/main/assets/01.gif" alt="Catálogo de TechStore" width="100%"> | <img src="https://raw.githubusercontent.com/Mikaaaaaaaaaaaaaaaaaaaaaaaaa/tech-store/main/assets/02.gif" alt="Búsqueda de productos" width="100%"> |

<br>

| FILTROS Y ORDEN | COMPRA |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/Mikaaaaaaaaaaaaaaaaaaaaaaaaa/tech-store/main/assets/03.gif" alt="Filtro por categoría y orden por precio" width="100%"> | <img src="https://raw.githubusercontent.com/Mikaaaaaaaaaaaaaaaaaaaaaaaaa/tech-store/main/assets/06.gif" alt="Carrito y checkout" width="100%"> |

<br>

| ADMIN: MODIFICAR PRODUCTO | ADMIN: DAR DE BAJA UN PRODUCTO |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/Mikaaaaaaaaaaaaaaaaaaaaaaaaa/tech-store/main/assets/04.gif" alt="Modificación de un producto" width="100%"> | <img src="https://raw.githubusercontent.com/Mikaaaaaaaaaaaaaaaaaaaaaaaaa/tech-store/main/assets/05.gif" alt="Baja de un producto" width="100%"> |

</div>

<br>
 
## 🛠️ TECNOLOGÍAS
 
| Capa | Stack |
|---|---|
| Frontend | Angular 22, TypeScript, Tailwind CSS |
| Backend | Node.js, Express 5, TypeScript |
| Datos | Prisma 7, SQL Server |
| Seguridad | JWT, hash de contraseñas con `scrypt` |

<br>

## 📁 ESTRUCTURA
 
```
tech-store/
├── app/       # Frontend (Angular)
├── backend/   # API REST (Express + Prisma)
└── assets/    # GIFs de este README
```

<br>

## 🚀 CÓMO LEVANTARLO
 
Necesitás Node.js y SQL Server (con TCP/IP y autenticación mixta activados).
 
```bash
git clone https://github.com/Mikaaaaaaaaaaaaaaaaaaaaaaaaa/tech-store.git
cd tech-store
```
 
### 1. Backend
 
Creá una base de datos llamada `tienda`. Después:
 
```bash
cd backend
npm install
cp .env.example .env    # completá usuario y clave de SQL Server
npx prisma generate
npx prisma db push --config prisma7.config.ts    # crea las tablas
npm run seed            # carga productos de prueba
npm run dev             # http://localhost:3000
```
 
> ⚠️ `npm run seed` borra los pedidos y productos existentes antes de cargar los de prueba.
 
Más detalles y errores frecuentes en [`backend/README.md`](backend/README.md).
 
### 2. Frontend
 
En otra terminal, desde la raíz:
 
```bash
cd app
npm install
npm start               # http://localhost:4200
```
 
### 3. Crear un administrador
 
Registrate desde la app y cambiá el rol en la base:
 
```sql
USE tienda;
UPDATE users SET role = 'ADMIN' WHERE email = 'tu-mail@ejemplo.com';
```
 
Cerrá sesión y volvé a entrar.

<br>

## 🔌 API
 
| Método | Ruta | Acceso |
|---|---|---|
| `POST` | `/api/auth/register` · `/login` · `/recuperar` · `/restablecer` | Público |
| `GET` | `/api/products` · `/api/products/:id` | Público |
| `POST` `PUT` `DELETE` | `/api/products` (`/:id` para editar y borrar) | `ADMIN` |
| `GET` `POST` | `/api/orders` | `USER` |
| `GET` | `/api/health` | Público |
 
