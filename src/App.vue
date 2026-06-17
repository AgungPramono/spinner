<template>
  <div class="app-container">
    <!-- Header Controls -->
    <div class="header">
      <h1 class="title">🎡 <span class="accent">Undian Hadiah</span></h1>
      <div class="header-actions">
        <button 
          class="toggle-ui-btn"
          :class="{ active: showUI }"
          @click="showUI = !showUI"
          title="Sembunyikan/Tampilkan UI"
        >
          <span class="icon">{{ showUI ? '👁️' : '👁️‍🗨️' }}</span>
          <span class="label">{{ showUI ? 'Sembunyikan' : 'Tampilkan' }} UI</span>
        </button>

        <button 
          class="fullscreen-btn"
          :class="{ active: isFullscreen }"
          @click="toggleFullscreen"
          :title="isFullscreen ? 'Keluar Layar Penuh (Esc)' : 'Layar Penuh'"
        >
          <span class="icon">{{ isFullscreen ? '🗗' : '🗖' }}</span>
          <span class="label">{{ isFullscreen ? 'Normal' : 'Layar Penuh' }}</span>
        </button>
      </div>
    </div>

    <!-- Main Layout -->
    <div class="main-layout">
      <!-- Spinner Section (Large Center) -->
      <SpinnerWheel
        :entries="currentEntries"
        :spinning="spinning"
        @spin-start="handleSpinStart"
        @spin-end="handleSpinEnd"
        class="spinner-section"
      />

      <!-- Control Panel (Collapsible) -->
      <Transition name="slide">
        <div v-if="showUI" class="control-panel">
          <EntryPanel
            :entries="entries"
            :prizes="prizes"
            :active-mode="spinMode"
            :spinning="spinning"
            @update-mode="setSpinMode"
            @add-entry="addEntry"
            @remove-entry="removeEntry"
            @import-bulk="importBulk"
            @clear-all="clearAll"
          />
        </div>
      </Transition>
    </div>

    <!-- Confetti -->
    <canvas id="confettiCanvas" class="confetti-canvas"></canvas>

    <!-- Result Dialog -->
    <ResultDialog
      :visible="showResult"
      :winner="winner"
      :entries="currentEntries"
      :spin-mode="spinMode"
      @close="closeResult"
      @remove-winner="removeWinner"
    />
  </div>
</template>

<script>
import { ref, reactive, computed, onMounted, onUnmounted } from 'vue'
import SpinnerWheel from './components/SpinnerWheel.vue'
import EntryPanel from './components/EntryPanel.vue'
import ResultDialog from './components/ResultDialog.vue'

