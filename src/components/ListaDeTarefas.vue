<script setup>
    const props = defineProps(['tarefas']); //definindo a propriedade getTarefasFiltradas, que será recebida do componente pai (App.vue)


</script>

<template>
    <ul v-if="props.tarefas.length > 0"class="list-group mt-4">            <!--  desafio do prof -->
        <li class="list-group-item" v-for="tarefa in props.tarefas">
            <input @change="evento => tarefa.finalizada = evento.target.checked" :checked="tarefa.finalizada"
                :id="tarefa.titulo" type="checkbox"> 
            <label :class="{ done: tarefa.finalizada }" class="ms-3" :for="tarefa.titulo"> 
                {{ tarefa.titulo }}
            </label>
        </li>
    </ul>
                <p v-else class="text-center mt-4">                   <!--  desafio do prof -->
                    Não existem tarefas pendentes.
                </p>

</template>

<style scoped>                          
.done{
    text-decoration: line-through;        
}
</style>