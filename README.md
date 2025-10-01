# Backend Node.js con TypeScript

## 🚀 Descripción del Proyecto

Este es un proyecto de backend desarrollado con Node.js y TypeScript. La configuración está establecida para la modernidad y la seguridad de tipos, utilizando un flujo de trabajo que incluye la limpieza del directorio de distribución antes de cada compilación.

**Características Clave:**

- Lenguaje: TypeScript para un desarrollo escalable y libre de errores.

- Servidor: Express para la gestión de rutas y middleware.

- Autenticación: Uso de JSON Web Tokens (jsonwebtoken) y bcryptjs para la gestión segura de contraseñas.

- Entorno: Gestión de variables de entorno segura con dotenv y env-var.

## 🛠️ Instalación y Configuración

Sigue estos pasos para poner en marcha el proyecto en tu entorno local.

### 1. Requisitos Previos

Necesitas tener instalado Node.js (versión recomendada LTS) y npm (o yarn/pnpm).

### 2. Clonar el Repositorio

```
git clone https://github.com/ecarvajal12/backend-node-typescript.git
cd backend-node-typescript
```

### 3. Instalación de Dependencias

```
npm install
# o
yarn install
```

### 4. Variables de Entorno

Este proyecto utiliza variables de entorno. Crea un archivo llamado `.env` en la raíz del proyecto y define las variables que necesites (ej. puerto, claves secretas, URLs de base de datos, etc.).

## ⚙️ Scripts de Ejecución

El archivo `package.json` define tres comandos principales para trabajar con el proyecto.

### 1. Modo Desarrollo (`dev`)

Utiliza `ts-node-dev` para ejecutar el código TypeScript directamente, reiniciando automáticamente el servidor con cada cambio de archivo.

```
npm run dev
# Comando: tsnd --respawn --clear src/app.ts
```

**Punto de entrada:** El servidor se inicia a través de `src/app.ts`.

### 2. Compilación (`build`)

Este comando compila el código TypeScript a JavaScript puro. Es necesario antes de desplegar en producción.

```
npm run build
# Comando: rimraf dist/ && tsc
```

Este script primero usa `rimraf` para eliminar la carpeta `dist/` (limpieza) y luego ejecuta el compilador de TypeScript (`tsc`) para generar los nuevos archivos JavaScript en la carpeta `dist/`.

### 3. Modo Producción (**`start`**)

Una vez que el código ha sido compilado (`npm run build`), puedes iniciar la aplicación usando Node.js directamente.

```
npm start
# Comando: node dist/app.js
```

**Punto de entrada:** La aplicación se ejecuta desde el archivo compilado `dist/app.js`.

## 📦 Dependencias

### Producción (`dependencies`)

| **Paquete**    | **Propósito**                                             |
| -------------- | --------------------------------------------------------- |
| `express`      | Framework web para la gestión de rutas.                   |
| `jsonwebtoken` | Creación y verificación de tokens de autenticación (JWT). |
| `bcryptjs`     | Librería para hashing seguro de contraseñas.              |
| `dotenv`       | Carga variables de entorno desde el archivo `.env`.       |
| `env-var`      | Validación y acceso seguro a las variables de entorno.    |

### Desarrollo (`devDependencies`)

| **Paquete**   | **Propósito**                                                                    |
| ------------- | -------------------------------------------------------------------------------- |
| `typescript`  | El compilador principal de TypeScript.                                           |
| `ts-node-dev` | Ejecuta y reinicia el servidor en modo desarrollo.                               |
| `rimraf`      | Herramienta para limpiar y eliminar directorios (usada en el script `build`).    |
| `@types/*`    | Archivos de definición de tipos para librerías de JavaScript como Express y JWT. |
