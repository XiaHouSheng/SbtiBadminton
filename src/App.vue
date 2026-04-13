<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import { ProgressRoot, ProgressIndicator, Separator } from 'radix-vue'
import quizData from '../data.json'

const categories = quizData.category
const questions = quizData.questions
const rawMembers = quizData.members?.members ?? quizData.members ?? {}
const members = Object.values(rawMembers)

const memberByCode = new Map(members.map((m) => [m.code.toUpperCase(), m]))
const categoryByCode = new Map(categories.map((c) => [c.code, c]))

const currentIndex = ref(0)
const answers = ref({})
const submitted = ref(false)

const isDark = ref(false)

const totalQuestions = questions.length

const categoryLegend = computed(() => categories.map((item) => ({ ...item, colorSoft: `${item.color}1A` })))
const categoryGradient = computed(() => `linear-gradient(90deg, ${categories.map((c) => c.color).join(', ')})`)

const currentQuestion = computed(() => questions[currentIndex.value])
const selectedLabel = computed(() => answers.value[currentQuestion.value.id] ?? '')

const progress = computed(() => {
  if (submitted.value) return 100
  return Math.round((Object.keys(answers.value).length / totalQuestions) * 100)
})

const progressIndicatorStyle = computed(() => ({
  transform: `translateX(-${100 - progress.value}%)`,
  backgroundImage: categoryGradient.value,
}))

const themeAriaLabel = computed(() => (isDark.value ? '切换到浅色模式' : '切换到深色模式'))

const scoreResult = computed(() => {
  const scoreMap = new Map(members.map((m) => [m.code.toUpperCase(), 0]))

  for (const q of questions) {
    const pickedLabel = answers.value[q.id]
    const option = q.options.find((op) => op.label === pickedLabel)
    if (!option) continue

    for (const code of option.matches) {
      const normalized = String(code).toUpperCase()
      scoreMap.set(normalized, (scoreMap.get(normalized) || 0) + 1)
    }
  }

  const ranking = [...scoreMap.entries()]
    .map(([code, score]) => ({ code, score, member: memberByCode.get(code) }))
    .filter((item) => item.member)
    .sort((a, b) => {
      if (b.score !== a.score) return b.score - a.score
      return members.findIndex((m) => m.code === a.code) - members.findIndex((m) => m.code === b.code)
    })

  return ranking
})

const topResult = computed(() => scoreResult.value[0])
const topThree = computed(() => scoreResult.value.slice(0, 3))
const allAnswered = computed(() => Object.keys(answers.value).length === totalQuestions)

function getAutoDarkByHour() {
  const hour = new Date().getHours()
  return hour < 7 || hour >= 19
}

function applyTheme() {
  document.documentElement.classList.toggle('dark', isDark.value)
  document.body.classList.toggle('dark', isDark.value)
}

function toggleTheme() {
  isDark.value = !isDark.value
}

function chooseOption(label) {
  answers.value = { ...answers.value, [currentQuestion.value.id]: label }
}

function prevQuestion() {
  if (currentIndex.value > 0) currentIndex.value -= 1
}

function nextQuestion() {
  if (currentIndex.value < totalQuestions - 1) {
    currentIndex.value += 1
  }
}

function submitQuiz() {
  if (!allAnswered.value) return
  submitted.value = true
}

function restart() {
  answers.value = {}
  currentIndex.value = 0
  submitted.value = false
}

function jumpTo(index) {
  if (index >= 0 && index < totalQuestions) {
    currentIndex.value = index
  }
}

onMounted(() => {
  isDark.value = getAutoDarkByHour()
  applyTheme()
})

watch(isDark, applyTheme, { immediate: true })
</script>

