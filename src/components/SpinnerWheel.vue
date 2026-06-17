<template>
  <div class="spinner-container">
    <div class="wheel-wrapper">
      <canvas
        ref="wheelCanvas"
        class="wheel"
        width="600"
        height="600"
      ></canvas>
      <div class="pointer" :style="pointerStyle"></div>
      <button
        class="center-button"
        @click="toggleSpin"
        :disabled="spinning || entries.length === 0"
      >
        <span class="spin-text">{{ spinning ? 'SPINNING...' : 'PUTAR!' }}</span>
      </button>
    </div>

    <button
      class="spin-button-below"
      @click="toggleSpin"
      :disabled="spinning || entries.length === 0"
    >
      🎰 {{ spinning ? 'Sedang Putar...' : 'Putar Sekarang!' }}
    </button>

    <div v-if="entries.length === 0" class="empty-message">
      📌 Tambahkan peserta untuk memulai undian
    </div>
  </div>
</template>

<script>
import { ref, watch, onMounted, computed } from 'vue'

export default {
  name: 'SpinnerWheel',
  props: {
    entries: {
      type: Array,
      required: true
    },
    spinning: {
      type: Boolean,
      default: false
    }
  },
  emits: ['spin-start', 'spin-end'],
  setup(props, { emit }) {
    const wheelCanvas = ref(null)
    const isSpinning = ref(false)
    const pointerRotation = ref(0)
    let currentAngle = 0
    let animationFrameId = null

    const pointerStyle = computed(() => ({
      transform: `translateY(-50%) rotate(${pointerRotation.value}deg)`,
      transition: isSpinning.value ? 'none' : 'transform 0.1s ease-out'
    }))

    const COLORS = [
      '#e63946', '#457b9d', '#2a9d8f', '#e9c46a', '#f4a261',
      '#6a4c93', '#1982c4', '#8ac926', '#ff595e', '#6a0572',
      '#0077b6', '#80b918', '#f72585', '#4361ee', '#fb8500'
    ]

    const getColor = (index) => COLORS[index % COLORS.length]

    const drawWheel = (angle = 0) => {
      const canvas = wheelCanvas.value
      if (!canvas) return

      const ctx = canvas.getContext('2d')
      const W = canvas.width
      const H = canvas.height
      const CX = W / 2
      const CY = H / 2
      const R = W / 2 - 30

      ctx.clearRect(0, 0, W, H)

      const n = props.entries.length

      if (n === 0) {
        ctx.beginPath()
        ctx.arc(CX, CY, R, 0, Math.PI * 2)
        ctx.fillStyle = 'rgba(255,255,255,0.04)'
        ctx.fill()
        ctx.strokeStyle = 'rgba(255,255,255,0.1)'
        ctx.lineWidth = 2
        ctx.stroke()

        ctx.fillStyle = 'rgba(255,255,255,0.25)'
        ctx.font = 'bold 18px sans-serif'
        ctx.textAlign = 'center'
        ctx.textBaseline = 'middle'
        ctx.fillText('Tambahkan peserta', CX, CY)
        return
      }

      const slice = (Math.PI * 2) / n

      // Draw slices
      for (let i = 0; i < n; i++) {
        const start = angle + i * slice
        const end = start + slice

        ctx.beginPath()
        ctx.moveTo(CX, CY)
        ctx.arc(CX, CY, R, start, end)
        ctx.closePath()
        ctx.fillStyle = getColor(i)
        ctx.fill()

        ctx.strokeStyle = 'rgba(0,0,0,0.3)'
        ctx.lineWidth = 2
        ctx.stroke()

        // Draw text
        ctx.save()
        ctx.translate(CX, CY)
        ctx.rotate(start + slice / 2)

        const maxW = R * 0.65
        const name = props.entries[i]
        let fontSize = n > 15 ? 11 : (n > 10 ? 13 : 16)
        ctx.font = `bold ${fontSize}px sans-serif`

        let displayName = name
        while (ctx.measureText(displayName).width > maxW && displayName.length > 3) {
          displayName = displayName.slice(0, -1)
        }
        if (displayName !== name) displayName += '…'

        ctx.fillStyle = '#fff'
        ctx.shadowColor = 'rgba(0,0,0,0.7)'
        ctx.shadowBlur = 4
        ctx.textAlign = 'right'
        ctx.textBaseline = 'middle'
        ctx.fillText(displayName, R - 15, 0)

        ctx.restore()
      }

      // Center circle
      ctx.beginPath()
      ctx.arc(CX, CY, 35, 0, Math.PI * 2)
      ctx.fillStyle = '#0d0d1a'
      ctx.fill()

      ctx.strokeStyle = '#f5c842'
      ctx.lineWidth = 4
      ctx.stroke()

      // Gradient overlay
      const grd = ctx.createRadialGradient(CX - 4, CY - 4, 5, CX, CY, R)
      grd.addColorStop(0, 'rgba(255,255,255,0.12)')
      grd.addColorStop(1, 'rgba(0,0,0,0)')

      ctx.beginPath()
      ctx.arc(CX, CY, R, 0, Math.PI * 2)
      ctx.fillStyle = grd
      ctx.fill()

      // Outer border
      ctx.beginPath()
      ctx.arc(CX, CY, R, 0, Math.PI * 2)
      ctx.strokeStyle = '#f5c842'
      ctx.lineWidth = 4
      ctx.stroke()
    }

    const easeOutCubic = (t) => {
      // Cubic easing provides a very natural physical deceleration curve
      // without the long "crawl" tail of exponential curves.
      return 1 - Math.pow(1 - t, 3)
    }

    const toggleSpin = () => {
      if (isSpinning.value || props.entries.length === 0) return

      isSpinning.value = true
      emit('spin-start')

      const n = props.entries.length
      const slice = (Math.PI * 2) / n
      const targetIdx = Math.floor(Math.random() * n)

      // Spins count (12 to 20 spins) to maintain a very fast initial speed
      const spins = Math.floor(12 + Math.random() * 8)
      const normalizedCurrentAngle = ((currentAngle % (Math.PI * 2)) + Math.PI * 2) % (Math.PI * 2)
      const targetAngle = spins * Math.PI * 2 + (Math.PI * 2 - targetIdx * slice - slice / 2 - normalizedCurrentAngle)

      // Duration (4s to 5.5s) for a dramatic yet crisp stopping transition
      const duration = 4000 + Math.random() * 1500
      const startTime = performance.now()
      const startAngle = currentAngle

      const animate = (now) => {
        const elapsed = now - startTime
        const progress = Math.min(elapsed / duration, 1)
        const eased = easeOutCubic(progress)

        currentAngle = startAngle + targetAngle * eased
        drawWheel(currentAngle)

        // Calculate pointer deflection (wiggle/tap)
        const relativeAngle = currentAngle % slice
        const dist = relativeAngle / slice

        if (progress < 1) {
          // Calculate speed in rad/ms based on derivative of easeOutCubic: 3 * (1 - p)^2
          const dEased = 3 * Math.pow(1 - progress, 2)
          const currentSpeed = (targetAngle / duration) * dEased // rad/ms
          const speedRadSec = currentSpeed * 1000

          if (dist > 0.8) {
            // Peg is approaching the pointer, push tip up (positive rotation)
            pointerRotation.value = 18 * ((dist - 0.8) / 0.2)
          } else if (dist < 0.25) {
            // Peg just passed, pointer snaps back with a damped cosine curve
            pointerRotation.value = 18 * Math.cos((dist / 0.25) * (Math.PI / 2))
          } else {
            pointerRotation.value = 0
          }

          // Scale deflection based on speed (inertia simulation)
          const speedFactor = Math.min(speedRadSec, 25) / 25
          pointerRotation.value *= speedFactor

          animationFrameId = requestAnimationFrame(animate)
        } else {
          isSpinning.value = false
          pointerRotation.value = 0 // Reset deflection on stop
          emit('spin-end', targetIdx)
        }
      }

      animationFrameId = requestAnimationFrame(animate)
    }

    onMounted(() => {
      drawWheel(0)
    })

    watch(() => props.entries, () => {
      drawWheel(currentAngle)
    }, { deep: true })

    return {
      wheelCanvas,
      spinning: isSpinning,
      pointerStyle,
      toggleSpin
    }
  }
}
</script>

