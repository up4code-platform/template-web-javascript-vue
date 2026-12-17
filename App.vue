<script setup>
import { ref } from "vue"

const clicks = ref(0)
</script>

<template>
	<div style="cursor: pointer; font-size: 32px" @click="clicks++">You clicked {{ clicks }} times</div>
</template>