<template>
  <main class="min-h-screen bg-slate-50 text-slate-800 transition-colors dark:bg-slate-900 dark:text-slate-100">
    <div class="relative mx-auto w-full max-w-5xl px-4 pb-24 pt-6 md:pb-12 md:pt-10">
      <header class="mb-6 rounded-2xl border border-slate-200 bg-white p-5 shadow-sm md:mb-8 md:p-6 dark:border-slate-700 dark:bg-slate-800">
        <div class="flex flex-wrap items-start justify-between gap-4">
          <div>
            <h1 class="text-2xl font-black tracking-tight md:text-4xl">SBTI · Badminton Type Indicator</h1>
            <p class="mt-2 text-sm text-slate-600 md:text-base dark:text-slate-300">
              12 道题，测出你的羽毛球人格。选你最真实的反应，不要端着。
            </p>
            <div class="mt-3 flex flex-wrap gap-2">
              <span
                v-for="group in categoryLegend"
                :key="group.code"
                class="inline-flex items-center gap-1 rounded-full border px-2.5 py-1 text-xs"
                :style="{ borderColor: `${group.color}66`, color: group.color, backgroundColor: group.colorSoft }"
              >
                <i class="h-1.5 w-1.5 rounded-full" :style="{ backgroundColor: group.color }"></i>
                {{ group.des }}
              </span>
            </div>
          </div>

          <div class="rounded-xl border border-slate-200 bg-slate-50 p-2 dark:border-slate-600 dark:bg-slate-700/60">
            <button
              type="button"
              class="inline-flex h-10 w-10 items-center justify-center rounded-full border border-slate-300 bg-white text-slate-600 transition hover:bg-slate-100 dark:border-slate-500 dark:bg-slate-700 dark:text-slate-200 dark:hover:bg-slate-600"
              :aria-label="themeAriaLabel"
              :title="themeAriaLabel"
              @click="toggleTheme"
            >
              <svg
                v-if="isDark"
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="currentColor"
                class="h-5 w-5"
              >
                <path
                  d="M12 2.25a.75.75 0 0 1 .75.75v2.25a.75.75 0 0 1-1.5 0V3a.75.75 0 0 1 .75-.75ZM7.05 4.11a.75.75 0 0 1 1.06 0l1.59 1.59a.75.75 0 0 1-1.06 1.06L7.05 5.17a.75.75 0 0 1 0-1.06Zm9.9 0a.75.75 0 0 1 0 1.06l-1.59 1.59a.75.75 0 1 1-1.06-1.06l1.59-1.59a.75.75 0 0 1 1.06 0ZM12 8.25a3.75 3.75 0 1 1 0 7.5 3.75 3.75 0 0 1 0-7.5ZM3.75 12a.75.75 0 0 1 .75-.75h2.25a.75.75 0 0 1 0 1.5H4.5a.75.75 0 0 1-.75-.75Zm13.5 0a.75.75 0 0 1 .75-.75h2.25a.75.75 0 0 1 0 1.5H18a.75.75 0 0 1-.75-.75Zm-2.95 5.24a.75.75 0 0 1 1.06 0l1.59 1.59a.75.75 0 0 1-1.06 1.06l-1.59-1.59a.75.75 0 0 1 0-1.06Zm-4.6 0a.75.75 0 0 1 0 1.06l-1.59 1.59a.75.75 0 1 1-1.06-1.06l1.59-1.59a.75.75 0 0 1 1.06 0ZM12 18.75a.75.75 0 0 1 .75.75v2.25a.75.75 0 0 1-1.5 0V19.5a.75.75 0 0 1 .75-.75Z"
                />
              </svg>
              <svg
                v-else
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="currentColor"
                class="h-5 w-5"
              >
                <path
                  fill-rule="evenodd"
                  d="M9.528 1.718a.75.75 0 0 1 .162.819A9 9 0 0 0 21.463 14.31a.75.75 0 0 1 .98.98A10.5 10.5 0 1 1 8.547 1.394a.75.75 0 0 1 .981.324Z"
                  clip-rule="evenodd"
                />
              </svg>
            </button>
          </div>
        </div>

        <div class="mt-5">
          <div class="mb-2 flex items-center justify-between text-xs text-slate-500 md:text-sm dark:text-slate-400">
            <span>进度</span>
            <span>{{ submitted ? '已完成' : `${Object.keys(answers).length}/${totalQuestions}` }}</span>
          </div>
          <ProgressRoot
            class="relative h-3 w-full overflow-hidden rounded-full bg-slate-200 dark:bg-slate-700"
            :model-value="progress"
            :max="100"
          >
            <ProgressIndicator class="h-full rounded-full transition-all duration-300" :style="progressIndicatorStyle" />
          </ProgressRoot>
        </div>
      </header>

      <section v-if="!submitted" class="grid gap-5 md:grid-cols-[1fr_220px] md:gap-6">
        <article class="rounded-2xl border border-slate-200 bg-white p-5 shadow-sm md:p-6 dark:border-slate-700 dark:bg-slate-800">
          <p class="mb-2 text-sm font-semibold text-slate-600 dark:text-slate-300">第 {{ currentQuestion.id }} 题 · 单选</p>
          <h2 class="text-lg font-extrabold leading-relaxed md:text-2xl">{{ currentQuestion.text }}</h2>

          <div class="mt-5 space-y-3 md:mt-6">
            <button
              v-for="option in currentQuestion.options"
              :key="option.label"
              type="button"
              class="group w-full rounded-2xl border p-4 text-left transition-all duration-200"
              :class="
                selectedLabel === option.label
                  ? 'border-slate-400 bg-slate-50 dark:border-slate-500 dark:bg-slate-700/40'
                  : 'border-slate-200 bg-white hover:-translate-y-0.5 hover:border-slate-300 hover:shadow-md dark:border-slate-700 dark:bg-slate-800 dark:hover:border-slate-500'
              "
              @click="chooseOption(option.label)"
            >
              <div class="flex items-start gap-3">
                <span
                  class="inline-flex h-7 w-7 shrink-0 items-center justify-center rounded-full text-xs font-black"
                  :class="
                    selectedLabel === option.label
                      ? 'bg-slate-700 text-white dark:bg-slate-200 dark:text-slate-900'
                      : 'bg-slate-100 text-slate-600 group-hover:bg-slate-200 dark:bg-slate-700 dark:text-slate-300'
                  "
                >
                  {{ option.label }}
                </span>
                <p class="text-sm leading-6 text-slate-700 dark:text-slate-200 md:text-base">{{ option.text }}</p>
              </div>
            </button>
          </div>

          <div class="mt-6 hidden flex-wrap gap-3 md:flex">
            <button
              type="button"
              class="rounded-lg border border-slate-300 px-4 py-2 text-sm hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-40 dark:border-slate-600 dark:hover:bg-slate-700"
              :disabled="currentIndex === 0"
              @click="prevQuestion"
            >
              上一题
            </button>
            <button
              type="button"
              class="rounded-lg border border-slate-300 px-4 py-2 text-sm hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-40 dark:border-slate-600 dark:hover:bg-slate-700"
              :disabled="currentIndex === totalQuestions - 1"
              @click="nextQuestion"
            >
              下一题
            </button>
            <button
              type="button"
              class="rounded-lg bg-sky-600 px-4 py-2 text-sm font-semibold text-white hover:bg-sky-500 disabled:cursor-not-allowed disabled:opacity-40"
              :disabled="!allAnswered"
              @click="submitQuiz"
            >
              提交结果
            </button>
          </div>
        </article>

        <aside class="rounded-2xl border border-slate-200 bg-white p-4 shadow-sm dark:border-slate-700 dark:bg-slate-800">
          <h3 class="mb-3 text-sm font-semibold text-slate-600 dark:text-slate-300">题目导航</h3>
          <div class="grid grid-cols-4 gap-2">
            <button
              v-for="(q, idx) in questions"
              :key="q.id"
              type="button"
              class="rounded-lg border px-0 py-2 text-xs font-bold transition"
              :class="
                idx === currentIndex
                  ? 'border-sky-500 bg-sky-100 text-sky-700 dark:bg-sky-900/40 dark:text-sky-300'
                  : answers[q.id]
                    ? 'border-emerald-400 bg-emerald-50 text-emerald-700 dark:bg-emerald-900/30 dark:text-emerald-300'
                    : 'border-slate-300 text-slate-600 hover:bg-slate-50 dark:border-slate-600 dark:text-slate-300 dark:hover:bg-slate-800'
              "
              @click="jumpTo(idx)"
            >
              {{ q.id }}
            </button>
          </div>
        </aside>
      </section>

      <section v-else-if="topResult" class="space-y-6">
        <article class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm md:p-8 dark:border-slate-700 dark:bg-slate-800">
          <p class="text-sm text-slate-500 dark:text-slate-400">你的类型</p>

          <div class="mt-4 grid gap-4 md:grid-cols-[1fr_260px] md:items-stretch">
            <div
              class="rounded-xl border-l-4 bg-slate-50 p-4 dark:bg-slate-700/40"
              :style="{ borderLeftColor: categoryByCode.get(topResult.member.category)?.color || '#0ea5e9' }"
            >
              <span
                class="inline-flex items-center rounded-full px-3 py-1 text-xs font-bold"
                :style="{
                  backgroundColor: `${categoryByCode.get(topResult.member.category)?.color || '#0ea5e9'}20`,
                  color: categoryByCode.get(topResult.member.category)?.color || '#0ea5e9',
                }"
              >
                {{ categoryByCode.get(topResult.member.category)?.des }}
              </span>

              <h2 class="mt-3 text-3xl font-black tracking-tight md:text-5xl">
                {{ topResult.member.name }}
                <span
                  class="text-3xl font-extrabold md:text-5xl"
                  :style="{ color: categoryByCode.get(topResult.member.category)?.color || '#0ea5e9' }"
                >
                  （{{ topResult.code }}）
                </span>
              </h2>

              <div class="mt-4 rounded-xl border border-slate-200 bg-white p-4 dark:border-slate-700 dark:bg-slate-800">
                <p class="text-xs font-semibold tracking-wide text-slate-500 dark:text-slate-300">类型短评</p>
                <p class="mt-2 text-base text-sky-700 dark:text-sky-300">{{ topResult.member.brief }}</p>
              </div>

              <div
                v-if="topResult.member.traits?.length"
                class="mt-4 rounded-xl border border-slate-200 bg-white p-4 dark:border-slate-700 dark:bg-slate-800"
              >
                <p class="text-xs font-semibold tracking-wide text-slate-500 dark:text-slate-300">人格标签</p>
                <div class="mt-2 flex flex-wrap gap-2">
                  <span
                    v-for="tag in topResult.member.traits"
                    :key="tag"
                    class="rounded-full border border-slate-300 bg-slate-50 px-3 py-1.5 text-xs text-slate-700 dark:border-slate-600 dark:bg-slate-700 dark:text-slate-200"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>

            <div class="h-full rounded-xl border border-dashed border-slate-300 bg-slate-50 p-3 dark:border-slate-600 dark:bg-slate-700/30">
              <div class="h-40 w-full rounded-lg border border-slate-200 bg-white md:h-full md:min-h-[260px] dark:border-slate-600 dark:bg-slate-800">
                <div class="flex h-full items-center justify-center text-sm text-slate-400 dark:text-slate-500">插图预留区</div>
              </div>
            </div>
          </div>

          <Separator class="my-6 h-px bg-slate-200 dark:bg-slate-700" />
          <div class="rounded-xl border border-slate-200 bg-slate-50 p-4 dark:border-slate-700 dark:bg-slate-700/40">
            <p class="text-xs font-semibold tracking-wide text-slate-500 dark:text-slate-300">毒舌诊断</p>
            <p class="mt-2 whitespace-pre-line leading-8 text-slate-700 dark:text-slate-200">{{ topResult.member.diagnosis }}</p>
          </div>

          <div
            v-if="topResult.member.advice"
            class="mt-4 rounded-xl border border-amber-200 bg-amber-50 p-4 dark:border-amber-700/50 dark:bg-amber-900/20"
          >
            <p class="text-xs font-semibold tracking-wide text-amber-700 dark:text-amber-300">实战建议</p>
            <p class="mt-2 leading-7 text-amber-900 dark:text-amber-100">{{ topResult.member.advice }}</p>
          </div>
        </article>

        <article class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm dark:border-slate-700 dark:bg-slate-800">
          <h3 class="text-lg font-bold">匹配度 Top 3</h3>
          <ul class="mt-4 space-y-3">
            <li
              v-for="item in topThree"
              :key="item.code"
              class="flex items-center justify-between rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 dark:border-slate-700 dark:bg-slate-800"
            >
              <span>
                {{ item.member.name }}
                <span :style="{ color: categoryByCode.get(item.member.category)?.color || '#0ea5e9' }">（{{ item.code }}）</span>
              </span>
              <span class="font-semibold text-sky-700 dark:text-sky-300">{{ item.score }} 分</span>
              <span
                class="ml-3 h-2.5 w-2.5 rounded-full"
                :style="{ backgroundColor: categoryByCode.get(item.member.category)?.color || '#64748b' }"
              ></span>
            </li>
          </ul>

          <button
            type="button"
            class="mt-6 rounded-lg bg-sky-600 px-4 py-2 text-sm font-semibold text-white hover:bg-sky-500"
            @click="restart"
          >
            再测一次
          </button>
        </article>
      </section>
    </div>

    <div
      v-if="!submitted"
      class="fixed inset-x-0 bottom-0 z-30 border-t border-white/70 bg-white/90 p-3 backdrop-blur md:hidden dark:border-slate-700 dark:bg-slate-900/90"
    >
      <div class="mx-auto grid max-w-5xl grid-cols-3 gap-2">
        <button
          type="button"
          class="rounded-xl border border-slate-300 px-3 py-2 text-sm font-semibold disabled:opacity-40 dark:border-slate-600"
          :disabled="currentIndex === 0"
          @click="prevQuestion"
        >
          上一题
        </button>
        <button
          type="button"
          class="rounded-xl border border-slate-300 px-3 py-2 text-sm font-semibold disabled:opacity-40 dark:border-slate-600"
          :disabled="currentIndex === totalQuestions - 1"
          @click="nextQuestion"
        >
          下一题
        </button>
        <button
          type="button"
          class="rounded-xl bg-slate-700 px-3 py-2 text-sm font-semibold text-white disabled:opacity-40 dark:bg-slate-200 dark:text-slate-900"
          :disabled="!allAnswered"
          @click="submitQuiz"
        >
          看结果
        </button>
      </div>
    </div>
  </main>
</template>
