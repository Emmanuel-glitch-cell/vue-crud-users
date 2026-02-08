<script setup>
//importo la libreria ref y watch que usare en este componente
import { ref, watch } from 'vue';

//genero el prop con el dato de user, con su tipo y si es requerido
const props = defineProps({
    user:{
        type: Object,
        required: true
    }
});

//creo mi constante form con el contenido de todo el objeto user
const form = ref({...props.user});

//con watch manejo la actualizacion de los datos antiguos, a los datos finales.
watch(() => props.user, (nuevosDatos) => {
        form.value = {...nuevosDatos}
    }
);


//creo mi constante emit con sus respectivos eventos
const emit = defineEmits(['guardar', 'cancelar']);

//Funcion para guardar edicion, se avisa al padre
function guardar(){
    emit('guardar', form.value);
}
</script>

<template>
    <div style="margin-top:20px; border:1px solid black; padding:10px;">
    <h3>Editar Usuario</h3>
    
    <!-- Formulario para poder editar al usuario -->
    <input type="text" v-model="form.name" placeholder="Nombre" required />
    <input type="text" v-model="form.username" placeholder="Username" required />
    <input type="email" v-model="form.email" placeholder="Email" required pattern="[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}$"/>
    <input type="tel" v-model="form.phone" placeholder="Phone" required />

    <br /><br />

    <!-- Acciones para guardar o cancelar edicion del usuario -->
    <button @click="guardar">Guardar</button>
    <button @click="emit('cancelar')">Cancelar</button>
  </div>
</template>

<style scoped>
/* estilos del componente UserForm.vue */
div {
  margin-top: 20px;
  padding: 15px;
  border: 1px solid #ccc;
  width: 100%;
}

h3 {
  margin-bottom: 10px;
}

input {
  display: block;
  width: 100%;
  margin-bottom: 8px;
  padding: 6px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
}

button {
  padding: 6px 10px;
  margin-right: 5px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:first-of-type {
  background-color: #27ae60;
  color: white;
}

button:last-of-type {
  background-color: #7f8c8d;
  color: white;
}

button:hover {
  opacity: 0.85;
}
</style>