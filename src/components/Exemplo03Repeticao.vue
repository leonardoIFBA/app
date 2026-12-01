
<script setup>
    const nomes = ['João', 'Maria', 'Jose', 'Daniel', 'Zé']
</script>

<template>
    <h1> Exemplo diretiva v-for </h1>
    <ul>
        <li v-for="nome in nomes">{{nome}}</li>
    </ul>
</template>