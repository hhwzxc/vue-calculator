<template>
  <div class="calculator">
    <div class="display"></div>
    <div class="keys">
      <div class="memory-row">
        <button>MC</button>
        <button>MR</button>
        <button>M+</button>
        <button>M-</button>
        <button>MS</button>
      </div>
      <div class="key-row">
        <button>%</button>
        <button>CE</button>
        <button>C</button>
        <button>⌫</button>
      </div>
      <div class="key-row">
        <button>1/x</button>
        <button>x²</button>
        <button>²√x</button>
        <button>÷</button>
      </div>
      <div class="key-row">
        <button>7</button>
        <button>8</button>
        <button>9</button>
        <button>×</button>
      </div>
      <div class="key-row">
        <button>4</button>
        <button>5</button>
        <button>6</button>
        <button>−</button>
      </div>
      <div class="key-row">
        <button>1</button>
        <button>2</button>
        <button>3</button>
        <button>+</button>
      </div>
      <div class="key-row">
        <button>+/-</button>
        <button>0</button>
        <button>.</button>
        <button>=</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const display = ref('')
const previous = ref(null)
const operator = ref(null)
const memory = ref(null)
const waiting = ref(false)
const MAX_DIGITS = 12

let displayEl = null
let keysEl = null

function digitCount(s) {
  return s.replace(/[^0-9]/g, '').length
}

function onKeyClick(e) {
  const target = e.target
  if (!target || target.tagName !== 'BUTTON') return
  const text = target.textContent.trim()

  if (/^[0-9]$/.test(text)) {
    if (waiting.value || display.value === '错误') {
      display.value = text
      waiting.value = false
    } else if (display.value === '0') {
      display.value = text
    } else if (digitCount(display.value) < MAX_DIGITS) {
      display.value += text
    }
  } else if (text === '.') {
    if (waiting.value || display.value === '错误') {
      display.value = '.'
      waiting.value = false
    } else if (!display.value.includes('.')) {
      display.value += '.'
    }
  } else if (text === 'C') {
    display.value = '0'
    previous.value = null
    operator.value = null
    waiting.value = false
  } else if (text === 'CE') {
    display.value = '0'
  } else if (text === '⌫') {
    display.value = display.value.slice(0, -1)
    if (display.value === '') {
      display.value = '0'
    }
  } else if (text === 'MS') {
    memory.value = Number(display.value) || 0
  } else if (text === 'MR') {
    display.value = String(memory.value ?? 0)
  } else if (text === 'MC') {
    memory.value = null
  } else if (text === 'M+') {
    memory.value = (memory.value ?? 0) + (Number(display.value) || 0)
  } else if (text === 'M-') {
    memory.value = (memory.value ?? 0) - (Number(display.value) || 0)
  } else if (text === '+/-') {
    if (display.value.startsWith('-')) {
      display.value = display.value.slice(1)
    } else if (display.value !== '0' && display.value !== '') {
      display.value = '-' + display.value
    }
  } else if (text === '%') {
    display.value = String((Number(display.value) || 0) / 100)
  } else if (text === '1/x') {
    const n = Number(display.value)
    display.value = n === 0 ? '错误' : String(Math.round((1 / n) * 1e10) / 1e10)
  } else if (text === 'x²') {
    display.value = String(Math.round((Number(display.value) ** 2) * 1e10) / 1e10)
  } else if (text === '²√x') {
    const n = Number(display.value)
    display.value = n < 0 ? '错误' : String(Math.round(Math.sqrt(n) * 1e10) / 1e10)
  } else if (['+', '−', '×', '÷'].includes(text)) {
    previous.value = Number(display.value) || 0
    operator.value = text
    waiting.value = true
  } else if (text === '=') {
    if (operator.value !== null) {
      const a = previous.value
      const b = Number(display.value) || 0
      let result
      switch (operator.value) {
        case '+':
          result = a + b
          break
        case '−':
          result = a - b
          break
        case '×':
          result = a * b
          break
        case '÷':
          result = a / b
          break
      }
      let formatted = '错误'
      if (isFinite(result)) {
        formatted = String(Math.round(result * 1e10) / 1e10)
        if (digitCount(formatted) > MAX_DIGITS) {
          formatted = '错误'
        }
      }
      display.value = formatted
      previous.value = null
      operator.value = null
      waiting.value = true
    }
  } else {
    return
  }

  if (displayEl) displayEl.textContent = display.value
}

onMounted(() => {
  displayEl = document.querySelector('.display')
  keysEl = document.querySelector('.keys')
  if (keysEl) keysEl.addEventListener('click', onKeyClick)
})

onUnmounted(() => {
  if (keysEl) keysEl.removeEventListener('click', onKeyClick)
})
</script>

<style scoped>
.calculator {
  display: flex;
  flex-direction: column;
}

.display {
  min-height: 60px;
}

.keys {
  display: flex;
  flex-direction: column;
}

.memory-row {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
}

.key-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
}
</style>
