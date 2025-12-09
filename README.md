🚀 Proyecto Web – React + Node.js

Este es un proyecto web desarrollado con React.js en el frontend y Node.js + Express en el backend. El proyecto utiliza Railway como base de datos, Render para el despliegue del backend y Netlify para el despliegue del frontend. El código fuente se gestiona mediante GitHub.


---

🛠️ Tecnologías utilizadas

Frontend: React.js

Backend: Node.js + Express

Base de datos: Railway

Despliegue Frontend: Netlify

Despliegue Backend: Render

Control de versiones: GitHub



---

📦 Instalación y configuración local

1. Clonar el repositorio

git clone https://github.com/tu-usuario/tu-repositorio.git
cd tu-repositorio


---

2. Configurar el frontend (React)

cd client
npm install
npm start

La aplicación se ejecutará en:

http://localhost:3000


---

3. Configurar el backend (Node.js + Express)

cd server
npm install
npm run dev

El servidor se ejecutará en:

http://localhost:5000


---

🔧 Variables de entorno

Crea un archivo .env en la carpeta server con la siguiente estructura:

PORT=5000
DB_HOST=tu_host
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
DB_NAME=tu_base_de_datos


---

🌐 Despliegue del proyecto

Frontend en Netlify

1. Crear una cuenta en Netlify.


2. Conectar el repositorio desde GitHub.


3. Configurar:



Build command: npm run build
Publish directory: build

4. Hacer clic en Deploy.




---

Backend en Render

1. Crear un servicio web en Render.


2. Conectar el repositorio de GitHub.


3. Configurar:



Build command: npm install
Start command: npm start

4. Configurar las variables de entorno en Render.




---

Base de datos en Railway

1. Crear un proyecto en Railway.


2. Crear la base de datos.


3. Copiar las credenciales y colocarlas en las variables de entorno.




---

🗂️ Estructura del proyecto

/project-root
├── /client   # Frontend - React
├── /server   # Backend - Node.js + Express
├── package.json
└── README.md


---

✅ Funcionalidades

Consumo de API desde React

Conexión a base de datos en Railway

Backend desplegado en Render

Frontend desplegado en Netlify

Gestión de versiones con GitHub
