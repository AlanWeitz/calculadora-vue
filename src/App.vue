<script setup>
import { reactive, computed } from 'vue'

const estado = reactive({
  valor1: 0,
  valor2: 0,
  operacao: '+'
})

const resultado = computed(() => {
  const a = parseFloat(estado.valor1)
  const b = parseFloat(estado.valor2)

  if (Number.isNaN(a) || Number.isNaN(b)) {
    return 0
  }

  switch (estado.operacao) {
    case '+':
      return a + b
    case '-':
      return a - b
    case '*':
      return a * b
    case '/':
      return a === 0 ? "Erro: divisão por zero" : a / b
  }
})
</script>
<template>
  <div class="container">
    <h1 class="titulo">Calculadora Aritmética</h1>
    <div class="calc">
      <input type="number" v-model="estado.valor1" placeholder="1º número" />
      <select v-model="estado.operacao">
        <option value="+">+</option>
        <option value="-">-</option>
        <option value="*">*</option>
        <option value="/">/</option>
      </select>
      <input type="number" v-model="estado.valor2" placeholder="2º número" />

      <label v-if="resultado !== ''" class="resultado">
        = {{ resultado }}
      </label>
    </div>
  </div>
</template>

<style>

html, body {
  margin: 0;
  padding: 0;
  width: 100%;
}

.container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background-color: #2bcbba
}

.titulo {
  text-align: center;
  color: #fff;
  margin-bottom: 30px;
  font-size: 36px;
  font-family: Arial, sans-serif;
}

.calc {
  max-width: 960px;
  width: 80%;
  padding: 60px;

  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;

  background-color: #0fb9b1;
  border: 6px solid #ffffff;
  border-radius: 800px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.3);
}

input, select {
  padding: 10px;
  width: 120px;
  text-align: center;
  border: 2px solid #333;
  border-radius: 10px;
  font-size: 18px;
}

.resultado {
  padding: 10px 15px;
  background: #fff;
  color: #111;
  border: 2px solid #333;
  border-radius: 8px;
  font-weight: bold;
  font-size: 18px;
}
</style>
