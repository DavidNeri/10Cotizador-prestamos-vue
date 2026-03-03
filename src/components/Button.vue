<script setup>
const props = defineProps({
     operador: String,
     float: String,
     mitexto: String
     //fn: Function
     
})
</script>

<template>
     <button :class="[`text-white bg-gradient-to-r
          from-green-400 via-green-500 to-green-600 hover:bg-gradient-to-br
          focus:ring-4 focus:outline-none
          font-extrabold text-2xl rounded-4xl px-5 py-2.5 text-center mb-2`, float]"
          v-text="props.operador"
          @click="$emit('fn',[mitexto])"/>
</template>