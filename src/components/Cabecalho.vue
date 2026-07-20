<script setup>
const props = defineProps(['tarefasPendentes']) //definindo a propriedade tarefasPendentes, que será recebida do componente pai (App.vue)
</script>

<template>
    <header class=" p-5 mb-4 mt-4 bg-light rounded-3"> <!--conteudo do título -->
        <h1>Minhas Tarefas</h1> 
        <p> voce possui {{ props.tarefasPendentes }} tarefas pendentes</p> <!-- contador -->
    </header>
</template>
