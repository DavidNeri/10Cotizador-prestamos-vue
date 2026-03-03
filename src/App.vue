<script setup>
import {reactive, ref, computed, watch} from 'vue';
import Boton from './components/Button.vue';
import {calcularPagoMensual, calcularPagoTotal} from '../helpers/index.js'

const MIN = 20;
const MAX=20000;
const STEP = ref(50);

const montoSolicitado = ref(10000);

const meses = ref(6);

const pagoTotal = ref(computed(()=> calcularPagoTotal(montoSolicitado.value, meses.value)))
const pagoMensual = ref(calcularPagoMensual(pagoTotal.value,meses.value))

const handleChangeMoney=(e)=> montoSolicitado.value = +e.target.value;

const formatearMonto = (monto)=>{
  const formatter = new Intl.NumberFormat('en-US',{
    style:"currency",
    currency:'USD'
  }) 
  return formatter.format(monto)
}

watch([pagoTotal, meses],()=>{
    pagoMensual.value = calcularPagoMensual(pagoTotal.value,meses.value)
  } )

function handleChangeMonth(e){
  meses.value = Number(e.target.value)
}

function handleIncremento(texto){
  montoSolicitado.value = Number(montoSolicitado.value) + Number(STEP.value)
  console.log(texto);
}

function handleDecremento(texto){
  montoSolicitado.value = Number(montoSolicitado.value) - Number(STEP.value)
  console.log(texto);
}


</script>

<template>
  <div class="my-20 max-w-lg mx-auto shadow p-10 bg-white">
    <p class="text-3xl m-2.5 font-bold text-gray-600">¿Cúanto <span class="text-blue-500">dinero</span> necesitas?</p> 

    <Boton
      :operador="'-'"
      :float="'float-left'"
      :mitexto="`El monto solicitado es ${montoSolicitado}`"
      @fn="handleDecremento"
    />

    <boton
      :operador="'+'"
      :float="'float-right'"
      :mitexto="`El monto solicitado es ${montoSolicitado}`"
      @fn="handleIncremento"
    
    />    
    
    <input type="range"
    class="w-full"
    :min="MIN"
    :max="MAX"
    :step="STEP"    
    v-model.number="montoSolicitado"/>

    <!--:value="montoSolicitado"-->
    <!--@input="handleChangeMoney"-->

    <p class="text-4xl font-semibold text-green-700 font-serif-expanded">{{formatearMonto(montoSolicitado)}}</p>

    <select class="block w-full font-stretch-95% bg-blue-500 text-md font-semibold rounded-md p-2.5 m-2.5"      
      v-on:change="handleChangeMonth"
      :value="meses">     

      <option value="6">6 Meses</option>
    
      <option value="12">12 meses</option>
      <option value="24">24 Meses</option>
    </select>

    <div className='bg-gray-300 rounded-2xl h-auto mt-8 w-full content-center p-4'>
      <h1 className='text-3xl font-bold text-blue-500 text-center p-2' >Resumen de pagos</h1>
      <p className='text-xl text-gray-500 text-center font-bold'>{{ `Meses: ${meses.valueOf()}`}}</p>
      <p v-text="`Pago Total ${formatearMonto(pagoTotal)}`"className='text-xl text-gray-500 text-center font-bold'></p>
      <p className='text-xl text-gray-500 text-center font-bold'>{{ `Pago Mensual: ${formatearMonto(pagoMensual)}` }}</p>
      
    </div>


  </div>
</template>

<style scoped>

</style>
