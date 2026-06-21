<template>
  <div class="modal-overlay" @click.self="$emit('close')">
    <div class="modal card">
      <h3>🎮 新游戏设置</h3>
      <p class="modal-subtitle">选择你的游戏难度和资源偏好，开启偶像养成之旅</p>

      <div class="goal-section">
        <h4>🎯 游戏目标</h4>
        <p class="goal-text">{{ config.victory.description }}</p>
        <div class="goal-details">
          <span>• 培养 {{ config.victory.targetGroups }} 个出道组合</span>
          <span>• 事务所实现盈利</span>
          <span>• 时限：{{ Math.floor(config.victory.totalDays / 365) }} 年</span>
        </div>
      </div>

      <div class="section">
        <h4>⚔️ 选择难度</h4>
        <div class="option-grid">
          <label
            v-for="(diff, key) in config.difficulties"
            :key="key"
            class="option-card"
            :class="{ selected: selectedDifficulty === key }"
          >
            <input
              type="radio"
              :value="key"
              v-model="selectedDifficulty"
            />
            <span class="option-icon">{{ diff.icon }}</span>
            <span class="option-label">{{ diff.label }}</span>
            <span class="option-desc">{{ diff.description }}</span>
          </label>
        </div>
      </div>

      <div class="section">
        <h4>📦 资源偏好</h4>
        <div class="option-grid">
          <label
            v-for="(pref, key) in config.preferences"
            :key="key"
            class="option-card"
            :class="{ selected: selectedPreference === key }"
          >
            <input
              type="radio"
              :value="key"
              v-model="selectedPreference"
            />
            <span class="option-icon">{{ pref.icon }}</span>
            <span class="option-label">{{ pref.label }}</span>
            <span class="option-desc">{{ pref.description }}</span>
          </label>
        </div>
      </div>

      <div class="summary-section" v-if="selectedDifficulty && selectedPreference">
        <h4>📋 配置预览</h4>
        <div class="summary-content">
          <span>{{ config.difficulties[selectedDifficulty].icon }} {{ config.difficulties[selectedDifficulty].label }}</span>
          <span class="divider">·</span>
          <span>{{ config.preferences[selectedPreference].icon }} {{ config.preferences[selectedPreference].label }}</span>
        </div>
        <div class="summary-stats">
          <span>初始资金：¥{{ estimateMoney.toLocaleString() }}</span>
          <span>初始粉丝：{{ estimateFans.toLocaleString() }}</span>
          <span>出道阈值：{{ config.difficulties[selectedDifficulty].debutThreshold }}分</span>
        </div>
      </div>

      <div class="modal-actions">
        <button class="btn primary" @click="startGame">开始游戏</button>
        <button class="btn ghost" @click="$emit('close')">取消</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { GAME_CONFIG } from '../config/gameConfig'

defineEmits(['close', 'confirm'])

const props = defineProps({
  slotIndex: Number,
})

const config = GAME_CONFIG
const selectedDifficulty = ref('normal')
const selectedPreference = ref('balanced')

const estimateMoney = computed(() => {
  const diff = config.difficulties[selectedDifficulty.value]
  const pref = config.preferences[selectedPreference.value]
  let money = config.initial.money * diff.moneyMultiplier
  if (pref.bonus.money) money *= pref.bonus.money
  return Math.round(money)
})

const estimateFans = computed(() => {
  const pref = config.preferences[selectedPreference.value]
  let fans = config.initial.fans
  if (pref.bonus.fans) fans *= pref.bonus.fans
  return Math.round(fans)
})

function startGame() {
  $emit('confirm', props.slotIndex, {
    difficulty: selectedDifficulty.value,
    preference: selectedPreference.value,
  })
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 120;
  padding: 1rem;
}

.modal {
  max-width: 560px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  padding: 1.75rem;
}

.modal h3 {
  margin-bottom: 0.5rem;
}

.modal-subtitle {
  color: var(--text-secondary);
  font-size: 0.9rem;
  margin-bottom: 1.5rem;
}

.section {
  margin-bottom: 1.5rem;
}

.section h4 {
  margin-bottom: 0.75rem;
  font-size: 1rem;
}

.goal-section {
  background: var(--accent-soft);
  border: 1px solid var(--accent);
  border-radius: 12px;
  padding: 1rem 1.25rem;
  margin-bottom: 1.5rem;
}

.goal-section h4 {
  margin-bottom: 0.5rem;
}

.goal-text {
  color: var(--text-primary);
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.goal-details {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.option-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 0.75rem;
}

.option-card {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.25rem;
  padding: 0.875rem;
  border: 1px solid var(--border);
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s;
  background: var(--bg-secondary);
}

.option-card input[type="radio"] {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.option-card:hover {
  border-color: var(--accent);
  transform: translateY(-2px);
}

.option-card.selected {
  border-color: var(--accent);
  background: var(--accent-soft);
}

.option-icon {
  font-size: 1.5rem;
}

.option-label {
  font-weight: 600;
}

.option-desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
  line-height: 1.4;
}

.summary-section {
  background: var(--bg-secondary);
  border-radius: 10px;
  padding: 1rem 1.25rem;
  margin-bottom: 1.5rem;
}

.summary-section h4 {
  margin-bottom: 0.5rem;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.summary-content {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.summary-content .divider {
  color: var(--text-muted);
}

.summary-stats {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.modal-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: flex-end;
}
</style>
