<template>
  <div class="max-w-5xl mx-auto">
    <h2 class="text-2xl font-bold text-white mb-2 text-center">合并同类项</h2>
    <p class="text-slate-400 text-sm text-center mb-6">
      点选同类项（字母和指数完全相同的项），可以一次选 2 个、3 个，甚至全组一起合并。
      系数相加，字母保留。
    </p>

    <!-- 题目区 -->
    <div class="flex justify-center gap-2 mb-5 flex-wrap">
      <button
        v-for="(ex, i) in examples"
        :key="i"
        @click="loadExample(i)"
        :class="['px-3 py-1.5 text-sm rounded-lg border transition-colors',
          currentEx === i ? 'bg-amber-500 border-amber-400 text-slate-900 font-bold' : 'border-slate-600 text-slate-300 hover:bg-slate-700'
        ]"
      >
        例题 {{ i + 1 }}
      </button>
      <button
        @click="newRandom"
        class="px-3 py-1.5 text-sm rounded-lg border border-violet-500 text-violet-300 hover:bg-violet-900/40"
      >
        随机一题
      </button>
    </div>

    <!-- 题目解释（例题1~2 为文字，例题3~4 为交互式参数求解） -->
    <div v-if="currentEx >= 0 && currentEx <= 1 && examples[currentEx]"
      class="bg-slate-800 border border-slate-600 rounded-xl p-4 mb-5 text-sm text-slate-300 whitespace-pre-line leading-relaxed">
      {{ examples[currentEx].explain }}
    </div>

    <!-- 例题3/4：参数求解交互（动画过渡式） -->
    <div v-if="currentEx >= 2 && currentEx <= 3 && examples[currentEx]"
      class="bg-sky-900/30 border border-sky-600 rounded-xl p-5 mb-5">
      <div class="text-sky-300 font-bold text-sm mb-3">🔢 参数求解：为什么能合并？</div>

      <!-- 两项对比 -->
      <div class="grid grid-cols-2 gap-4 mb-4">
        <div :class="['bg-slate-800 p-4 rounded-lg border transition-all duration-300',
          isParamCorrect ? 'border-emerald-500 bg-emerald-900/30' : 'border-slate-700'
        ]">
          <div class="text-xs text-slate-400 mb-1">项 A</div>
          <div class="text-xl font-mono font-bold text-white">{{ paramDisplayA }}</div>
        </div>
        <div class="bg-slate-800 p-4 rounded-lg border border-slate-700">
          <div class="text-xs text-slate-400 mb-1">项 B</div>
          <div class="text-xl font-mono font-bold text-white">{{ examples[currentEx].termB }}</div>
        </div>
      </div>

      <!-- 实时计算结果 -->
      <div v-if="paramInput !== ''" class="text-sm text-slate-200 mb-3 text-center">
        指数计算：
        <span class="text-yellow-400 font-mono">{{ paramInput }}{{ paramOp }}1 = {{ calcResult }}</span>
        <span v-if="calcResult === targetExp" class="text-emerald-400 font-bold ml-2">✓ 指数相等</span>
        <span v-else class="text-rose-400 ml-2">✗ 指数不等</span>
      </div>

      <!-- 输入区 -->
      <div class="bg-slate-800 p-4 rounded-lg border border-slate-600">
        <div class="flex items-center gap-3 mb-3">
          <span class="text-sm text-slate-300">输入 {{ paramName }} 的值：</span>
          <input
            v-model="paramInput"
            type="number"
            class="w-20 px-2 py-1 rounded border border-slate-500 bg-slate-700 text-white text-center"
            @keyup.enter="checkParamAnswer"
          />
          <button
            @click="checkParamAnswer"
            class="px-3 py-1.5 rounded bg-emerald-500 hover:bg-emerald-600 text-slate-900 font-bold text-sm"
          >
            验证
          </button>
        </div>
        <div v-if="paramResult" class="mt-2 text-sm">
          <span v-if="paramResult.correct" class="text-emerald-400 font-bold">✓ 正确！</span>
          <span v-else class="text-rose-400 font-bold">✗ 再试一次</span>
          <span class="text-slate-400 ml-2">{{ paramResult.msg }}</span>
        </div>
      </div>

      <!-- 合并提示 -->
      <div v-if="isParamCorrect && !showMerge" class="mt-3 text-center text-emerald-400 font-bold text-sm animate-pulse">
        指数相等！可以合并了
      </div>
    </div>

    <!-- 筹码区域 -->
    <div class="bg-gradient-to-b from-slate-800 to-slate-900 rounded-xl p-6 min-h-[280px] mb-4">
      <div class="text-center text-slate-400 text-xs mb-4">
        当前多项式（共 {{ terms.length }} 个筹码）
      </div>
      <div class="flex flex-wrap justify-center gap-3">
        <div
          v-for="(term, ti) in terms"
          :key="ti"
          @click="toggleSelect(ti)"
          :class="['select-none transition-all duration-300 cursor-pointer rounded-full border-2 px-4 py-2 text-lg font-mono font-bold',
            selected.has(ti)
              ? 'bg-emerald-500 border-emerald-300 text-slate-900 scale-110 shadow-lg shadow-emerald-500/30'
              : 'bg-slate-700 border-slate-500 text-slate-100 hover:border-sky-400 hover:scale-105'
          ]"
        >
          {{ formatTerm(term) }}
        </div>
      </div>

      <!-- 实时预览：已选同类项的合并结果 -->
      <div v-if="livePreview" class="mt-4 text-center">
        <div class="text-xs text-slate-400 mb-1">所选 {{ selected.size }} 项合并为 →</div>
        <div class="text-2xl font-mono font-bold text-emerald-400">{{ livePreview }}</div>
      </div>

      <!-- 已合并区 -->
      <div v-if="merged.length" class="mt-5 pt-4 border-t border-slate-700">
        <div class="text-center text-emerald-400 text-xs mb-3">已合并 {{ merged.length }} 组：</div>
        <div class="flex flex-wrap justify-center gap-3">
          <div v-for="(m, i) in merged" :key="i"
            class="rounded-lg bg-emerald-900/40 border border-emerald-600/60 px-3 py-1.5 text-emerald-200 text-base font-mono">
            {{ m.label }}
          </div>
        </div>
      </div>
    </div>

    <!-- 操作区 -->
    <div class="flex justify-center gap-3 mb-4">
      <button
        @click="mergeSelected"
        :disabled="!canMerge"
        :class="['px-5 py-2 rounded-lg font-medium text-white transition-all',
          canMerge ? 'bg-emerald-500 hover:bg-emerald-600' : 'bg-slate-600 text-slate-400 cursor-not-allowed'
        ]"
      >
        合并所选（{{ selected.size || 0 }} 项）
      </button>
      <button @click="resetExample" class="px-5 py-2 rounded-lg bg-slate-600 hover:bg-slate-700 text-white transition-colors">
        重置本题
      </button>
    </div>

    <!-- 结果横幅 -->
    <div v-if="done" class="bg-emerald-900/40 border border-emerald-600 rounded-xl p-4 text-center">
      <div class="text-emerald-300 font-bold text-lg mb-1">恭喜完成！合并结果：{{ finalResult }}</div>
      <div class="text-emerald-400/70 text-xs mt-1">口诀：系数相加字母留，不同类项不能合，几项同来一起并。</div>
    </div>

    <!-- 错误提示 -->
    <div v-else-if="error" class="text-center text-rose-400 text-sm">{{ error }}</div>
    <!-- 引导提示 -->
    <div v-else-if="!done && terms.length && !selected.size" class="text-center text-slate-500 text-sm">
      提示：先点几个同类项试试，比如 {{ likeHint }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

// ===== 项的数据结构 =====
// 常系数项：{ coef, letter, exp }  exp 为数字
// 参数项：  { coef, letter, exp: expKey, expStr, param: true }
// 同类判断：letter 相同 && exp 相同

function mk(coef, letter = 'x', exp = 1) {
  return { coef, letter, exp }
}
function mkC(c) {
  return mk(c, null, 0)
}
function mkP(coef, letter, expKey, expStr) {
  return { coef, letter, exp: expKey, expStr, param: true }
}

const examples = [
  {
    name: '基础',
    terms: [mk(2, 'x', 2), mk(4, 'x', 2), mk(-3, 'xy', 1), mk(1, 'xy', 1), mkC(5), mkC(-2)],
    explain: '例题1 解析：\n\n这道题有三组同类项：\n\n· x² 类：2x² 和 4x²（字母都是 x，指数都是 2）\n  → 合并：2x² + 4x² = 6x²\n\n· xy 类：-3xy 和 +xy（字母都是 xy）\n  → 合并：-3xy + xy = -2xy\n\n· 常数类：5 和 -2（没有字母的都是常数项，互为同类）\n  → 合并：5 + (-2) = 3\n\n最终结果：6x² - 2xy + 3\n\n提示：可以一次选 2 个同类项合并，也可以把同类项全选一起合并。'
  },
  {
    name: '含x一次项',
    terms: [mk(3), mk(-2), mkC(7), mk(5), mkC(-3), mk(-4)],
    explain: '例题2 解析：\n\n这道题有两组同类项：\n\n· x 类：3x、-2x、5x、-4x（字母都是 x，指数都是 1）\n  → 合并：3x - 2x + 5x - 4x = 2x\n\n· 常数类：7 和 -3\n  → 合并：7 + (-3) = 4\n\n最终结果：2x + 4\n\n提示：4 个 x 项可以一次全选中一起合并，系数 3 - 2 + 5 - 4 = 2。'
  },
  {
    name: '参数a',
    terms: [mkP(2, 'x', 'a-1', 'a-1'), mk(3, 'x', 4), mkC(-5), mkP(1, 'x', '2a', '2a')],
    explain: '',
    termA: 'x^(a-1)',
    termB: 'x^4',
    letter: 'x',
    eqLeft: 'a - 1',
    eqRight: '4',
    answer: 5,
    op: '-',
    targetExp: 4,
    paramName: 'a'
  },
  {
    name: '参数b',
    terms: [mkP(2, 'x', 'b+1', 'b+1'), mk(5, 'x', 3), mkP(-1, 'y', 'b', 'b'), mkC(6)],
    explain: '',
    termA: 'x^(b+1)',
    termB: 'x^3',
    letter: 'x',
    eqLeft: 'b + 1',
    eqRight: '3',
    answer: 2,
    op: '+',
    targetExp: 3,
    paramName: 'b'
  },
]

const terms = ref([])
const merged = ref([])
const selected = ref(new Set())
const currentEx = ref(0)
const done = ref(false)
const error = ref('')
const paramInput = ref('')
const showMerge = ref(false)
const paramResult = ref(null)

function loadExample(i) {
  currentEx.value = i
  paramInput.value = ''
  showMerge.value = false
  paramResult.value = null
  terms.value = examples[i].terms.map(t => ({ ...t }))
  merged.value = []
  selected.value = new Set()
  done.value = false
  error.value = ''
}

function newRandom() {
  const n = 4 + Math.floor(Math.random() * 3)
  const pools = ['x1', 'x2', 'xy', 'c']
  const arr = []
  const pairType = pools[Math.floor(Math.random() * pools.length)]
  arr.push(randomTerm(pairType, 2))
  arr.push(randomTerm(pairType, 1))
  for (let i = 2; i < n; i++) {
    arr.push(randomTerm(pools[Math.floor(Math.random() * pools.length)], 1))
  }
  currentEx.value = -1
  terms.value = arr
  merged.value = []
  selected.value = new Set()
  done.value = false
  error.value = ''
  paramInput.value = ''
  paramResult.value = null
}

// 参数求解计算属性
const paramOp = computed(() => currentEx.value >= 0 ? examples[currentEx.value].op : '')
const targetExp = computed(() => currentEx.value >= 0 ? examples[currentEx.value].targetExp : 0)
const paramName = computed(() => currentEx.value >= 0 ? examples[currentEx.value].paramName : '')

// 实时计算：输入值 op 1 的结果
const calcResult = computed(() => {
  if (paramInput.value === '') return null
  const val = Number(paramInput.value)
  if (isNaN(val)) return null
  return paramOp.value === '-' ? val - 1 : val + 1
})

// 第一项动态显示：x^(5-1)，空输入时显示原始 x^(a-1)
const paramDisplayA = computed(() => {
  if (currentEx.value < 0) return ''
  const ex = examples[currentEx.value]
  if (paramInput.value === '') return ex.termA
  const val = Number(paramInput.value)
  if (isNaN(val)) return ex.termA
  return `x^(${val}${ex.op}1)`
})

// 是否输入了正确答案
const isParamCorrect = computed(() => {
  const val = Number(paramInput.value)
  return !isNaN(val) && val === examples[currentEx.value]?.answer
})

function randomTerm(type, coef) {
  if (type === 'c') return mkC(coef * (Math.random() < 0.5 ? 1 : -1))
  if (type === 'x1') return mk(coef * (Math.random() < 0.5 ? 1 : -1), 'x', 1)
  if (type === 'x2') return mk(coef * (Math.random() < 0.5 ? 1 : -1), 'x', 2)
  return mk(coef * (Math.random() < 0.5 ? 1 : -1), 'xy', 1)
}

// 格式化：普通项按 exp 显示（数字指数用 Unicode 上标），参数项按 expStr 显示（必须用 ^）
const SUP = ['⁰','¹','²','³','⁴','⁵','⁶','⁷','⁸','⁹'];
function toSup(n) {
  return String(n).split('').map(d => SUP[+d] || d).join('');
}
function formatTerm(t) {
  if (t.letter === null) return String(t.coef);
  const c = t.coef === 1 ? '' : (t.coef === -1 ? '-' : String(t.coef));
  const base = t.letter === 'xy' ? 'xy' : 'x';
  if (t.param) return c + base + '^(' + t.expStr + ')';
  const e = t.exp === 1 ? '' : toSup(t.exp);
  return c + base + e;
}

// 两个项是否同类：letter 相同 && exp 相同
function isLike(a, b) {
  return a.letter === b.letter && a.exp === b.exp
}

// 已选项是否全部同类
const allSelectedLike = computed(() => {
  const arr = [...selected.value]
  if (arr.length < 2) return false
  const first = terms.value[arr[0]]
  return arr.every(i => isLike(first, terms.value[i]))
})

// 能否合并：至少 2 项且全部同类
const canMerge = computed(() => selected.value.size >= 2 && allSelectedLike.value)

// 实时预览合并结果
const livePreview = computed(() => {
  if (!canMerge.value) return ''
  const arr = [...selected.value]
  const sum = arr.reduce((acc, i) => acc + terms.value[i].coef, 0)
  const base = terms.value[arr[0]]
  if (sum === 0) return '0（完全抵消）'
  return formatTerm({ ...base, coef: sum })
})

// 找一组同类项作为提示
const likeHint = computed(() => {
  for (let i = 0; i < terms.value.length; i++) {
    for (let j = i + 1; j < terms.value.length; j++) {
      if (isLike(terms.value[i], terms.value[j])) {
        return `第 ${i + 1} 项 和 第 ${j + 1} 项`
      }
    }
  }
  return ''
})

function toggleSelect(ti) {
  if (done.value) return
  const s = new Set(selected.value)
  if (s.has(ti)) s.delete(ti)
  else s.add(ti)
  selected.value = s
  error.value = ''
}

function mergeSelected() {
  if (!canMerge.value) {
    if (selected.value.size < 2) return
    error.value = '所选项不全是同类项，请检查字母和指数是否一致'
    return
  }
  const arr = [...selected.value].sort((a, b) => a - b)
  const first = terms.value[arr[0]]
  const sum = arr.reduce((acc, i) => acc + terms.value[i].coef, 0)

  // 生成标签
  let label
  if (sum === 0) {
    label = `（${arr.map(i => formatTerm(terms.value[i])).join(' + ')} 抵消为 0）`
  } else {
    label = formatTerm({ ...first, coef: sum }) + `  ← ${arr.map(i => formatTerm(terms.value[i])).join(' + ')}`
  }
  merged.value.push({ label })

  // 移除已选项
  const remain = terms.value.filter((_, idx) => !arr.includes(idx))
  terms.value = remain
  selected.value = new Set()
  error.value = ''

  // 判断是否还有能继续合并的同类项
  const canContinue = remain.some((_, idx) =>
    remain.some((_, idx2) => idx !== idx2 && isLike(remain[idx], remain[idx2]))
  )
  done.value = !canContinue
}

const finalResult = computed(() => {
  const parts = merged.value.map(m => {
    const idx = m.label.indexOf(' ← ')
    return idx === -1 ? m.label : m.label.slice(0, idx)
  })
  parts.push(...terms.value.map(t => formatTerm(t)))
  return parts.filter(p => p && p !== '0').join(' + ')
})

function resetExample() {
  if (currentEx.value >= 0) loadExample(currentEx.value)
  else newRandom()
}

// 参数求解验证
function checkParamAnswer() {
  const ex = examples[currentEx.value]
  const val = Number(paramInput.value)
  if (val === ex.answer) {
    showMerge.value = true
    paramResult.value = {
      correct: true,
      msg: `当 ${ex.eqLeft} = ${ex.eqRight} 时，参数 = ${ex.answer}，所以 ${ex.termA} = ${ex.termB}，两项确实是同类项。`
    }
  } else {
    showMerge.value = false
    paramResult.value = {
      correct: false,
      msg: `请解方程：${ex.eqLeft} = ${ex.eqRight}，算出参数是多少？`
    }
  }
}

onMounted(() => loadExample(0))
</script>
