<script setup>
import { computed, onMounted, ref } from 'vue'
import { apiFetch } from '@/client.js'

const props = defineProps({
  pacote: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['close'])
const currentStep = ref('professional')
const selectedProfessional = ref(null)
const contatoSalao = ref(null)

function urlImagemProfissional(nome) {
  if (!nome) return null
  if (nome.startsWith('http')) return nome
  return `${import.meta.env.VITE_API_URL}/upload/perfil/${nome}`
}

function urlImagemPacote(nome) {
  if (!nome) return null
  if (nome.startsWith('http')) return nome
  return `${import.meta.env.VITE_API_URL}/upload/pacote/${nome}`
}

function inicial(nome) {
  return (nome || '?').charAt(0).toUpperCase()
}

function formatarPreco(valor) {
  return `R$ ${Number(valor || 0)
    .toFixed(2)
    .replace('.', ',')}`
}

const profissionais = computed(() => {
  const mapa = new Map()
  for (const item of props.pacote.itens || []) {
    const nome = item.nome_profissional || 'Profissional não identificada'
    const chave = item.id_profissional || nome
    if (!mapa.has(chave)) {
      mapa.set(chave, {
        id: chave,
        nome,
        imagem_url: item.imagem_profissional_url,
      })
    }
  }
  if (mapa.size === 0 && props.pacote.nome_profissional) {
    mapa.set(props.pacote.id_profissional || props.pacote.nome_profissional, {
      id: props.pacote.id_profissional || props.pacote.nome_profissional,
      nome: props.pacote.nome_profissional,
      imagem_url: props.pacote.imagem_profissional_url,
    })
  }
  return [...mapa.values()]
})

const itensDaProfissional = computed(() => {
  if (!selectedProfessional.value) return []
  return (props.pacote.itens || []).filter((item) => {
    const idItem = item.id_profissional
    return idItem ? idItem === selectedProfessional.value.id : true
  })
})

function selecionarProfissional(profissional) {
  selectedProfessional.value = profissional
  currentStep.value = 'items'
}

function voltar() {
  selectedProfessional.value = null
  currentStep.value = 'professional'
}

function formatarTelefone(valor) {
  let numero = String(valor || '').replace(/\D/g, '')
  if (numero && !numero.startsWith('55')) numero = `55${numero}`
  return numero
}

const whatsappLink = computed(() => {
  const numero = formatarTelefone(contatoSalao.value?.whatsapp || contatoSalao.value?.telefone)
  if (!numero || !selectedProfessional.value) return '#'

  const linhas = [`Olá! Gostaria de agendar o pacote: *${props.pacote.nome}*`, `- profissional: ${selectedProfessional.value.nome}`, `- valor total: ${formatarPreco(props.pacote.preco)}`, '', `{ ${itensDaProfissional.value.map((item) => `${item.quantidade}x ${item.nome_subservico}`).join(' | ')} }`]
  return `https://wa.me/${numero}?text=${encodeURIComponent(linhas.join('\n'))}`
})

onMounted(async () => {
  try {
    contatoSalao.value = await apiFetch('/contato')
  } catch (erro) {
    console.warn('Não foi possível carregar o contato para o WhatsApp.', erro)
  }
})
</script>

<template>
  <section class="Package_booking_modal">
    <div class="Package_booking_modal_background" @click.self="emit('close')">
      <div class="Package_booking_modal_box">
        <div class="Package_booking_modal_image" :style="pacote.imagem_url ? { backgroundImage: `url(${urlImagemPacote(pacote.imagem_url)})` } : {}">
          <div class="Package_booking_modal_image_text">
            <p>PACOTE</p>
            <h1>{{ pacote.nome }}</h1>
          </div>
          <button class="Package_booking_modal_close" aria-label="Fechar" @click="emit('close')">
            <i class="fa-solid fa-x"></i>
          </button>
        </div>

        <div class="Package_booking_modal_content">
          <div class="Package_booking_modal_nav">
            <button v-if="currentStep === 'items'" class="Package_booking_back" @click="voltar">
              <i class="fa-solid fa-arrow-left"></i>
              Voltar
            </button>
            <span v-else></span>
            <span class="Package_booking_step">{{ currentStep === 'professional' ? '1 / 2' : '2 / 2' }}</span>
          </div>

          <div v-if="currentStep === 'professional'" class="Package_booking_section">
            <div class="Package_booking_modal_title">
              <span>Escolha a profissional</span>
              <strong>{{ formatarPreco(pacote.preco) }}</strong>
            </div>
            <p v-if="pacote.descricao" class="Package_booking_description">{{ pacote.descricao }}</p>
            <div v-if="profissionais.length" class="Package_booking_professionals">
              <button v-for="profissional in profissionais" :key="profissional.id" class="Package_booking_professional" @click="selecionarProfissional(profissional)">
                <img v-if="profissional.imagem_url" :src="urlImagemProfissional(profissional.imagem_url)" :alt="profissional.nome" />
                <div v-else class="Package_booking_avatar">{{ inicial(profissional.nome) }}</div>
                <strong>{{ profissional.nome }}</strong>
                <i class="fa-solid fa-arrow-right Package_booking_arrow"></i>
              </button>
            </div>
            <p v-else class="Package_booking_empty">Profissional não identificada.</p>
          </div>

          <div v-else class="Package_booking_section">
            <div class="Package_booking_modal_title">
              <span>Subserviços incluídos</span>
              <strong>{{ formatarPreco(pacote.preco) }}</strong>
            </div>
            <p v-if="pacote.descricao" class="Package_booking_description">{{ pacote.descricao }}</p>
            <p class="Package_booking_professional_selected">
              Profissional: <strong>{{ selectedProfessional?.nome }}</strong>
            </p>
            <div v-if="itensDaProfissional.length" class="Package_booking_items">
              <div v-for="item in itensDaProfissional" :key="item.id" class="Package_booking_item">
                <span>{{ item.nome_subservico }}</span>
                <strong>{{ item.quantidade }}x</strong>
              </div>
            </div>
            <p v-else class="Package_booking_empty">Nenhum subserviço informado.</p>
            <a :href="whatsappLink" target="_blank" rel="noopener" class="Package_booking_whatsapp" :class="{ Package_booking_whatsapp_disabled: whatsappLink === '#' }" @click="whatsappLink === '#' && $event.preventDefault()">
              <i class="fa-brands fa-whatsapp"></i>
              Enviar mensagem no WhatsApp
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.Package_booking_modal_background {
  position: fixed;
  inset: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
  background: #00000099;
  padding: 16px;
}
.Package_booking_modal_box {
  width: min(560px, 100%);
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  background: #faf7f2;
  border: 1px solid #c9a66b;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.35);
}
.Package_booking_modal_image {
  position: relative;
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  padding: 16px;
  width: 100%;
  height: 140px;
  flex-shrink: 0;
  background-color: #3d2010;
  background-image: linear-gradient(135deg, #6b1d2c, #3d2010);
  background-size: cover;
  background-position: center;
  border-bottom: 1px solid #c9a66b;
}
.Package_booking_modal_image_text {
  padding: 8px 14px;
  border-radius: 8px;
  background: rgba(30, 18, 10, 0.72);
}
.Package_booking_modal_image_text p {
  color: #c9a66b;
  font-family: 'Lato', sans-serif;
  font-size: 10.5px;
  letter-spacing: 2px;
  font-weight: 600;
  margin: 0 0 2px;
}
.Package_booking_modal_image_text h1 {
  color: #f5ebdd;
  font-family: 'Playfair Display', serif;
  font-size: 19px;
  font-weight: 700;
  margin: 0;
  line-height: 1.15;
}
.Package_booking_modal_close {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  border: none;
  background: rgba(250, 247, 242, 0.9);
  color: #651f2a;
  font-size: 14px;
  cursor: pointer;
}
.Package_booking_modal_content {
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding: 20px;
  overflow-y: auto;
}
.Package_booking_modal_nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 28px;
}
.Package_booking_back {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  border: 1px solid #c9a66b;
  border-radius: 50px;
  background: transparent;
  color: #651f2a;
  font-family: 'Lato', sans-serif;
  font-size: 12px;
  cursor: pointer;
}
.Package_booking_step {
  color: #c9a66b;
  font-family: 'Lato', sans-serif;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 1px;
}
.Package_booking_modal_title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding-bottom: 12px;
  border-bottom: 1px solid #c9a66b80;
  font-family: 'Lato', sans-serif;
  color: #3d2010;
}
.Package_booking_modal_title strong {
  color: #651f2a;
  font-size: 17px;
}
.Package_booking_description {
  margin: -2px 0 2px;
  color: #3d2010cc;
  font-family: 'Lato', sans-serif;
  font-size: 13px;
  line-height: 1.4;
  white-space: pre-line;
  word-break: break-word;
}
.Package_booking_section {
  display: flex;
  flex-direction: column;
  gap: 10px;
}
.Package_booking_section h2 {
  margin: 0;
  color: #651f2a;
  font-family: 'Playfair Display', serif;
  font-size: 17px;
}
.Package_booking_professionals {
  display: flex;
  flex-direction: column;
  gap: 8px;
}
.Package_booking_professional {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  padding: 10px 12px;
  background: #ffffff;
  border: 1px solid #c9a66b80;
  border-radius: 10px;
  color: #3d2010;
  font-family: 'Lato', sans-serif;
  text-align: left;
  cursor: pointer;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}
