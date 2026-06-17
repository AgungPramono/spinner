<template>
  <div class="entry-panel">
    <!-- Panel Tabs -->
    <div class="panel-tabs">
      <button 
        class="panel-tab" 
        :class="{ active: activeMode === 'entries' }"
        :disabled="spinning"
        @click="$emit('update-mode', 'entries')"
      >
        👥 Peserta
      </button>
      <button 
        class="panel-tab" 
        :class="{ active: activeMode === 'prizes' }"
        :disabled="spinning"
        @click="$emit('update-mode', 'prizes')"
      >
        🎁 Hadiah
      </button>
    </div>

    <!-- List of Entries -->
    <div class="section">
      <div class="section-header">
        <h3 class="section-title">
          {{ activeMode === 'entries' ? '📋 Daftar Peserta' : '🎁 Daftar Hadiah' }}
        </h3>
        <span class="count-badge">{{ currentList.length }}</span>
      </div>

      <div class="entry-list" v-if="currentList.length > 0">
        <div
          v-for="(entry, index) in currentList"
          :key="index"
          class="entry-item"
          :style="{ '--dot-color': getColor(index) }"
        >
          <div class="entry-dot"></div>
          <span class="entry-name">{{ entry }}</span>
          <button
            class="entry-delete-btn"
            :disabled="spinning"
            @click="() => $emit('remove-entry', index)"
            :title="activeMode === 'entries' ? 'Hapus peserta ini' : 'Hapus hadiah ini'"
          >
            ×
          </button>
        </div>
      </div>

      <div v-else class="empty-list">
        {{ activeMode === 'entries' ? 'Belum ada peserta' : 'Belum ada hadiah' }}
      </div>
    </div>

    <!-- Add Single Entry -->
    <div class="section">
      <div class="add-entry-form">
        <input
          v-model="newEntry"
          type="text"
          :placeholder="activeMode === 'entries' ? 'Nama peserta...' : 'Nama hadiah...'"
          class="input-field"
          @keydown.enter="addEntry"
          maxlength="50"
          :disabled="spinning"
        />
        <button
          class="add-entry-btn"
          @click="addEntry"
          :disabled="spinning || !newEntry.trim()"
        >
          +
        </button>
      </div>
    </div>

    <!-- Bulk Import -->
    <div class="section">
      <h4 class="section-label">📥 Import Massal</h4>
      <textarea
        v-model="bulkText"
        class="input-area"
        :placeholder="activeMode === 'entries' 
          ? 'Satu nama per baris:\nBudi\nSiti\nAhmad' 
          : 'Satu hadiah per baris:\niPhone\nSepeda\nTV'"
        rows="5"
        :disabled="spinning"
      ></textarea>
      <div class="bulk-actions">
        <button
          class="bulk-btn import-btn"
          @click="importBulk"
          :disabled="spinning || !bulkText.trim()"
        >
          📥 Import
        </button>
        <button
          class="bulk-btn clear-btn"
          @click="clearEntries"
          :disabled="spinning || currentList.length === 0"
        >
          🗑 Hapus Semua
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue'

export default {
  name: 'EntryPanel',
  props: {
    entries: {
      type: Array,
      required: true
    },
    prizes: {
      type: Array,
      required: true
    },
    activeMode: {
      type: String,
      default: 'entries'
    },
    spinning: {
      type: Boolean,
      default: false
    }
  },
  emits: ['add-entry', 'remove-entry', 'import-bulk', 'clear-all', 'update-mode'],
  setup(props, { emit }) {
    const newEntry = ref('')
    const bulkText = ref('')

    const currentList = computed(() => {
      return props.activeMode === 'entries' ? props.entries : props.prizes
    })

    const COLORS = [
      '#e63946', '#457b9d', '#2a9d8f', '#e9c46a', '#f4a261',
      '#6a4c93', '#1982c4', '#8ac926', '#ff595e', '#6a0572',
      '#0077b6', '#80b918', '#f72585', '#4361ee', '#fb8500'
    ]

    const getColor = (index) => COLORS[index % COLORS.length]

    const addEntry = () => {
      if (newEntry.value.trim()) {
        emit('add-entry', newEntry.value.trim())
        newEntry.value = ''
      }
    }

    const importBulk = () => {
      if (bulkText.value.trim()) {
        emit('import-bulk', bulkText.value)
        bulkText.value = ''
      }
    }

    const clearEntries = () => {
      if (currentList.value.length > 0) {
        emit('clear-all')
      }
    }

    return {
      newEntry,
      bulkText,
      currentList,
      getColor,
      addEntry,
      importBulk,
      clearEntries
    }
  }
}
</script>

