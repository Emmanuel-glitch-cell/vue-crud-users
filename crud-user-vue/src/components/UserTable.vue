<script setup>
//defino props con el contenido de usuarios, con su tipo array y que tiene que ser requerido
defineProps({
    usuarios: {
        type: Array,
        required: true
    }
});

//genero mi constante emit que tendra los eventos
const emit = defineEmits(['eliminar', 'editar']);

//Funcion para eliminar usuarios, evento que avisa al padre
function eliminar(id){
    emit('eliminar', id);
};

//Funcion para editar usuarios, evento que se avisa al padre
function editar(usuario){
    emit('editar', usuario);
}
</script>

<template>
    <!-- Tabla para mostrar los usuarios con sus datos correspondientes. -->
    <table border="1">
        <!-- El encabezado de la tabla -->
        <thead>
            <tr>
                <th>Name</th>
                <th>Username</th>
                <th>Email</th>
                <th>Phone</th>
                <th>Acciones</th>
            </tr>
        </thead>

        <!-- El cuerpo/contenido de cada tabla -->
        <tbody>
            <tr v-for="usuario in usuarios" :key="usuario.id">
                <td>{{ usuario.name }}</td>
                <td>{{ usuario.username }}</td>
                <td>{{ usuario.email }}</td>
                <td>{{ usuario.phone }}</td>
                <td>
                    <!-- Acciones para cada usuario -->
                    <button @click="editar(usuario)">Editar</button>
                    <button @click="eliminar(usuario.id)">Eliminar</button>
                </td>
            </tr>
        </tbody>
    </table>
</template>


<style scoped>
/* estilos del componente UserTable.vue */
table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 20px;
}

th{
    padding: 8px;
    text-align: left;
    color: black;
    font-size: 20px;
}

td {
  padding: 8px;
  text-align: left;
  border: 1px solid #ccc;
}

th {
  background-color: #f2f2f2;
}

button {
  margin-right: 5px;
  padding: 4px 8px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:first-child {
  background-color: #27ae60;
  color: white;
}

button:last-child {
  background-color: #c0392b;
  color: white;
}

button:hover {
  opacity: 0.85;
}
</style>