
<script setup>
    const exibir = true
    const media = 8
</script>

<template>
    <h1 v-show="exibir"> Leonardo </h1>
    <h1 v-if="exibir">Exemplo de condicional com v-if</h1>

    <!-- testando condicionais -->
    <p v-if="media >= 7">Aprovado(a)</p>
    <p v-else-if="media >= 5">Recuperação</p>
    <p v-else>Reprovado(a)</p>


</template>
