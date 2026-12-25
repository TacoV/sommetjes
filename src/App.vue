<template>
  <div class="container" :class="feedbackClass">
    <!-- Tracking Row -->
    <div class="tracking">
      <span v-for="(item, index) in history" :key="index" :class="['mark', item ? 'correct' : 'wrong']">
        {{ item ? '✔' : '✘' }}
      </span>
    </div>

    <Transition name="round" mode="out-in" @before-leave="markRoundLeaving" @after-enter="unlockRound">
      <div :key="round" class="round-content">
        <!-- Question -->
        <div class="question">
          {{ a }} + {{ b }} = ?
        </div>

        <!-- Answer Buttons -->
        <div class="answers">
          <button v-for="(option, i) in options" :key="i" @click="checkAnswer(option)" class="answer-button"
            :class="buttonClass(option)" :disabled="locked">
            {{ option }}
          </button>
        </div>
      </div>
    </Transition>

    <div class="stats">
      Level: {{ level }}
    </div>

    <p v-if="persistenceError" class="persistence-message" role="status">
      {{ persistenceError }}
    </p>

    <button class="reset-button" @click="resetProgress">Start opnieuw</button>

    <div v-if="levelUp" class="level-up-banner" role="status" aria-live="polite">
      <span class="level-up-sparkle" aria-hidden="true">✨🦄</span>
      <strong>LEVEL UP!</strong>
      <span>Level {{ level }}!</span>
      <span class="level-up-sparkle" aria-hidden="true">🦄✨</span>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, computed, watch } from 'vue'
import confetti from 'canvas-confetti'

const progressKey = 'sommetjes-progress'
const persistenceError = ref('')

interface SavedProgress {
  level: number
  streak: number
  history: boolean[]
}

function restoreProgress(): SavedProgress {
  try {
    const saved = localStorage.getItem(progressKey)
    if (saved === null) return { level: 1, streak: 0, history: [] }

    const progress: unknown = JSON.parse(saved)
    if (
      typeof progress === 'object' &&
      progress !== null &&
      'level' in progress &&
      'streak' in progress &&
      'history' in progress &&
      typeof progress.level === 'number' &&
      Number.isInteger(progress.level) &&
      progress.level >= 1 &&
      typeof progress.streak === 'number' &&
      Number.isInteger(progress.streak) &&
      progress.streak >= 0 &&
      progress.streak <= 5 &&
      Array.isArray(progress.history) &&
      progress.history.length <= 10 &&
      progress.history.every((item: unknown) => typeof item === 'boolean')
    ) {
      return {
        level: progress.level,
        streak: progress.streak,
        history: progress.history
      }
    }

    persistenceError.value = 'Saved progress was invalid, so a new game was started.'
    return { level: 1, streak: 0, history: [] }
  } catch (error) {
    console.error('Could not restore saved progress.', error)
    persistenceError.value = 'Saved progress could not be loaded, so a new game was started.'
    return { level: 1, streak: 0, history: [] }
  }
}

const savedProgress = restoreProgress()
const level = ref(savedProgress.level)
const streak = ref(savedProgress.streak)
const a = ref(0)
const b = ref(0)
const correctAnswer = ref(0)
const round = ref(0)

const options = ref<number[]>([])
const history = ref<boolean[]>(savedProgress.history)

const locked = ref(false)
const lastSelected = ref<number | null>(null)
const wasCorrect = ref<boolean | null>(null)
const levelUp = ref(false)
let answerTimer: ReturnType<typeof setTimeout> | undefined
let levelUpTimer: ReturnType<typeof setTimeout> | undefined

watch([level, streak, history], () => {
  try {
    localStorage.setItem(progressKey, JSON.stringify({
      level: level.value,
      streak: streak.value,
      history: history.value
    }))
    persistenceError.value = ''
  } catch (error) {
    console.error('Could not save progress.', error)
    persistenceError.value = 'your browser storage is unavailable.'
  }
}, { deep: true })

function randomInt(max: number): number {
  return Math.floor(Math.random() * max) + 1;
}

function generateQuestion() {
  do {
    a.value = randomInt(level.value + 2)
    b.value = randomInt(level.value + 2)
  } while (a.value + b.value > level.value + 7)

  correctAnswer.value = a.value + b.value

  const answers = new Set<number>()
  answers.add(correctAnswer.value)

  const highest = Math.max(9, Math.min(level.value + 7, 2 * level.value + 4))
  while (answers.size < 9) {
    answers.add(randomInt(highest))
  }

  options.value = Array.from(answers).sort(() => Math.random() - 0.5)

  lastSelected.value = null
  wasCorrect.value = null
  round.value++
}

function celebrate() {
  confetti({
    particleCount: 80,
    spread: 70,
    origin: { y: 0.6 }
  })
}

function celebrateLevelUp() {
  levelUp.value = true
  confetti({
    particleCount: 180,
    spread: 100,
    startVelocity: 50,
    origin: { y: 0.6 }
  })
  confetti({
    particleCount: 90,
    spread: 120,
    angle: 60,
    origin: { x: 0, y: 0.65 }
  })
  confetti({
    particleCount: 90,
    spread: 120,
    angle: 120,
    origin: { x: 1, y: 0.65 }
  })

  if (levelUpTimer) clearTimeout(levelUpTimer)
  levelUpTimer = setTimeout(() => {
    levelUp.value = false
  }, 2600)
}

