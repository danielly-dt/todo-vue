<script setup>
import {reactive} from 'vue';               //importando a função reactive do vue para criar um objeto reativo

const estado = reactive({                   //criando um objeto reativo chamado estado
  filtro: 'todas',                          //filtro inicial para exibir todas as tarefas
  tarefaTemp: '',                           //variável temporária para armazenar a descrição da nova tarefa
  tarefas: [                                //array de tarefas iniciais
    {
      titulo: 'Estudar ES6',               //descrição da tarefa
      finalizada: false,                    //indica se a tarefa foi finalizada ou não
    },
    {
      titulo: 'Estudar SASS',
      finalizada: false,
    },
    {
      titulo: 'Ir para academia',
      finalizada: true,
    }

  ]
})
  const getTarefasPendentes = () => {                                //função para filtrar as tarefas pendentes
    return estado.tarefas.filter(tarefa => !tarefa.finalizada)       // ! significa "não", então estamos filtrando as tarefas que não estão finalizadas
  }

    const getTarefasFinalizadas = () => {                           // mesmo que a função acima, mas para filtrar as tarefas finalizadas
    return estado.tarefas.filter(tarefa => tarefa.finalizada)       //metodo filter para filtrar as tarefas finalizadas
  }

  const getTarefasFiltradas = () => {                               //essa função decide qual lista será exibida com base no filtro selecionado pelo usuário
    const { filtro} = estado;                                       //chamada de desestruturação para pegar o valor do filtro do estado

    switch(filtro){                                                 // é parecido a um if, mas é mais limpo quando temos várias condições
      case 'pendentes':
        return getTarefasPendentes();
      case 'finalizadas':
        return getTarefasFinalizadas();
      default:
        return estado.tarefas
    }
  }

  const cadastrarTarefa = () => {                           // cadastrar uma nova tarefa, adicionando ao array de tarefas
    const tarefaNova = {                                    // cria nova tarefa
      titulo: estado.tarefaTemp,                            // O título será exatamente o que foi digitado.
      finalizada: false                                     //indica se a tarefa foi finalizada ou não
    }
    estado.tarefas.push(tarefaNova);                        // metodo
    estado.tarefaTemp = '';                                 // adiciona um novo item ao final do array
  }


</script>

<template>                                                 <!-- template é a parte visual do componente, onde definimos a estrutura HTML que será renderizada na tela -->
<div class="container">                                    <!--classe do bootstrap para centralizar o conteúdo -->
  <header class=" p-5 mb-4 mt-4 bg-light rounded-3">       <!--conteudo do título -->
    <h1>Minhas Tarefas</h1>  //titulo da pagina
    <p> voce possui {{ getTarefasPendentes().length }} tarefas pendentes</p> <!-- contador -->
  </header>
  <form @submit.prevent="cadastrarTarefa">                  <!--formulario para cadastrar tarefas-->
  <div class="row">
    <div class="col">
      <input :value="estado.tarefaTemp" @change="evento => estado.tarefaTemp = evento.target.value" required type="text" placeholder="descrição da tarefa" class="form-control"> <!-- campo de texto(:value="estado.tarefaTemp"; usuario altera o texto:@change="evento => estado.tarefaTemp = evento.target.value"), o Vue copia esse texto para estado.tarefaTemp -->
    </div>
    <div class="col-md-2">
      <button type="submit" class="btn btn-primary">Cadastrar</button>                            <!-- botão envia formulario -->
    </div>
    <div class="col-md-2">
      <select @change="evento => estado.filtro = evento.target.value" class="form-control">       <!--quando o usuario muda de opção(@change); e quando escolhe (estado filtro)-->
      <option value="todas">Todas tarefas</option>
      <option value="pendentes">Pendentes</option>
      <option value="finalizadas">Finalizadas</option>
      </select>
    </div>
  </div>
</form>

<ul class="list-group mt-4"> 
<li class="list-group-item" v-for="tarefa in getTarefasFiltradas()">                              <!--lista, O v-for funciona como um for do JavaScript. para cada tarefa cria um <li>-->
<input @change="evento => tarefa.finalizada = evento.target.checked" :checked="tarefa.finalizada" :id="tarefa.titulo" type="checkbox"> <!-- mudança de valor, verdadeiro ou falso -->
<label :class="{ done: tarefa.finalizada}" class="ms-3" :for="tarefa.titulo"> <!--Vue, coloque a classe done somente se tarefa.finalizada for verdadeira." -->
  {{ tarefa.titulo }}
    </label>
  </li>
</ul>
</div>

</template>

<style scoped>                          /* aqui é CSS, a classe done é aplicada quando a tarefa é finalizada, e o texto da tarefa será riscado */

.done{
  text-decoration: line-through;        
}

</style>