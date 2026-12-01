<script setup>
    import {ref} from 'vue'
    let msg = ref('Leo')
</script>

<template>
    <input type="text" v-model="msg"></input>
    <p>{{msg}}</p>
</template>