export default {
  name: 'App',
  components: {
    SpinnerWheel,
    EntryPanel,
    ResultDialog
  },
  setup() {
    const entries = reactive([
      'Budi Santoso',
      'Siti Rahayu',
      'Ahmad Fauzi',
      'Dewi Lestari',
      'Rizky Pratama',
      'Hana Wijaya',
      'Jamal Hidayat'
    ])

    const prizes = reactive([
      'iPhone 15 Pro',
      'Sepeda Gunung',
      'Smart TV 43"',
      'Voucher Belanja 1 Juta',
      'Speaker Bluetooth',
      'Ransel Eiger',
      'Tumbler Premium'
    ])

    const spinMode = ref('entries') // 'entries' or 'prizes'

    const currentEntries = computed(() => {
      return spinMode.value === 'entries' ? entries : prizes
    })

    const showUI = ref(true)
    const spinning = ref(false)
    const showResult = ref(false)
    const winner = ref(null)
    const confettiAnimId = ref(null)
    const isFullscreen = ref(false)

    const toggleFullscreen = () => {
      if (!document.fullscreenElement) {
        document.documentElement.requestFullscreen()
          .catch((err) => {
            console.error(`Error attempting to enable fullscreen: ${err.message}`)
          })
      } else {
        document.exitFullscreen()
          .catch((err) => {
            console.error(`Error attempting to exit fullscreen: ${err.message}`)
          })
      }
    }

    const handleFullscreenChange = () => {
      isFullscreen.value = !!document.fullscreenElement
    }

    onMounted(() => {
      document.addEventListener('fullscreenchange', handleFullscreenChange)
    })

    onUnmounted(() => {
      document.removeEventListener('fullscreenchange', handleFullscreenChange)
    })

    const COLORS = [
      '#e63946', '#457b9d', '#2a9d8f', '#e9c46a', '#f4a261',
      '#6a4c93', '#1982c4', '#8ac926', '#ff595e', '#6a0572',
      '#0077b6', '#80b918', '#f72585', '#4361ee', '#fb8500'
    ]

    const setSpinMode = (mode) => {
      if (spinning.value) return
      spinMode.value = mode
    }

    const addEntry = (name) => {
      if (spinning.value) return
      const list = spinMode.value === 'entries' ? entries : prizes
      if (name.trim() && !list.includes(name.trim())) {
        list.push(name.trim())
      }
    }

    const removeEntry = (index) => {
      if (spinning.value) return
      const list = spinMode.value === 'entries' ? entries : prizes
      list.splice(index, 1)
    }

    const importBulk = (text) => {
      if (spinning.value) return
      const list = spinMode.value === 'entries' ? entries : prizes
      const names = text.split('\n').map(s => s.trim()).filter(s => s.length > 0)
      names.forEach(name => {
        if (!list.includes(name)) {
          list.push(name)
        }
      })
    }

    const clearAll = () => {
      if (spinning.value) return
      const list = spinMode.value === 'entries' ? entries : prizes
      list.length = 0
    }

    const handleSpinStart = () => {
      spinning.value = true
    }

    const handleSpinEnd = (winnerIndex) => {
      spinning.value = false
      winner.value = currentEntries.value[winnerIndex]
      showResult.value = true
      startConfetti()
    }

    const closeResult = () => {
      showResult.value = false
      stopConfetti()
    }

    const removeWinner = () => {
      if (winner.value) {
        const list = spinMode.value === 'entries' ? entries : prizes
        const idx = list.indexOf(winner.value)
        if (idx > -1) {
          list.splice(idx, 1)
        }
      }
      closeResult()
    }

    const startConfetti = () => {
      const canvas = document.getElementById('confettiCanvas')
      canvas.width = window.innerWidth
      canvas.height = window.innerHeight
      const ctx = canvas.getContext('2d')

      const particles = Array.from({ length: 150 }, () => ({
        x: Math.random() * canvas.width,
        y: -20 - Math.random() * 100,
        w: 8 + Math.random() * 10,
        h: 4 + Math.random() * 6,
        color: COLORS[Math.floor(Math.random() * COLORS.length)],
        rot: Math.random() * Math.PI * 2,
        vx: (Math.random() - 0.5) * 4,
        vy: 2 + Math.random() * 5,
        vrot: (Math.random() - 0.5) * 0.15
      }))

      const draw = () => {
        ctx.clearRect(0, 0, canvas.width, canvas.height)
        
        particles.forEach((p, idx) => {
          p.x += p.vx
          p.y += p.vy
          p.vy += 0.08
          p.rot += p.vrot

          ctx.save()
          ctx.translate(p.x, p.y)
          ctx.rotate(p.rot)
          ctx.fillStyle = p.color
          ctx.globalAlpha = Math.max(0, 1 - (p.y - canvas.height) / 100)
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h)
          ctx.restore()
        })

        const alive = particles.filter(p => p.y < canvas.height + 50)
        if (alive.length > 0) {
          confettiAnimId.value = requestAnimationFrame(draw)
        } else {
          ctx.clearRect(0, 0, canvas.width, canvas.height)
        }
      }

      if (confettiAnimId.value) cancelAnimationFrame(confettiAnimId.value)
      confettiAnimId.value = requestAnimationFrame(draw)
    }

    const stopConfetti = () => {
      if (confettiAnimId.value) {
        cancelAnimationFrame(confettiAnimId.value)
      }
      const canvas = document.getElementById('confettiCanvas')
      if (canvas) {
        canvas.getContext('2d').clearRect(0, 0, canvas.width, canvas.height)
      }
    }

    return {
      entries,
      prizes,
      spinMode,
      currentEntries,
      setSpinMode,
      showUI,
      spinning,
      showResult,
      winner,
      isFullscreen,
      toggleFullscreen,
      addEntry,
      removeEntry,
      importBulk,
      clearAll,
      handleSpinStart,
      handleSpinEnd,
      closeResult,
      removeWinner
    }
  }
}
</script>

<style scoped>
.app-container {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #0d0d1a 0%, #1a1a2e 100%);
  overflow: hidden;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  background: rgba(0, 0, 0, 0.3);
  border-bottom: 1px solid rgba(245, 200, 66, 0.2);
  z-index: 50;
}

.title {
  font-size: 24px;
  font-weight: 600;
  color: #fff;
  letter-spacing: 1px;
}

.title .accent {
  color: #f5c842;
  text-shadow: 0 0 20px rgba(245, 200, 66, 0.4);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.toggle-ui-btn,
.fullscreen-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: rgba(245, 200, 66, 0.1);
  border: 1px solid rgba(245, 200, 66, 0.4);
  border-radius: 24px;
  color: #f5c842;
  cursor: pointer;
  font-size: 13px;
  font-weight: 500;
  transition: all 0.2s ease;
}

.toggle-ui-btn:hover,
.fullscreen-btn:hover {
  background: rgba(245, 200, 66, 0.2);
  border-color: #f5c842;
}

.toggle-ui-btn.active,
.fullscreen-btn.active {
  background: rgba(245, 200, 66, 0.2);
}

.toggle-ui-btn .icon,
.fullscreen-btn .icon {
  font-size: 16px;
}

.main-layout {
  flex: 1;
  display: flex;
  gap: 0;
  overflow: hidden;
}

.spinner-section {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.control-panel {
  width: 320px;
  background: rgba(0, 0, 0, 0.4);
  border-left: 1px solid rgba(245, 200, 66, 0.2);
  overflow-y: auto;
  padding: 20px;
}

.confetti-canvas {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 99;
}

/* Transitions */
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.slide-enter-from {
  transform: translateX(100%);
  opacity: 0;
}

.slide-leave-to {
  transform: translateX(100%);
  opacity: 0;
}

@media (max-width: 1200px) {
  .control-panel {
    width: 280px;
  }
}

@media (max-width: 768px) {
  .header {
    flex-direction: column;
    gap: 12px;
  }

  .title {
    font-size: 20px;
  }

  .control-panel {
    width: 100%;
    border-left: none;
    border-top: 1px solid rgba(245, 200, 66, 0.2);
  }

  .main-layout {
    flex-direction: column;
  }
}
</style>
