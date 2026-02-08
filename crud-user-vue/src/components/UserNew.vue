<script setup>
//importo la libreria que usare en el componente UserNew.vue
import { ref } from 'vue';

//creo la constante props, usando un prop para mostrar el dato
const props = defineProps({
    user: {
        type: Object,
    }
});

//variable formNewUser que tiene como contenido todo el dato del objeto user
const formNewUser = ref({...props.user});

//variable emit que maneja el evento
const emit = defineEmits(['agregarUsuario']);

//Funcion para validar que el email tenga el formato correcto
function esEmailValido(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

//Funcion para agregar un nuevo usuario
function agregar(){
    
    //Valido que tenga contenido, si no muestro un mensaje de error.
    if (!formNewUser.value.name || !formNewUser.value.email) {
        alert("Campos básicos requeridos");
        return;
    };

    //Valido que el correo tenga el formato requerido, si no es asi, muestra un mensaje de error.
    if(!esEmailValido(formNewUser.value.email)){
        alert("El correo es invalido.");
        return;
    }

    //envio el aviso del evento al padre 
    emit('agregarUsuario', { ...formNewUser.value });
    
    //limpio el contenido de los inputs
    formNewUser.value = { name: '', username: '', email: '', phone: '' };
};

</script>

<template>
    <h2>Agregar nuevo usuario</h2>

    <!-- Formulario para poder agregar un nuevo usuario a la lista -->
    <label for="nombre">Nombre: </label>
    <input type="text" id="nombre" v-model="formNewUser.name" placeholder="Nombre de usuario" required>
    <label for="username">Username: </label>
    <input type="text" id="username" v-model="formNewUser.username" placeholder="Ingresa el username" required>
    <label for="email">Email: </label>
    <input type="email" id="email" v-model="formNewUser.email" placeholder="Ingresa el email" required pattern="[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}$">
    <label for="telefono">telefono</label>
    <input type="tel" id="telefono" v-model="formNewUser.phone" placeholder="987-654-321" required app> 

    <!-- Boton para iniciar el evento -->
    <button @click="agregar">Agregar</button>
</template>

<style scoped>
/* estilos del componente de UserNew.vue */
h2 {
  margin-bottom: 10px;
}
label{
    font-size: 1.2rem;
}
input {
  display: block;
  width: 100%;
  margin-bottom: 8px;
  padding: 6px;
  border: 1px solid #ccc;
  border-radius: 4px;
  color: white;
}

button {
  padding: 6px 12px;
  background-color: #2e86de;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #1b4f72;
}
</style>