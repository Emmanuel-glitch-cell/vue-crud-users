<script setup>
//importando las librerias y componentes que se usaran en el archivo App.vue
import { ref, onMounted } from 'vue';
import NewUser from './components/UserNew.vue';
import UserTable from './components/UserTable.vue';
import UserForm from './components/UserForm.vue';

//variables 
const users = ref([]);
const loading = ref(false);
const usuarioAEditar = ref(null);
const nuevoUsuario = ref({});

//peticion con fecth a la api, para obtener y poder mostrar los datos de los usuarios
async function fetchUsers(){
  //loading para el UI
  loading.value = true;

  try{
    const res = await fetch('https://jsonplaceholder.typicode.com/users');

    //manejo de errores si falla la peticion
    if(!res.ok){
      throw new Error("Error al cargar usuarios.");
    }

    //guardo los usuarios en formato json dentro de mi array local
    users.value = await res.json();
  }catch(error){
    console.error(error);
  }finally{
    //se deja de mostrar el loading
    loading.value = false;
  }
}

onMounted(fetchUsers);

//Funcion para agregar usuarios
function agregarUsuario(datos){
  const maxId = users.value.length ? Math.max(...users.value.map(u => u.id)) : 0;
  const nuevo = {
    ...datos,
    id: maxId + 1 
  };

  users.value.push(nuevo);
}

//Funcion para eliminar usuario por id
function eliminar(id){
  const userConfirm = confirm("¿Seguro que desea eliminar al usuario de la lista?");
  if(!userConfirm){
    return;
  };

  users.value = users.value.filter(u => u.id !== id);
}

//Funcion para editar usuario
function editar(usuario){
  usuarioAEditar.value = {...usuario};
}

//Funcion para guardar los datos actualizados del usuario
function guardarEdicion(usuarioActualizado){
  const index = users.value.findIndex(u => u.id === usuarioActualizado.id);
  users.value[index] = usuarioActualizado;
  usuarioAEditar.value = null;
}

//Funcion en caso se cancele la opcion de editar
function cancelarEdicion(){
  usuarioAEditar.value = null;
}


</script>

<template>
  <h1>CRUD de usuarios</h1>


  <!-- Formulario para agregar un nuevo usuario -->
  <NewUser :user="nuevoUsuario" @agregarUsuario="agregarUsuario"></NewUser>

  <!-- Si loading esta en estado true, entonces se muestra -->
  <p v-if="loading">Cargando usuarios...</p>
  
  <!-- Tabla para mostrar los usuarios con sus datos y acciones de eliminar y editar -->
  <UserTable v-else :usuarios="users" @editar="editar" @eliminar="eliminar"></UserTable>

  <!-- Formulario para actualizar los datos del usuario elegido -->
  <UserForm v-if="usuarioAEditar" :user="usuarioAEditar" @guardar="guardarEdicion" @cancelar="cancelarEdicion"></UserForm>
</template>

<style scoped>
/* estilos de la seccion principal App.vue */
h1 {
  text-align: center;
  margin-bottom: 20px;
}

p {
  text-align: center;
  font-weight: bold;
}
</style>