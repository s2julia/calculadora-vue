<template>
  <div class="container">
    <h1>Calculadora Aritmética</h1>

    <div class="inputs">
      <input type="number" v-model.number="numero1" placeholder="Primeiro número" />
      <input type="number" v-model.number="numero2" placeholder="Segundo número" />

      <select v-model="operacao">
        <option value="soma">Somar</option>
        <option value="subtracao">Subtrair</option>
        <option value="multiplicacao">Multiplicar</option>
        <option value="divisao">Dividir</option>
      </select>
    </div>

    <h2>Resultado: {{ resultado }}</h2>
  </div>
</template>

<script setup>
import { ref, computed } from "vue"

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref("soma")

const resultado = computed(() => {
  switch (operacao.value) {
    case "soma":
      return numero1.value + numero2.value
    case "subtracao":
      return numero1.value - numero2.value
    case "multiplicacao":
      return numero1.value * numero2.value
    case "divisao":
      return numero2.value === 0 ? "Erro: divisão por zero" : numero1.value / numero2.value
  }
})
</script>

<style>
body {
  background: #f7f7f7;
  font-family: Arial;
}

.container {
  width: 400px;
  margin: 40px auto;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 0 10px #0002;
}

.inputs {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
}

input,
select {
  padding: 10px;
  font-size: 16px;
}
</style>