.Package_booking_professional:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
}
.Package_booking_arrow {
  margin-left: auto;
  color: #c9a66b;
  transition: transform 0.2s ease;
}
.Package_booking_professional:hover .Package_booking_arrow {
  transform: translateX(4px);
}
.Package_booking_professional_selected {
  margin: 0;
  color: #3d2010aa;
  font-family: 'Lato', sans-serif;
  font-size: 13px;
}
.Package_booking_professional img,
.Package_booking_avatar {
  width: 46px;
  height: 46px;
  flex-shrink: 0;
  border-radius: 50%;
  object-fit: cover;
  background: #651f2a;
  color: #f5ebdd;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Playfair Display', serif;
  font-size: 20px;
  font-weight: 700;
}
.Package_booking_items {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 12px;
  background: #ffffff;
  border: 1px solid #c9a66b80;
  border-radius: 10px;
}
.Package_booking_item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 8px 0;
  color: #3d2010;
  font-family: 'Lato', sans-serif;
  border-bottom: 1px dashed #c9a66b80;
}
.Package_booking_item:last-child {
  border-bottom: none;
}
.Package_booking_item strong {
  color: #651f2a;
  white-space: nowrap;
}
.Package_booking_empty {
  margin: 0;
  color: #3d2010aa;
  font-family: 'Lato', sans-serif;
  font-size: 13px;
  font-style: italic;
}
.Package_booking_whatsapp {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 14px 20px;
  background: #25d366;
  color: #ffffff;
  font-family: 'Lato', sans-serif;
  font-size: 14px;
  font-weight: 700;
  border-radius: 50px;
  text-decoration: none;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease,
    background 0.2s ease;
}
.Package_booking_whatsapp:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(37, 211, 102, 0.35);
  background: #1fbe5a;
}
.Package_booking_whatsapp_disabled {
  opacity: 0.55;
  cursor: not-allowed;
}
</style>
