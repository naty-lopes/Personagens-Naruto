<script setup>
import { ref, computed } from 'vue'
import personagens from '../personagens.json'
import logo from './assets/logo-home.png'
const personagem1 = ref(null)
const personagem2 = ref(null)
const completo = computed(() => !!personagem1.value && !!personagem2.value)
function selecionar(personagem) {
  if (completo.value) return
  if (!personagem1.value) personagem1.value = personagem
  else if (!personagem2.value) personagem2.value = personagem
}
function remover(numero) {
  if (numero === 1) personagem1.value = null
  else personagem2.value = null
}
function imagemAlternativa(event, personagem) {
  if (event.target.src !== personagem.listImage) event.target.src = personagem.listImage
}
</script>
<template>
  <header><img :src="logo" alt="Naruto" class="logo"><h1>Escolha seu personagem</h1></header>
  <main class="arena">
    <section class="jogador" v-for="(personagem, indice) in [personagem1, personagem2]" :key="indice" :class="'jogador-' + (indice + 1)">
      <h2>{{ personagem ? personagem.name : 'Personagem ' + (indice + 1) }}</h2>
      <div class="detalhe" v-if="personagem"><img :src="personagem.detailImage" :alt="personagem.name" @error="imagemAlternativa($event, personagem)"></div>
      <div v-else class="detalhe vazio">Selecione um personagem</div>
      <button class="remover" :disabled="!personagem" @click="remover(indice + 1)">Remover</button>
    </section>
    <section class="centro" aria-label="Seleção de personagens">
      <div class="lista"><button v-for="personagem in personagens" :key="personagem.id" :disabled="completo" :title="personagem.name" :aria-label="personagem.name" @click="selecionar(personagem)"><img :src="personagem.listImage" :alt="personagem.name"></button></div>
      <p aria-live="polite">{{ completo ? 'Remova um personagem para trocar' : 'Escolha o personagem ' + (!personagem1 ? '1' : '2') }}</p>
    </section>
  </main>
</template>
