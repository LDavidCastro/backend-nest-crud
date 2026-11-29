# Documentación del Proyecto

## Descripción

Backend API construido con NestJS 12, TypeORM y SQLite (vía sql.js). Expone autenticación JWT y un CRUD de productos protegido.

## Stack tecnológico

- **Framework**: NestJS 12
- **Base de datos**: SQLite (sql.js)
- **ORM**: TypeORM 1.x
- **Autenticación**: JWT + Passport
- **Hashing de contraseñas**: bcryptjs
- **Validación**: class-validator / class-transformer
- **Configuración**: @nestjs/config con variables de entorno

## Estructura de carpetas

```
src/
├── main.ts                 # Bootstrap, CORS, ValidationPipe global
├── app.module.ts           # ConfigModule, TypeOrmModule, importación de módulos
├── app.controller.ts       # Controlador raíz de ejemplo
├── app.service.ts          # Servicio raíz de ejemplo
├── users/                  # Módulo de usuarios
│   ├── entities/
│   │   └── user.entity.ts
│   ├── users.module.ts
│   └── users.service.ts
├── auth/                   # Módulo de autenticación
│   ├── dto/
│   │   ├── login.dto.ts
│   │   └── register.dto.ts
│   ├── guards/
│   │   └── jwt-auth.guard.ts
│   ├── strategies/
│   │   └── jwt.strategy.ts
│   ├── auth.controller.ts
│   ├── auth.module.ts
│   └── auth.service.ts
└── productos/              # Módulo de productos
    ├── dto/
    │   ├── create-producto.dto.ts
    │   └── update-producto.dto.ts
    ├── entities/
    │   └── producto.entity.ts
    ├── productos.controller.ts
    ├── productos.module.ts
    └── productos.service.ts
```

## Variables de entorno

Copia `.env.example` a `.env` y ajusta los valores:

```env
JWT_SECRET=clave_secreta_super_segura_2026
PORT=3001
```

La base de datos SQLite se almacena en el archivo `database.sqlite` (ignorado por git) y se genera automáticamente al iniciar la aplicación.

## Comandos de desarrollo

```bash
# Instalar dependencias
npm install

# Modo desarrollo con recarga
npm run start:dev

# Build de producción
npm run build

# Iniciar en producción (requiere build previo)
npm run start:prod

# Lint
npm run lint

# Formatear
npm run format

# Type check
npx tsc --noEmit

# Tests
npm test
npm run test:e2e
```

## Endpoints

### Autenticación

| Método | Ruta             | Descripción                  | Body                                                              |
| ------ | ---------------- | ---------------------------- | ----------------------------------------------------------------- |
| POST   | `/auth/register` | Registra un nuevo usuario    | `{ "nombre": "string", "email": "string", "password": "string" }` |
| POST   | `/auth/login`    | Inicia sesión y devuelve JWT | `{ "email": "string", "password": "string" }`                     |

**Respuesta exitosa de login/register:**

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": 1,
    "nombre": "Juan",
    "email": "juan@example.com"
  }
}
```

### Productos

Todas las rutas requieren el header `Authorization: Bearer <access_token>`.

| Método | Ruta             | Descripción                | Body                                                                                                                        |
| ------ | ---------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| POST   | `/productos`     | Crea un producto           | `{ "codigo": "string", "nombre": "string", "descripcion": "string", "precio": number, "stock": number, "activo": boolean }` |
| GET    | `/productos`     | Lista todos los productos  | -                                                                                                                           |
| GET    | `/productos/:id` | Obtiene un producto por id | -                                                                                                                           |
| PATCH  | `/productos/:id` | Actualiza un producto      | Campos parciales del create                                                                                                 |
| DELETE | `/productos/:id` | Elimina un producto        | -                                                                                                                           |

## Entidades

### User

| Campo     | Tipo SQLite  | Descripción                      |
| --------- | ------------ | -------------------------------- |
| id        | integer (PK) | Identificador autoincremental    |
| nombre    | text         | Nombre del usuario               |
| email     | text (único) | Correo electrónico               |
| password  | text         | Contraseña hasheada con bcryptjs |
| createdAt | text         | Fecha de creación (ISO 8601)     |

### Producto

| Campo       | Tipo SQLite   | Descripción                     |
| ----------- | ------------- | ------------------------------- |
| id          | integer (PK)  | Identificador autoincremental   |
| codigo      | text          | Código del producto             |
| nombre      | text          | Nombre del producto             |
| descripcion | text          | Descripción opcional            |
| precio      | real          | Precio unitario                 |
| stock       | integer       | Cantidad en stock               |
| activo      | integer (0/1) | Estado del producto (default 1) |
| createdAt   | text          | Fecha de creación (ISO 8601)    |

## Arquitectura

- **Modularidad**: cada dominio de negocio tiene su propio módulo NestJS.
- **DTOs**: validación de entrada con `class-validator` y transformación automática con `ValidationPipe` global.
- **Servicios**: contienen la lógica de negocio. Los controladores solo enrutan y delegan.
- **Repositorios**: inyección de `Repository<T>` de TypeORM para acceso a datos.
- **Seguridad**: contraseñas hasheadas con bcryptjs; rutas protegidas con `JwtAuthGuard`.
