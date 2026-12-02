<script setup>
import { ref, onMounted } from 'vue'
import { apiFetch } from '@/client.js'

const homeImagem = ref(null)
const contato = ref(null)

async function carregarHome() {
  try {
    const res = await fetch(`${import.meta.env.VITE_API_URL}/home`)
    const dados = await res.json()
    if (dados.imagem_url) {
      homeImagem.value = `${import.meta.env.VITE_API_URL}/upload/home/${dados.imagem_url}?v=${dados.atualizado_em}`
    }
  } catch (e) {
    console.error('Erro ao carregar home:', e)
  }
}

async function carregarContato() {
  try {
    contato.value = await apiFetch('/contato')
  } catch (e) {
    console.warn('Erro ao buscar contato:', e)
  }
}

function whatsappLink() {
  const numBruto = contato.value?.whatsapp || contato.value?.telefone || '5516992568812'
  let num = String(numBruto).replace(/\D/g, '')
  if (num && !num.startsWith('55')) num = '55' + num
  return `https://wa.me/${num}?text=${encodeURIComponent('Olá! Gostaria de Agendar um Horário.')}`
}

onMounted(() => {
  carregarHome()
  carregarContato()
})
</script>

<template>
  <section class="-section-hero">
    <img v-if="homeImagem" class="kenia__foto" :src="homeImagem" alt="Kenia Pinheiro" />
    <div class="-hero__overlay" aria-hidden="true"></div>

    <div class="-container">
      <div class="-hero__content">
        <span class="-hero__eyebrow">Sertãozinho · SP</span>
        <h1 class="-hero__logo">Kp</h1>
        <span class="-hero__studio">Studio</span>
        <p class="-hero__subtitle">Especialistas em realizar a beleza natural dos seus cachos</p>

        <div class="-hero__actions">
          <a :href="whatsappLink()" target="_blank" rel="noopener" class="-hero__btn -hero__btn--filled"> Agendar Horário </a>
        </div>
      </div>
    </div>

    <a href="#services" class="-hero__scroll" aria-label="Rolar para serviços">
      <i class="fas fa-chevron-down"></i>
    </a>
  </section>
</template>

<style scoped>
:global(html),
:global(body),
:global(#app) {
  max-width: 100%;
  overflow-x: hidden;
}
.-section-hero {
  position: relative;
  width: 100%;
  max-width: 100%;
  box-sizing: border-box;
  min-height: calc(88vh - 1rem);
  display: flex;
  align-items: center;
  overflow: hidden;
  background: var(--kp-mahogany);
}

.kenia__foto {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  z-index: 0;
  pointer-events: none;
}

.-hero__overlay {
  position: absolute;
  inset: 0;
  z-index: 1;
  pointer-events: none;
  background: rgba(61, 32, 16, 0.35);
}

.-container {
  position: relative;
  box-sizing: border-box;
  max-width: 100%;
  z-index: 2;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 6rem 3rem;
}

.-hero__content {
  min-width: 0;
  max-width: 540px;
  color: var(--kp-creme);
  z-index: 2;
}

.-hero__eyebrow {
  position: relative;
  display: inline-block;
  padding-left: 4rem;
  font-family: var(--font-body);
  font-size: 1.1rem;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: var(--kp-gold);
  margin-bottom: 2.4rem;
}

.-hero__eyebrow::before {
  content: '';
  position: absolute;
  left: 0;
  top: 50%;
  width: 3rem;
  height: 1px;
  background: var(--kp-gold);
}

.-hero__logo {
  font-family: var(--font-script);
  font-size: clamp(10rem, 14vw, 18rem);
  font-weight: 400;
  line-height: 0.85;
  color: var(--kp-creme);
  margin: 0;
}

.-hero__studio {
  display: block;
  font-family: var(--font-body);
  font-size: 1.1rem;
  letter-spacing: 0.5em;
  text-transform: uppercase;
  color: var(--kp-gold);
  margin: 1.2rem 0 3rem;
}

.-hero__studio::before,
.-hero__studio::after {
  content: '•';
  margin: 0 0.8rem;
  color: var(--kp-gold);
}

.-hero__subtitle {
  font-family: var(--font-display);
  font-style: italic;
  font-size: 2.2rem;
  line-height: 1.4;
  color: var(--kp-creme);
  margin: 0 0 3.5rem;
}

.-hero__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 1.2rem;
}

.-hero__btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 1.4rem 3rem;
  font-family: var(--font-body);
  font-size: 1.5rem;
  letter-spacing: 0.08em;
  text-decoration: none;
  border-radius: 2px;
  border: 1px solid transparent;
  transition: all 250ms ease;
  cursor: pointer;
}

.-hero__btn--filled {
  background: var(--kp-gold);
  color: var(--kp-mahogany);
  border-color: var(--kp-gold);
}

/* --- HOVER ALTERADO AQUI --- */
.-hero__btn--filled:hover {
  background: var(--kp-vinho);
  color: var(--kp-creme);
  border-color: var(--kp-vinho);
}

.-hero__scroll {
  position: absolute;
  bottom: 3rem;
  left: 50%;
  transform: translateX(-50%);
  color: var(--kp-creme-low);
  font-size: 1.6rem;
  text-decoration: none;
  z-index: 2;
  animation: hero-bounce 2.4s infinite;
}

@keyframes hero-bounce {
  0%,
  100% {
    transform: translate(-50%, 0);
  }
  50% {
    transform: translate(-50%, 1rem);
  }
}

@media (max-width: 760px) {
  .-section-hero {
    min-height: calc(100svh - 4.5rem);
    background: var(--kp-mahogany);
  }

  .kenia__foto {
    display: block;
    width: 100%;
    max-width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center center;
  }

  .-container {
    box-sizing: border-box;
    width: 100%;
    max-width: 100%;
    padding: 4rem 1.5rem 5rem;
  }

  .-hero__content {
    max-width: 100%;
  }

  .-hero__eyebrow {
    padding-left: 2.8rem;
    margin-bottom: 1.5rem;
    font-size: 0.85rem;
    letter-spacing: 0.22em;
  }

  .-hero__eyebrow::before {
    width: 2.2rem;
  }

  .-hero__logo {
    font-size: clamp(7rem, 24vw, 11rem);
  }

  .-hero__studio {
    margin: 0.8rem 0 2rem;
    font-size: 0.9rem;
    letter-spacing: 0.32em;
  }

  .-hero__studio::before,
  .-hero__studio::after {
    margin: 0 0.45rem;
  }

  .-hero__subtitle {
    max-width: 28rem;
    font-size: 1.5rem;
    line-height: 1.25;
    margin-bottom: 2rem;
  }

  .-hero__btn {
    padding: 1.1rem 2rem;
    font-size: 1.2rem;
  }

  .-hero__scroll {
    bottom: 1.5rem;
    font-size: 1.35rem;
  }
}
</style>
