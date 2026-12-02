<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { useRouter } from 'vue-router'

import { useJwtStore } from '@/stores/jwt'
import { apiFetch } from '@/client.js'

const router = useRouter()
const JwtStore = useJwtStore()
const ehSuperAdmin = ref(false)
const menuAberto = ref(false)

async function verificarSuperAdmin() {
  if (!JwtStore.token) {
    ehSuperAdmin.value = false
    return
  }

  try {
    const me = await apiFetch('/staff/me')
    const tipo = String(me.tipo || '')
      .trim()
      .toUpperCase()

    ehSuperAdmin.value = tipo === 'SUPERADMIN'
  } catch (erro) {
    console.error('Erro ao verificar tipo da navbar:', erro)
    ehSuperAdmin.value = false
  }
}

function alternarMenu() {
  menuAberto.value = !menuAberto.value
}

function fecharMenu() {
  menuAberto.value = false
}

function tratarCliqueFora(evento) {
  const navbar = evento.target.closest('.navbar')

  if (!navbar) {
    fecharMenu()
  }
}

function sair() {
  fecharMenu()
  JwtStore.logout()
  router.push('/login')
}

onMounted(() => {
  verificarSuperAdmin()
  document.addEventListener('click', tratarCliqueFora)
})

onBeforeUnmount(() => {
  document.removeEventListener('click', tratarCliqueFora)
})

watch(() => JwtStore.token, verificarSuperAdmin)
</script>

<template>
  <div class="navbar">
    <div class="navbar__top">
      <div class="left__area">
        <RouterLink to="/" class="navbar__icon" @click="fecharMenu">
          <img src="@/assets/images/logo/logo.svg" alt="logo" />
        </RouterLink>
      </div>

      <button type="button" class="navbar__hamburger" :class="{ 'navbar__hamburger--open': menuAberto }" :aria-expanded="menuAberto" aria-label="Abrir menu de navegação" @click.stop="alternarMenu">
        <span></span>
        <span></span>
        <span></span>
      </button>
    </div>

    <div class="navbar__menu" :class="{ 'navbar__menu--open': menuAberto }">
      <div class="navbar__buttons navbar__buttons--account">
        <RouterLink v-if="JwtStore.token" to="/profile" class="card card--profile" active-class="card--active" @click="fecharMenu"> Perfil </RouterLink>

        <button v-if="JwtStore.token" @click="sair" class="card card--logout">Sair</button>

        <RouterLink v-if="ehSuperAdmin" to="/invite" class="card card--invite" active-class="card--active" @click="fecharMenu"> Gerar Convite </RouterLink>
      </div>

      <div class="navbar__buttons navbar__buttons--navigation">
        <RouterLink to="/" class="card card--home" active-class="card--active" @click="fecharMenu"> Início </RouterLink>

        <RouterLink to="/services" class="card card--service" active-class="card--active" @click="fecharMenu"> Serviços </RouterLink>

        <RouterLink to="/about" class="card card--about" active-class="card--active" @click="fecharMenu"> Sobre Nós </RouterLink>

        <RouterLink to="/contact" class="card card--contact" active-class="card--active" @click="fecharMenu"> Contato </RouterLink>

        <RouterLink to="/gallery" class="card card--gallery" active-class="card--active" @click="fecharMenu"> Galeria </RouterLink>
      </div>
    </div>
  </div>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 10;

  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;

  background: var(--kp-mahogany);
  border-bottom: 0.3rem solid var(--kp-gold);
}

.navbar__top {
  display: flex;
  align-items: center;
}

.left__area {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.navbar__menu {
  flex: 1;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}

.navbar__buttons {
  display: flex;
  padding-left: 2rem;
  padding-right: 2rem;
  gap: 3rem;
  margin-right: 5rem;
  font-family: lato, sans-serif;
  color: var(--kp-creme-low);
}

.navbar__buttons--account {
  margin-right: 0;
}

.card::before {
  content: '•';
  margin-right: 0.4rem;
  color: var(--kp-gold-low);
  visibility: hidden;
}

.card:active {
  color: var(--kp-gold-low);
}

.card--active {
  transition: all 200ms ease-in-out;
  color: var(--kp-gold);
}

.card--active::before {
  transition: all 200ms ease-in-out;
  color: var(--kp-gold);
  visibility: visible;
}

.navbar__icon {
  display: inline-block;
  width: fit-content;
  height: fit-content;
  line-height: 0;
}

.navbar__icon img {
  margin: 0.5rem 0 0.6rem 4rem;
  width: 5rem;
  height: auto;
}

.navbar__icon:hover {
  opacity: 80%;
}

.navbar__icon:active {
  opacity: 100%;
}

.card--logout {
  background: none;
  border: none;
  padding: 0;
  margin: 0;
  font: inherit;
  color: inherit;
  cursor: pointer;
  display: inline;
}

.navbar__hamburger {
  display: none;
  width: 2.75rem;
  height: 2.35rem;
  padding: 0.45rem;
  margin: 0 1rem 0 0;
  border: 0.1rem solid var(--kp-gold);
  border-radius: 0.35rem;
  background: transparent;
  cursor: pointer;
  flex-direction: column;
  justify-content: space-between;
}

.navbar__hamburger span {
  display: block;
  width: 100%;
  height: 0.16rem;
  border-radius: 1rem;
  background: var(--kp-creme-low);
  transition:
    transform 200ms ease,
    opacity 200ms ease;
}

.navbar__hamburger--open span:nth-child(1) {
  transform: translateY(0.58rem) rotate(45deg);
}

.navbar__hamburger--open span:nth-child(2) {
  opacity: 0;
}

.navbar__hamburger--open span:nth-child(3) {
  transform: translateY(-0.58rem) rotate(-45deg);
}

@media (max-width: 859px) {
  .navbar {
    display: block;
  }

  .navbar__top {
    min-height: 4.5rem;
    justify-content: space-between;
  }

  .left__area {
    gap: 0;
  }

  .navbar__icon img {
    margin-left: 1rem;
    width: 4.25rem;
  }

  .navbar__hamburger {
    display: flex;
  }

  .navbar__menu {
    display: none;
    flex: none;
    width: 100%;
    padding: 1rem 0 1.35rem;
    border-top: 0.08rem solid rgba(255, 255, 255, 0.15);
    background: var(--kp-mahogany);
  }

  .navbar__menu--open {
    display: block;
  }

  .navbar__menu .navbar__buttons {
    flex-direction: column !important;
  }

  .navbar__buttons {
    width: 100%;
    box-sizing: border-box;
    display: flex !important;
    flex-direction: column !important;
    align-items: stretch;
    gap: 0.35rem;
    margin: 0;
    padding: 0 1.5rem;
  }

  .navbar__buttons--navigation {
    padding-top: 0.35rem;
  }

  .navbar__buttons .card {
    display: block !important;
    width: 100%;
    box-sizing: border-box;
    padding: 0.85rem 0;
    margin: 0;
    line-height: 1.2;
    text-align: left;
    align-self: stretch;
  }

  .navbar__buttons .card--logout {
    display: block !important;
    width: 100%;
    text-align: left;
    align-self: stretch;
  }

  .navbar__buttons .card::before {
    margin-right: 0.5rem;
  }

  .navbar__buttons--account + .navbar__buttons--navigation {
    border-top: 0.08rem solid rgba(255, 255, 255, 0.15);
    margin-top: 0.75rem;
    padding-top: 0.75rem;
  }
}

@media (max-width: 380px) {
  .navbar__icon img {
    width: 3.8rem;
  }

  .navbar__hamburger {
    margin-right: 0.65rem;
  }
}
</style>