<style scoped>
.spinner-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 24px;
  padding: 40px;
  height: 100%;
}

.wheel-wrapper {
  position: relative;
  width: 600px;
  height: 600px;
  margin: 0 auto;
}

.wheel {
  width: 100%;
  height: 100%;
  display: block;
  filter: drop-shadow(0 0 40px rgba(245, 200, 66, 0.3));
}

.pointer {
  position: absolute;
  top: 50%;
  right: -20px;
  transform: translateY(-50%);
  width: 0;
  height: 0;
  border-top: 26px solid transparent;
  border-bottom: 26px solid transparent;
  border-right: 48px solid #f5c842;
  filter: drop-shadow(0 0 12px rgba(245, 200, 66, 0.6));
  z-index: 10;
}

.center-button {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: linear-gradient(135deg, #f5c842, #e8a020);
  border: 5px solid #fff;
  color: #0d0d1a;
  font-size: 12px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  z-index: 20;
  transition: all 0.15s ease;
  box-shadow: 0 0 30px rgba(245, 200, 66, 0.5);
  border-color: #fff;
  line-height: 1.2;
}

.spin-text {
  letter-spacing: 1px;
}

.center-button:hover:not(:disabled) {
  transform: translate(-50%, -50%) scale(1.12);
  box-shadow: 0 0 50px rgba(245, 200, 66, 0.8);
}

.center-button:active:not(:disabled) {
  transform: translate(-50%, -50%) scale(1.08);
}

.center-button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.spin-button-below {
  padding: 16px 48px;
  background: linear-gradient(135deg, #f5c842, #e8a020);
  color: #0d0d1a;
  font-size: 18px;
  font-weight: 600;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  letter-spacing: 1px;
  box-shadow: 0 8px 32px rgba(245, 200, 66, 0.35);
  transition: all 0.2s ease;
  text-transform: uppercase;
}

.spin-button-below:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 12px 48px rgba(245, 200, 66, 0.5);
}

.spin-button-below:active:not(:disabled) {
  transform: translateY(-1px);
}

.spin-button-below:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.empty-message {
  color: rgba(255, 255, 255, 0.5);
  font-size: 16px;
  text-align: center;
  padding: 20px;
  background: rgba(245, 200, 66, 0.05);
  border: 1px solid rgba(245, 200, 66, 0.2);
  border-radius: 12px;
}

@media (max-width: 768px) {
  .spinner-container {
    padding: 20px;
    gap: 16px;
  }

  .wheel-wrapper {
    width: 320px;
    height: 320px;
  }

  .pointer {
    border-top: 18px solid transparent;
    border-bottom: 18px solid transparent;
    border-right: 32px solid #f5c842;
    right: -12px;
  }

  .center-button {
    width: 60px;
    height: 60px;
    font-size: 10px;
  }

  .spin-button-below {
    font-size: 14px;
    padding: 12px 32px;
  }
}
</style>
