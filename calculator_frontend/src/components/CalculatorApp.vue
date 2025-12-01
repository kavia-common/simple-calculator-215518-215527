<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

/**
 * PUBLIC_INTERFACE
 * Calculator component provides a modern Ocean Professional themed calculator UI
 * with basic arithmetic operations, keyboard support, and error handling.
 */
type Operator = '+' | '-' | '×' | '÷' | null

const displayValue = ref<string>('0')
const previousValue = ref<number | null>(null)
const operator = ref<Operator>(null)
const waitingForNext = ref<boolean>(false)
const error = ref<boolean>(false)

/**
 * Append a digit or dot to the current display
 */
function inputDigit(d: string) {
  if (error.value) return
  if (waitingForNext.value) {
    displayValue.value = d === '.' ? '0.' : d
    waitingForNext.value = false
    return
  }
  if (d === '.') {
    if (!displayValue.value.includes('.')) {
      displayValue.value += '.'
    }
    return
  }
  // Prevent leading zeros
  if (displayValue.value === '0') {
    displayValue.value = d
  } else {
    displayValue.value += d
  }
}

/**
 * Handle operator input. Immediate execution behavior.
 */
function handleOperator(op: Operator) {
  if (error.value) return
  const current = parseFloat(displayValue.value)

  if (operator.value && previousValue.value !== null && !waitingForNext.value) {
    const result = compute(previousValue.value, current, operator.value)
    if (Number.isNaN(result) || !Number.isFinite(result)) {
      showError()
      return
    }
    displayValue.value = formatNumber(result)
    previousValue.value = result
  } else {
    previousValue.value = current
  }

  operator.value = op
  waitingForNext.value = true
}

/**
 * Compute equals '='
 */
function equals() {
  if (error.value) return
  if (operator.value === null || previousValue.value === null) return
  const current = parseFloat(displayValue.value)
  const result = compute(previousValue.value, current, operator.value)
  if (Number.isNaN(result) || !Number.isFinite(result)) {
    showError()
    return
  }
  displayValue.value = formatNumber(result)
  previousValue.value = null
  operator.value = null
  waitingForNext.value = false
}

/**
 * Compute core arithmetic
 */
function compute(a: number, b: number, op: Operator): number {
  switch (op) {
    case '+':
      return a + b
    case '-':
      return a - b
    case '×':
      return a * b
    case '÷':
      if (b === 0) return NaN
      return a / b
    default:
      return b
  }
}

/**
 * Toggle sign +/- on the current display
 */
function toggleSign() {
  if (error.value) return
  if (displayValue.value.startsWith('-')) {
    displayValue.value = displayValue.value.slice(1)
  } else if (displayValue.value !== '0') {
    displayValue.value = '-' + displayValue.value
  }
}

/**
 * Percentage function: converts current display to percentage of 1
 * e.g., 50 -> 0.5
 */
function percent() {
  if (error.value) return
  const current = parseFloat(displayValue.value)
  const result = current / 100
  displayValue.value = formatNumber(result)
}

/**
 * Clear (C): clear current input only
 */
function clearEntry() {
  if (error.value) {
    clearAll()
    return
  }
  displayValue.value = '0'
  waitingForNext.value = false
}

/**
 * All Clear (AC): reset everything
 */
function clearAll() {
  displayValue.value = '0'
  previousValue.value = null
  operator.value = null
  waitingForNext.value = false
  error.value = false
}

/**
 * Backspace (CE)
 */
function backspace() {
  if (error.value) return
  if (waitingForNext.value) {
    // If waiting for next, clear to 0
    displayValue.value = '0'
    waitingForNext.value = false
    return
  }
  if (displayValue.value.length <= 1 || (displayValue.value.length === 2 && displayValue.value.startsWith('-'))) {
    displayValue.value = '0'
    return
  }
  displayValue.value = displayValue.value.slice(0, -1)
}

/**
 * Format numbers to avoid long float tails.
 */
function formatNumber(n: number): string {
  // Limit to 10 significant digits, strip trailing zeros
  const s = Number(n.toPrecision(10)).toString()
  return s
}

/**
 * Show Error state (e.g., divide by zero)
 */
function showError() {
  displayValue.value = 'Error'
  error.value = true
  previousValue.value = null
  operator.value = null
  waitingForNext.value = false
}

/**
 * Keyboard support
 */
function onKeyDown(e: KeyboardEvent) {
  const key = e.key
  if ((key >= '0' && key <= '9') || key === '.') {
    e.preventDefault()
    inputDigit(key)
    return
  }
  if (key === '+' || key === '-') {
    e.preventDefault()
    handleOperator(key as Operator)
    return
  }
  if (key === '*' || key === 'x') {
    e.preventDefault()
    handleOperator('×')
    return
  }
  if (key === '/') {
    e.preventDefault()
    handleOperator('÷')
    return
  }
  if (key === 'Enter' || key === '=') {
    e.preventDefault()
    equals()
    return
  }
  if (key === 'Backspace') {
    e.preventDefault()
    backspace()
    return
  }
  if (key === 'Escape') {
    e.preventDefault()
    clearAll()
    return
  }
}

