<script setup>
    let texto = '<p style="color:red"> Utilizando a diretiva v-html </p>'
</script>

<template>
    <div>{{texto}}</div>

    <div v-html="texto"></div>
</template>