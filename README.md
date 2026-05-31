# ⚛️ React Interactive To-Do List

Una aplicación moderna, responsiva e interactiva de gestión de tareas diarias desarrollada en **React (JavaScript)**. Diseñada bajo principios de componentización limpia y persistencia local para asegurar una experiencia de usuario fluida y sin fricciones.

[![React](https://img.shields.io/badge/React-18.x-blue?style=flat-square&logo=react)](https://react.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=flat-square&logo=javascript)](https://developer.mozilla.org/es/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-Custom-orange?style=flat-square&logo=css3)](https://www.w3.org/Style/CSS/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

---

## 🌟 Características Clave

*   **Creación Ágil de Tareas:** Agrega actividades con títulos claros de forma instantánea.
*   **Edición in-place:** Edita y actualiza tareas ya creadas directamente en la lista sin perder el foco.
*   **Control de Estado:** Marca tareas como completadas para llevar un control visual exacto de tus metas del día.
*   **Persistencia con LocalStorage:** Las tareas se guardan automáticamente en la memoria local de tu navegador, evitando la pérdida de información al refrescar la página.
*   **Diseño 100% Responsivo:** Interfaz completamente fluida adaptada a dispositivos móviles, tablets y ordenadores de escritorio.

---

## 🛠️ Tecnologías y Arquitectura

*   **Frontend Library:** React (Functional Components & Hooks)
*   **Gestión de Estado Local:** Hook de React `useState`
*   **Persistencia:** API nativa del navegador `window.localStorage`
*   **Estilos:** Hojas de estilos en cascada CSS3 semánticas y adaptativas.

---

## 🚀 Instalación y Despliegue Local

Sigue estos sencillos pasos para clonar y ejecutar el proyecto en tu entorno local:

### 1. Requisitos Previos
Asegúrate de tener instalado [Node.js](https://nodejs.org/) (versión 16.x o superior) y npm en tu máquina.

### 2. Clonar el Repositorio
```bash
git clone https://github.com/bryanruiz1028/react-todo-list.git
cd react-todo-list
```

### 3. Instalar Dependencias
```bash
npm install
```

### 4. Iniciar el Servidor de Desarrollo
```bash
npm start
```
El servidor se iniciará automáticamente en `http://localhost:3000`.

---

## 📂 Estructura del Código Fuente

```text
src/
├── components/          # Componentes independientes de la aplicación
│   ├── TodoForm.js     # Formulario de entrada de nuevas tareas
│   ├── TodoItem.js     # Representación individual y edición de cada tarea
│   └── TodoList.js     # Contenedor de la lista y lógica central
├── App.js               # Componente principal y punto de entrada lógico
├── App.css              # Hoja de estilos del diseño responsivo
└── index.js             # Renderizado raíz de la aplicación en el DOM
```

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - mira el archivo [LICENSE](LICENSE) para más detalles.
