# CRUD de Usuarios - Vue.js

Aplicación web desarrollada en Vue.js 3 que implementa un sistema CRUD completo para la gestión de usuarios, consumiendo datos desde una API pública y manejando el estado de forma local.

---

## Tecnologías utilizadas

- Vue.js 3 (Composition API)
- JavaScript
- HTML5
- CSS3
- API pública: https://jsonplaceholder.typicode.com/users

---

## 📋 Funcionalidades

### ✔ Listado de usuarios
- Obtiene los usuarios desde una API pública.
- Muestra un indicador de carga mientras se obtienen los datos.
- Presenta la información en una tabla con:
  - Name
  - Username
  - Email
  - Phone

### Agregar usuario
- Formulario para crear nuevos usuarios.
- Validación básica de campos obligatorios.
- Validación de correo electrónico.
- Los usuarios se agregan únicamente al estado local.
- El ID se genera automáticamente.

### Editar usuario
- Permite editar un usuario existente.
- El formulario se carga con los datos actuales.
- Actualiza el usuario por su ID en el array local.
- Opción para cancelar la edición.

### Eliminar usuario
- Botón de eliminación por usuario.
- Confirmación antes de eliminar.
- Eliminación directa del estado local.

---

## Arquitectura

- El estado principal (usuarios) vive en el componente padre (`App.vue`).
- Los componentes hijos se comunican mediante **props y emits**.
- Separación de responsabilidades:
  - `UserTable.vue`: visualización de usuarios
  - `UserNew.vue`: creación de usuarios
  - `UserForm.vue`: edición de usuarios

---

## Responsive Design

- Diseño adaptable a dispositivos móviles.
- La tabla permite desplazamiento horizontal en pantallas pequeñas.
- Formularios organizados en columnas flexibles.

---

## Instalación y ejecución

```bash
# Instalar dependencias
npm install

# Ejecutar proyecto en modo desarrollo
npm run dev