onMounted(() => {
  window.addEventListener('keydown', onKeyDown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', onKeyDown)
})
</script>

<template>
  <div class="calc-container">
    <div class="calc">
      <div class="display" :class="{ error: error }" aria-live="polite">
        <div class="display-value">{{ displayValue }}</div>
      </div>

      <div class="keys" role="grid" aria-label="Calculator keypad">
        <!-- Row: AC, CE, %, ÷ -->
        <button class="btn btn-func" @click="clearAll" aria-label="All Clear">AC</button>
        <button class="btn btn-func" @click="clearEntry" aria-label="Clear Entry">C</button>
        <button class="btn btn-func" @click="percent" aria-label="Percent">%</button>
        <button class="btn btn-op" @click="handleOperator('÷')" aria-label="Divide">÷</button>

        <!-- Row: 7 8 9 × -->
        <button class="btn" @click="inputDigit('7')">7</button>
        <button class="btn" @click="inputDigit('8')">8</button>
        <button class="btn" @click="inputDigit('9')">9</button>
        <button class="btn btn-op" @click="handleOperator('×')" aria-label="Multiply">×</button>

        <!-- Row: 4 5 6 - -->
        <button class="btn" @click="inputDigit('4')">4</button>
        <button class="btn" @click="inputDigit('5')">5</button>
        <button class="btn" @click="inputDigit('6')">6</button>
        <button class="btn btn-op" @click="handleOperator('-')" aria-label="Subtract">−</button>

        <!-- Row: 1 2 3 + -->
        <button class="btn" @click="inputDigit('1')">1</button>
        <button class="btn" @click="inputDigit('2')">2</button>
        <button class="btn" @click="inputDigit('3')">3</button>
        <button class="btn btn-op" @click="handleOperator('+')" aria-label="Add">+</button>

        <!-- Row: +/- 0 . = -->
        <button class="btn btn-func" @click="toggleSign" aria-label="Toggle Sign">+/-</button>
        <button class="btn btn-zero" @click="inputDigit('0')">0</button>
        <button class="btn" @click="inputDigit('.')">.</button>
        <button class="btn btn-eq" @click="equals" aria-label="Equals">=</button>
      </div>
    </div>
    <footer class="footnote">
      <span>Ocean Professional</span> • Basic arithmetic with keyboard support
    </footer>
  </div>
</template>

<style scoped>
/* Theme tokens (Ocean Professional) */
:root {
  --color-primary: #2563EB; /* Blue */
  --color-secondary: #F59E0B; /* Amber (success/accent) */
  --color-error: #EF4444;
  --color-bg: #f9fafb;
  --color-surface: #ffffff;
  --color-text: #111827;
}

.calc-container {
  width: 100%;
  display: grid;
  place-items: center;
  padding: 1.5rem;
  background: linear-gradient(135deg, rgba(59,130,246,0.08), #f9fafb 60%);
  min-height: 60vh;
  border-radius: 16px;
}

.calc {
  width: 100%;
  max-width: 420px;
  background: var(--color-surface);
  border-radius: 18px;
  box-shadow:
    0 10px 30px rgba(37, 99, 235, 0.12),
    0 2px 6px rgba(0, 0, 0, 0.05);
  overflow: hidden;
  border: 1px solid rgba(17,24,39,0.06);
}

.display {
  background: linear-gradient(180deg, #ffffff, #f3f6fb);
  color: var(--color-text);
  padding: 1.25rem 1rem;
  text-align: right;
  border-bottom: 1px solid rgba(17,24,39,0.06);
}
.display.error {
  color: var(--color-error);
}
.display-value {
  font-variant-numeric: tabular-nums;
  font-size: clamp(1.75rem, 5vw, 2.75rem);
  font-weight: 600;
  letter-spacing: 0.5px;
  min-height: 2.8rem;
  transition: color 160ms ease;
}

.keys {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 10px;
  padding: 12px;
  background: linear-gradient(180deg, rgba(37,99,235,0.03), rgba(255,255,255,0.6));
}

.btn {
  appearance: none;
  border: 1px solid rgba(17,24,39,0.06);
  background: #fff;
  color: var(--color-text);
  border-radius: 12px;
  padding: 0.9rem 0.6rem;
  font-size: 1.15rem;
  font-weight: 600;
  box-shadow: 0 1px 0 rgba(17,24,39,0.04), inset 0 -2px 0 rgba(17,24,39,0.04);
  transition: transform 80ms ease, box-shadow 160ms ease, background 160ms ease, border-color 160ms ease;
  cursor: pointer;
  user-select: none;
}
.btn:hover {
  background: linear-gradient(180deg, #ffffff, #f7fafc);
  box-shadow: 0 4px 12px rgba(37, 99, 235, 0.12);
}
.btn:active {
  transform: translateY(1px);
  box-shadow: 0 2px 6px rgba(37, 99, 235, 0.12);
}

.btn-op {
  background: linear-gradient(180deg, #eff6ff, #dbeafe);
  color: var(--color-primary);
  border-color: rgba(37, 99, 235, 0.25);
}
.btn-op:hover {
  background: linear-gradient(180deg, #e8f0ff, #d3e2ff);
}

.btn-func {
  background: linear-gradient(180deg, #fff7ed, #ffedd5);
  color: #b45309;
  border-color: rgba(245, 158, 11, 0.35);
}
.btn-func:hover {
  background: linear-gradient(180deg, #fff3e1, #ffe4bc);
}

.btn-eq {
  background: linear-gradient(180deg, #2563EB, #1d4ed8);
  color: white;
  border-color: rgba(17,24,39,0.0);
  box-shadow: 0 6px 20px rgba(37, 99, 235, 0.35);
}
.btn-eq:hover {
  background: linear-gradient(180deg, #2b6ae6, #1f4ad1);
}

.btn-zero {
  grid-column: span 1;
}

@media (max-width: 360px) {
  .btn {
    padding: 0.8rem 0.5rem;
    font-size: 1.05rem;
  }
}

.footnote {
  margin-top: 1rem;
  color: #4b5563;
  font-size: 0.9rem;
  text-align: center;
  opacity: 0.9;
}
</style>