function checkAnswer(selected: number) {
  if (locked.value) return

  locked.value = true
  lastSelected.value = selected

  const correct = selected === correctAnswer.value
  wasCorrect.value = correct

  history.value.unshift(correct)
  if (history.value.length > 10) history.value.pop()

  streak.value = correct ? streak.value + 1 : 0
  let advancedLevel = false
  if (streak.value > 5) {
    level.value++
    history.value = []
    streak.value = 0
    advancedLevel = true
  }

  if (advancedLevel) celebrateLevelUp()
  else if (correct) celebrate()

  answerTimer = setTimeout(() => {
    generateQuestion()
  }, 700)
}

function unlockRound() {
  locked.value = false
}

function markRoundLeaving(element: Element) {
  element.classList.add('round-leaving')
}

function resetProgress() {
  if (!window.confirm('Echt weer op level 1 beginnen?')) return

  if (answerTimer) clearTimeout(answerTimer)
  if (levelUpTimer) clearTimeout(levelUpTimer)
  try {
    localStorage.removeItem(progressKey)
    persistenceError.value = ''
  } catch (error) {
    console.error('Could not clear saved progress.', error)
    persistenceError.value = 'Saved progress could not be cleared from your browser.'
  }
  level.value = 1
  streak.value = 0
  history.value = []
  locked.value = false
  lastSelected.value = null
  wasCorrect.value = null
  levelUp.value = false
  generateQuestion()
}

const feedbackClass = computed(() => {
  if (wasCorrect.value === true) return 'correct-flash'
  if (wasCorrect.value === false) return 'wrong-flash'
  return ''
})

function buttonClass(option: number) {
  if (!locked.value || lastSelected.value === null) return ''

  if (option === correctAnswer.value) return 'highlight-correct'

  if (option === lastSelected.value && wasCorrect.value === false)
    return 'highlight-wrong'

  return ''
}

generateQuestion()
</script>

<style scoped>
.container {
  text-align: center;
  font-family: sans-serif;
  padding: 20px;
  height: 100%;
  transition: background-color 0.3s ease;
}

/* Screen flash feedback */
.correct-flash {
  background-color: #e6ffe6;
}

.wrong-flash {
  background-color: #ffe6e6;
}

/* Tracking row */
.tracking {
  font-size: 2rem;
  margin-bottom: 20px;
  min-height: 48px;
}

.mark {
  margin: 0 5px;
}

.correct {
  color: green;
}

.wrong {
  color: red;
}

/* Question */
.question {
  font-size: 4rem;
  margin: 30px 0;
}

.round-enter-active,
.round-leave-active {
  transition: opacity 0.22s ease, transform 0.22s ease;
}

.round-enter-from,
.round-leave-to {
  opacity: 0;
  transform: translateY(12px) scale(0.98);
}

.round-leaving .highlight-correct,
.round-leaving .highlight-wrong {
  background-color: #f0f0f0 !important;
  color: inherit;
  transform: none;
  animation: none;
  transition: none;
}

.stats {
  color: #999;
  margin-top: 2em;
  font-style: italic;
}

@media (prefers-reduced-motion: reduce) {
  .round-enter-active,
  .round-leave-active {
    transition-duration: 0.01ms;
  }
}

.persistence-message {
  color: #b42318;
  font-size: 0.9rem;
}

.reset-button {
  margin-top: 1.5rem;
  padding: 0.6rem 1rem;
  border: 1px solid #aaa;
  border-radius: 8px;
  background: transparent;
  color: inherit;
  font-size: 1rem;
  cursor: pointer;
}

.reset-button:hover {
  background: rgba(128, 128, 128, 0.15);
}

.level-up-banner {
  position: fixed;
  z-index: 2;
  top: 18%;
  left: 50%;
  display: flex;
  align-items: center;
  gap: 0.7rem;
  padding: 1.2rem 2rem;
  border: 4px solid #ffcc33;
  border-radius: 24px;
  background: linear-gradient(135deg, #fff6b7, #ffdb65);
  color: #713f12;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.3);
  font-size: clamp(1.2rem, 4vw, 2rem);
  max-width: calc(100vw - 2rem);
  transform: translateX(-50%);
  animation: level-up-pop 0.45s cubic-bezier(0.2, 1.5, 0.5, 1);
  flex-wrap: wrap;
  justify-content: center;
  text-align: center;
  pointer-events: none;
}

.level-up-banner strong {
  font-size: 1.4em;
}

.level-up-sparkle {
  font-size: 1.5em;
}

@keyframes level-up-pop {
  from {
    opacity: 0;
    transform: translate(-50%, -30px) scale(0.65);
  }

  to {
    opacity: 1;
    transform: translate(-50%, 0) scale(1);
  }
}

/* Answers grid */
.answers {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  max-width: 400px;
  margin: 0 auto;
}

/* Buttons */
.answer-button {
  font-size: 3rem;
  padding: 30px;
  border-radius: 20px;
  border: none;
  background-color: #f0f0f0;
  cursor: pointer;
  transition: transform 0.1s ease, background-color 0.3s ease;
  box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2), 0 6px 20px 0 rgba(0, 0, 0, 0.19);
}

.answer-button:active {
  transform: scale(0.95);
}

/* Correct highlight */
.highlight-correct {
  background-color: #4caf50 !important;
  color: white;
  transform: scale(1.1);
}

/* Wrong highlight */
.highlight-wrong {
  background-color: #f44336 !important;
  color: white;
  animation: shake 0.4s;
}

/* Shake animation */
@keyframes shake {
  0% {
    transform: translateX(0);
  }

  25% {
    transform: translateX(-6px);
  }

  50% {
    transform: translateX(6px);
  }

  75% {
    transform: translateX(-6px);
  }

  100% {
    transform: translateX(0);
  }
}
</style>