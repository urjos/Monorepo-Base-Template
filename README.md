# 📦 Monorepo con PNPM — Escuela IT Scrapper

Este repositorio contiene un **monorepo** administrado con [PNPM Workspaces](https://pnpm.io/workspaces).  
Aquí se organizan los diferentes entornos del proyecto (`frontend`, `backend`, etc.) bajo una misma estructura.

---

## 🚀 Clonación del proyecto

Clona el repositorio con:

```bash
git clone [URL_DEL_REPO]
cd escuela-it-scrapper
```

---

## 📦 Instalación de dependencias

Instala todas las dependencias del monorepo:

```bash
pnpm install
```

---

## ▶️ Ejecución de los paquetes

Ejecutar todos los entornos en paralelo:

```bash
pnpm run dev
```

Ejecutar un entorno específico:

```bash
pnpm run dev:frontend
pnpm run dev:backend
```

---

## 🏗️ Creación de un monorepo con PNPM

Si quieres replicar la configuración, estos son los pasos:

### 1. Inicializar el proyecto
En la raíz del proyecto, inicializa con:

```bash
pnpm init
```

---

### 2. Configuración del `package.json`

Ejemplo de configuración para un monorepo:

```json
{
  "name": "escuela-it-scrapper",
  "version": "1.0.0",
  "private": true, **
  "type": "module",
  "workspaces": [
    "packages/*"
  ], **
  "scripts": {
    "install:all": "pnpm install --recursive", **
    "dev": "pnpm --parallel --filter ./packages/* run dev", **
    "dev:frontend": "pnpm --filter ./packages/frontend run dev",
    "dev:backend": "pnpm --filter ./packages/backend run dev",
    "build:frontend": "pnpm --filter ./packages/frontend run build",
    "preview": "pnpm --filter ./packages/frontend run preview",
    "start": "pnpm --filter ./packages/backend run start",
    "lint": "pnpm --recursive run lint",
    "clean": "pnpm --recursive run clean || true"
  },
  "devDependencies": {
    "vite-tsconfig-paths": "^5.1.4"
  }
}
```

---

### 3. Configuración del archivo `pnpm-workspace.yaml`

Crea el archivo en la raíz con el siguiente contenido:

```yaml
packages:
  - packages/*
```

---

### 4. Estructura de carpetas recomendada

```
.
├── packages/
│   ├── frontend/   # Proyecto de frontend (ej: Vite + React)
│   ├── backend/    # Proyecto de backend (ej: Flask, Express, etc.)
│   └── ...         # Otros módulos/librerías compartidas
├── pnpm-workspace.yaml
├── package.json
└── README.md
```

---

## 🔧 Scripts útiles

- `pnpm dev` → Levanta todos los entornos en paralelo.  
- `pnpm dev:frontend` → Levanta solo el frontend.  
- `pnpm dev:backend` → Levanta solo el backend.  
- `pnpm build:frontend` → Compila el frontend.  
- `pnpm preview` → Sirve el frontend compilado.  
- `pnpm start` → Inicia el backend.  
- `pnpm lint` → Corre el linter en todos los paquetes.  
- `pnpm clean` → Limpia dependencias y build cache.  

---

## 🤝 Contribución

1. Haz un fork del repo.  
2. Crea una rama:  
   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```
3. Haz commit de tus cambios:  
   ```bash
   git commit -m "feat: nueva funcionalidad"
   ```
4. Haz push:  
   ```bash
   git push origin feature/nueva-funcionalidad
   ```
5. Abre un Pull Request 🚀.  

---

## 🎨 Configuración del Backend con Node

### 1. Inicializamos Node.js en la carpeta:
Dentro de `backend/` ejecutamos la siguiente linea de codigo:
```bash
pnpm init
```

### 2. Instalamos las dependencias necesarias:
```bash
pnpm install express dotenv cors
```
### 3. Dentro de package.js colocamos esto:
```js
"scripts": {
    "dev": "node index.js"
  },
```

### 3. Probamos con un index,js donde pondremos un LOG:
Ojo: Ejecutamos en la raiz del proyecto esta linea:
```bash
pnpm run dev
```

## 🎨 Configuración del Frontend con Vite + React + TailwindCSS

### 1. Crear el proyecto con Vite
Dentro de `packages/` crea el frontend con:

```bash
cd packages/frontend
```
Dentro de `frontend/`:
```bash
pnpm create vite@latest .
```

Elige las opciones:
- Framework: `React` **Puede ser otro
- Variante: `JavaScript` o `TypeScript` (según prefieras)

Luego instala dependencias:

```bash
pnpm install
```

---

### 2. Instalar TailwindCSS
En la carpeta `frontend`, instala Tailwind y sus dependencias:

```bash
pnpm install tailwindcss @tailwindcss/vite
```
* Solo lo creará en frontend
---

### 3. Configuración de `style.css`
Edita el archivo para que use Tailwind:

```css
@import "tailwindcss";
```

---

### 4. Crea el archivo `vite.config.ts`
Colocas el siguiente codigo:

```ts
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});

```

---

### 5. Ejemplo en main.js para ver el funcionamiento de Tailwind
Ejemplo:

```js
import "./style.css";

document.querySelector("#app").innerHTML = `
  <div class="text-red-500">  
    Lorem ipsum dolor sit amet consectetur, adipisicing elit. Ducimus, vel. Dignissimos itaque ad eveniet ducimus neque autem amet nulla. Aperiam quod odio commodi unde assumenda inventore id maxime vero natus.
  </div>
`;

setupCounter(document.querySelector("#counter"));

```

---

### 6. Levantar el frontend
Corre el proyecto para verificar que todo funciona:

```bash
pnpm run dev
```
* Ejecuta desde la raiz del proyecto. Si has configurado el package.json de la raiz del proyecto correctamente abrirá Vite y Node.

---

## 📜 Licencia

Este proyecto está bajo la licencia MIT.  
