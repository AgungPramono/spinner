<template>
  <Teleport to="body">
    <Transition name="fade">
      <div v-if="visible" class="dialog-overlay" @click.self="closeDialog">
        <div class="dialog-card" @click.stop>
          <div class="dialog-header">
            <h2 class="dialog-title">🎉 {{ spinMode === 'entries' ? 'Selamat!' : 'Hadiah Terundi!' }}</h2>
          </div>

          <div class="dialog-content">
            <div class="trophy-icon">{{ spinMode === 'entries' ? '🏆' : '🎁' }}</div>
            <div class="winner-name">{{ winner }}</div>

            <div class="congratulation-text">
              {{ spinMode === 'entries' ? 'Anda adalah pemenang undian kami!' : 'Hadiah di atas berhasil didapatkan!' }}
            </div>
          </div>

          <div class="dialog-actions">
            <button
              class="action-btn primary-btn"
              @click="handleClose"
            >
              ✓ Tutup
            </button>

            <button
              class="action-btn danger-btn"
              @click="handleRemoveWinner"
            >
              👋 {{ spinMode === 'entries' ? 'Keluarkan dari Daftar' : 'Keluarkan Hadiah' }}
            </button>
          </div>

          <div v-if="entries.length > 1" class="remaining-info">
            {{ entries.length - 1 }} {{ spinMode === 'entries' ? 'peserta' : 'hadiah' }} lainnya masih bisa diundi
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script>
import { watch } from 'vue'

export default {
  name: 'ResultDialog',
  props: {
    visible: {
      type: Boolean,
      default: false
    },
    winner: {
      type: String,
      required: true
    },
    entries: {
      type: Array,
      required: true
    },
    spinMode: {
      type: String,
      default: 'entries'
    }
  },
  emits: ['close', 'remove-winner'],
  setup(props, { emit }) {
    const closeDialog = () => {
      emit('close')
    }

    const handleRemoveWinner = () => {
      emit('remove-winner')
    }

    const handleClose = () => {
      closeDialog()
    }

    // Prevent body scroll when dialog is open
    watch(
      () => props.visible,
      (isVisible) => {
        if (isVisible) {
          document.body.style.overflow = 'hidden'
        } else {
          document.body.style.overflow = ''
        }
      }
    )

    return {
      closeDialog,
      handleRemoveWinner,
      handleClose
    }
  }
}
</script>

<style scoped>
.dialog-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  backdrop-filter: blur(2px);
}

.dialog-card {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  border: 2px solid #f5c842;
  border-radius: 20px;
  padding: 40px;
  max-width: 480px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
  box-shadow: 0 0 80px rgba(245, 200, 66, 0.3);
  animation: popIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

@keyframes popIn {
  from {
    transform: scale(0.5);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

.dialog-header {
  text-align: center;
  margin-bottom: 24px;
}

.dialog-title {
  font-size: 28px;
  font-weight: 600;
  color: #f5c842;
  margin: 0;
  letter-spacing: 1px;
  text-shadow: 0 0 20px rgba(245, 200, 66, 0.3);
}

.dialog-content {
  text-align: center;
  margin-bottom: 32px;
}

.trophy-icon {
  font-size: 64px;
  margin-bottom: 16px;
  animation: bounce 0.8s ease infinite;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-12px);
  }
}

.winner-name {
  font-size: 32px;
  font-weight: 700;
  color: #f5c842;
  margin: 16px 0;
  word-break: break-word;
  letter-spacing: 0.5px;
}

.congratulation-text {
  font-size: 16px;
  color: rgba(255, 255, 255, 0.8);
  margin-top: 20px;
  line-height: 1.6;
}

.dialog-actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

.action-btn {
  padding: 14px 24px;
  font-size: 15px;
  font-weight: 600;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  width: 100%;
}

.primary-btn {
  background: linear-gradient(135deg, #f5c842, #e8a020);
  color: #0d0d1a;
  box-shadow: 0 4px 20px rgba(245, 200, 66, 0.3);
}

.primary-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 32px rgba(245, 200, 66, 0.5);
}

.primary-btn:active {
  transform: translateY(0);
}

.danger-btn {
  background: rgba(255, 107, 107, 0.15);
  color: #ff6b6b;
  border: 1px solid rgba(255, 107, 107, 0.3);
}

.danger-btn:hover {
  background: rgba(255, 107, 107, 0.25);
  border-color: rgba(255, 107, 107, 0.5);
}

.danger-btn:active {
  background: rgba(255, 107, 107, 0.35);
}

.remaining-info {
  text-align: center;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.5);
  padding: 12px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 8px;
  letter-spacing: 0.3px;
}

.fade-enter-active,
.fade-leave-active {
  transition: all 0.3s ease;
}

.fade-enter-from {
  opacity: 0;
}

.fade-leave-to {
  opacity: 0;
}

@media (max-width: 480px) {
  .dialog-card {
    padding: 28px 20px;
  }

  .dialog-title {
    font-size: 24px;
  }

  .trophy-icon {
    font-size: 48px;
  }

  .winner-name {
    font-size: 24px;
  }

  .congratulation-text {
    font-size: 14px;
  }

  .action-btn {
    font-size: 14px;
    padding: 12px 20px;
  }
}
</style>
