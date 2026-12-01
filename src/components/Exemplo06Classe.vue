<script setup>
    let validacao = false
</script>

<template>
    <p :class="validacao ? 'ok' : 'falha'"> 
        PPA, verificar/tirar dúvidas no código.
        </br>
        Acompanhar documentos
    </p>
</template>

<style scope>
    .ok {color:green;}
    .falha {color:red;}
</style>