<style scoped>
.panel-tabs {
  display: flex;
  background: rgba(0, 0, 0, 0.2);
  border-radius: 8px;
  padding: 4px;
  border: 1px solid rgba(245, 200, 66, 0.1);
  margin-bottom: 8px;
}

.panel-tab {
  flex: 1;
  padding: 8px 12px;
  background: none;
  border: none;
  color: rgba(255, 255, 255, 0.6);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  border-radius: 6px;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
}

.panel-tab:hover {
  color: #fff;
}

.panel-tab.active {
  background: rgba(245, 200, 66, 0.15);
  color: #f5c842;
  border: 0.5px solid rgba(245, 200, 66, 0.3);
}

.input-field:disabled,
.input-area:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background: rgba(255, 255, 255, 0.02);
  border-color: rgba(255, 255, 255, 0.05);
}

.panel-tab:disabled,
.entry-delete-btn:disabled,
.add-entry-btn:disabled,
.bulk-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
  pointer-events: none;
}

.entry-panel {
  display: flex;
  flex-direction: column;
  gap: 20px;
  height: 100%;
}

.section {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 8px;
}

.section-title {
  font-size: 14px;
  font-weight: 600;
  color: #fff;
  letter-spacing: 0.5px;
  margin: 0;
}

.count-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: rgba(245, 200, 66, 0.2);
  color: #f5c842;
  font-size: 12px;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 12px;
  min-width: 28px;
}

.entry-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
  max-height: 180px;
  overflow-y: auto;
  padding-right: 4px;
}

.entry-list::-webkit-scrollbar {
  width: 4px;
}

.entry-list::-webkit-scrollbar-track {
  background: transparent;
}

.entry-list::-webkit-scrollbar-thumb {
  background: rgba(245, 200, 66, 0.2);
  border-radius: 2px;
}

.entry-list::-webkit-scrollbar-thumb:hover {
  background: rgba(245, 200, 66, 0.4);
}

.entry-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.05);
  border: 0.5px solid rgba(255, 255, 255, 0.08);
  border-radius: 8px;
  transition: all 0.2s ease;
}

.entry-item:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(245, 200, 66, 0.3);
}

.entry-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--dot-color);
  flex-shrink: 0;
  box-shadow: 0 0 8px var(--dot-color);
}

.entry-name {
  flex: 1;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.85);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.entry-delete-btn {
  background: none;
  border: none;
  color: rgba(255, 255, 255, 0.3);
  font-size: 20px;
  cursor: pointer;
  padding: 0;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: color 0.2s ease;
  line-height: 1;
}

.entry-delete-btn:hover {
  color: #ff6b6b;
}

.empty-list {
  padding: 16px;
  text-align: center;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.4);
  background: rgba(255, 255, 255, 0.02);
  border-radius: 8px;
  border: 0.5px solid rgba(255, 255, 255, 0.05);
}

.section-label {
  font-size: 13px;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.7);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin: 0;
}

.add-entry-form {
  display: flex;
  gap: 8px;
}

.input-field {
  flex: 1;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.06);
  border: 0.5px solid rgba(255, 255, 255, 0.12);
  border-radius: 8px;
  color: #fff;
  font-size: 13px;
  outline: none;
  transition: all 0.2s ease;
  font-family: inherit;
}

.input-field:focus {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(245, 200, 66, 0.5);
}

.input-field::placeholder {
  color: rgba(255, 255, 255, 0.3);
}

.add-entry-btn {
  width: 40px;
  height: 40px;
  padding: 0;
  background: linear-gradient(135deg, #f5c842, #e8a020);
  border: none;
  border-radius: 8px;
  color: #0d0d1a;
  font-size: 20px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.add-entry-btn:hover:not(:disabled) {
  transform: scale(1.05);
}

.add-entry-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.input-area {
  width: 100%;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.05);
  border: 0.5px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  color: #fff;
  font-size: 12px;
  font-family: inherit;
  outline: none;
  resize: none;
  transition: all 0.2s ease;
}

.input-area:focus {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(245, 200, 66, 0.5);
}

.input-area::placeholder {
  color: rgba(255, 255, 255, 0.25);
}

.bulk-actions {
  display: flex;
  gap: 8px;
}

.bulk-btn {
  flex: 1;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.05);
  border: 0.5px solid rgba(255, 255, 255, 0.1);
  border-radius: 8px;
  color: rgba(255, 255, 255, 0.7);
  font-size: 12px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
}

.bulk-btn:hover:not(:disabled) {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 255, 255, 0.2);
  color: #fff;
}

.bulk-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.import-btn:hover:not(:disabled) {
  border-color: rgba(76, 175, 80, 0.5);
  color: #4caf50;
}

.clear-btn:hover:not(:disabled) {
  border-color: rgba(255, 107, 107, 0.5);
  color: #ff6b6b;
}
</style>
