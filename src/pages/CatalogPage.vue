<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import { onBeforeRouteLeave, useRoute, useRouter, type LocationQueryRaw } from 'vue-router'
import { ArrowRight, ArrowUpRight, BookOpen, Clock3, Layers3, Search, SlidersHorizontal, X } from 'lucide-vue-next'
import { api, auth, errorText, kindNames, type CourseCard, type Page } from '../api'

type LessonResult = { id: string; title: string; summary: string; kind: string; course_slug: string; course_title: string; url: string }
type Facets = { tags: {name: string; count: number}[]; creators: {id: string; name: string; count: number}[]; kinds: {name: string; count: number}[] }
const route = useRoute(), router = useRouter()

function queryValue(key: string) {
  const value = route.query[key]
  return typeof value === 'string' ? value : ''
}

const q = ref(''), tag = ref(''), kind = ref(''), creator = ref('')
const sort = ref('relevance'), mode = ref('course'), page = ref(1)
const items = ref<CourseCard[]>([]), lessonItems = ref<LessonResult[]>([])
const total = ref(0), loading = ref(true), error = ref('')
const stats = ref({ course_count: 0, lesson_count: 0, creator_count: 0 })
const facets = ref<Facets>({ tags: [], creators: [], kinds: [] })
const searchInput = ref<HTMLInputElement | null>(null)
const lessonMode = computed(() => mode.value === 'lesson' && Boolean(q.value.trim()))
const hasFilters = computed(() => Boolean(q.value.trim() || tag.value || kind.value || creator.value))
const pageSize = 12
let request = 0
let timer: ReturnType<typeof setTimeout> | undefined
let restoreScroll = Number(history.state?.catalogScroll) || 0

function readQuery() {
  q.value = queryValue('q').slice(0, 100)
  tag.value = queryValue('tag')
  creator.value = queryValue('creator_id')
  const selectedKind = queryValue('kind')
  kind.value = Object.hasOwn(kindNames, selectedKind) ? selectedKind : ''
  const selectedSort = queryValue('sort')
  sort.value = ['published', 'title'].includes(selectedSort) ? selectedSort : 'relevance'
  mode.value = queryValue('mode') === 'lesson' && q.value.trim() ? 'lesson' : 'course'
  const selectedPage = Number(queryValue('page'))
  page.value = Number.isSafeInteger(selectedPage) && selectedPage > 0 ? selectedPage : 1
}

function catalogQuery(pageNumber: number): LocationQueryRaw {
  return {
    q: q.value || undefined,
    tag: tag.value || undefined,
    kind: kind.value || undefined,
    creator_id: creator.value || undefined,
    sort: sort.value === 'relevance' ? undefined : sort.value,
    mode: lessonMode.value ? 'lesson' : undefined,
    page: pageNumber > 1 ? String(pageNumber) : undefined,
  }
}

async function load() {
  const id = ++request
  loading.value = true
  error.value = ''
  const params = new URLSearchParams({ page: String(page.value), page_size: String(pageSize), q: q.value.trim() })
  if (tag.value) params.set('tag', tag.value)
  if (kind.value) params.set('kind', kind.value)
  if (creator.value) params.set('creator_id', creator.value)
  try {
    if (lessonMode.value) {
      params.set('type', 'lesson')
      const result = await api<Page<LessonResult>>(`/search?${params}`)
      if (id !== request) return
      lessonItems.value = result.items
      total.value = result.total
    } else {
      params.set('sort', sort.value)
      const result = await api<Page<CourseCard>>(`/courses?${params}`)
      if (id !== request) return
      items.value = result.items
      total.value = result.total
    }
    const lastPage = Math.max(1, Math.ceil(total.value / pageSize))
    if (page.value > lastPage) await router.replace({ query: catalogQuery(lastPage) })
  } catch (e) {
    if (id === request) error.value = errorText(e)
  } finally {
    if (id === request) loading.value = false
  }
  if (id === request && !error.value && restoreScroll) {
    await nextTick()
    if (id === request) {
      window.scrollTo(0, restoreScroll)
      restoreScroll = 0
    }
  }
}

function rememberScroll() {
  if (history.state?.current === route.fullPath) {
    history.replaceState({ ...history.state, catalogScroll: window.scrollY }, '')
  }
}

function clear() {
  q.value = ''
  tag.value = ''
  kind.value = ''
  creator.value = ''
  sort.value = 'relevance'
  mode.value = 'course'
}

let hydrating = false
readQuery()
watch(() => route.fullPath, () => {
  if (route.path !== '/catalog') return
  hydrating = true
  readQuery()
  void nextTick(() => { hydrating = false })
  clearTimeout(timer)
  request++
  loading.value = true
  timer = setTimeout(load, 250)
}, { flush: 'sync' })
watch([q, tag, kind, creator, sort, mode], () => {
  if (hydrating) return
  void router.replace({ query: catalogQuery(1), state: { catalogScroll: 0 } })
})

function goPage(value: number) {
  void router.replace({ query: catalogQuery(value), state: { catalogScroll: 0 } })
}
function onSlashKey(event: KeyboardEvent) {
  if (event.key !== '/' || event.ctrlKey || event.metaKey || event.altKey) return
  if (event.target instanceof HTMLElement && event.target.closest('input, textarea, select, [contenteditable="true"]')) return
  event.preventDefault()
  searchInput.value?.focus()
}
onBeforeRouteLeave(rememberScroll)
onMounted(async () => {
  window.addEventListener('pagehide', rememberScroll)
  window.addEventListener('keydown', onSlashKey)
  await Promise.all([
    load(),
    api<typeof stats.value>('/catalog/stats').then(result => { stats.value = result }).catch(() => {}),
    api<Facets>('/catalog/facets').then(result => { facets.value = result }).catch(() => {}),
  ])
})
onUnmounted(() => {
  window.removeEventListener('pagehide', rememberScroll)
  window.removeEventListener('keydown', onSlashKey)
  clearTimeout(timer)
  request++
})
</script>

<template>
  <section class="catalog-hero">
    <div class="hero-copy">
      <p class="eyebrow"><span class="small-line"></span>课程目录</p>
      <h1>把推导、图像与实验<span>放在同一页</span></h1>
      <p class="hero-description">浏览已发布课程，按关键词、标签或制作人快速定位讲义、课堂实验与可下载资料。</p>
    </div>
    <div class="hero-stats" aria-label="平台课程概览">
      <div><strong>{{ stats.course_count }}</strong><span>门已上架课程</span></div>
      <i></i>
      <div><strong>{{ stats.lesson_count }}</strong><span>节交互课时</span></div>
      <i></i>
      <div><strong>{{ stats.creator_count }}</strong><span>位内容制作人</span></div>
    </div>
  </section>

  <section class="catalog-section" aria-labelledby="catalog-title">
    <div class="section-heading">
      <div><h2 id="catalog-title">全部课程<span class="count-chip">{{ hasFilters ? `${total} / ${stats.course_count}` : stats.course_count }}</span></h2></div>
      <button v-if="hasFilters" class="text-button" @click="clear">清除全部筛选</button>
    </div>

    <div class="catalog-toolbar">
      <div class="search-field">
        <Search :size="18" />
        <input ref="searchInput" v-model="q" aria-label="搜索课程、章节或制作人" maxlength="100" placeholder="搜索课程、章节、制作人或课时关键词…">
        <button v-if="q" class="icon-button" aria-label="清除搜索" @click="q = ''"><X :size="16" /></button>
        <kbd v-else title="按 / 聚焦搜索">/</kbd>
      </div>
      <label class="select-field"><SlidersHorizontal :size="16" /><span class="sr-only">排序方式</span><select v-model="sort" :disabled="lessonMode"><option value="relevance">推荐排序</option><option value="published">最近发布</option><option value="title">课程名称</option></select></label>
    </div>

    <div v-if="q.trim()" class="search-mode">
      <span>搜索范围</span>
      <button :aria-pressed="!lessonMode" :class="{ selected: !lessonMode }" @click="mode = 'course'">课程</button>
      <button :aria-pressed="lessonMode" :class="{ selected: lessonMode }" @click="mode = 'lesson'">已发布课时</button>
      <span v-if="lessonMode" class="muted">按课时标题、摘要与关键词匹配</span>
    </div>

    <div class="filter-row">
      <div class="tag-filters" aria-label="按标签筛选">
        <button :aria-pressed="!tag" :class="{ active: !tag }" @click="tag = ''; mode = 'course'">全部标签</button>
        <button v-for="item in facets.tags" :key="item.name" :aria-pressed="tag === item.name" :class="{ active: tag === item.name }" @click="tag = item.name; mode = 'course'">{{ item.name }}</button>
      </div>
      <div class="compact-filters">
        <select v-model="kind" aria-label="课时类型"><option value="">所有类型</option><option v-for="item in facets.kinds" :key="item.name" :value="item.name">{{ kindNames[item.name] || item.name }}</option></select>
        <select v-model="creator" aria-label="制作人"><option value="">所有制作人</option><option v-for="item in facets.creators" :key="item.id" :value="item.id">{{ item.name }}</option></select>
      </div>
    </div>

    <div v-if="error" class="alert error" role="alert">{{ error }}<button @click="load" class="text-button">重新加载</button></div>
    <div v-else-if="loading" class="course-grid" aria-busy="true" aria-label="正在加载课程"><div v-for="n in 3" :key="n" class="skeleton-card"><div></div><span></span><span></span></div></div>
    <div v-else-if="!total" class="empty-state"><Search :size="32" /><h3>{{ hasFilters ? '还没有找到匹配的内容' : '暂无已上架课程' }}</h3><p>{{ hasFilters ? '试试更短的关键词，或清除筛选条件。' : '管理员同步并上架课程后，会显示在这里。' }}</p><button v-if="hasFilters" class="button secondary" @click="clear">清除筛选</button><RouterLink v-else-if="auth.user?.role === 'admin'" to="/admin/courses" class="button primary">前往课程管理 <ArrowRight :size="16" /></RouterLink></div>
    <div v-else-if="lessonMode" class="search-lessons"><a v-for="lesson in lessonItems" :key="lesson.course_slug + lesson.id" :href="lesson.url" class="search-lesson" @click="rememberScroll"><span class="lesson-icon"><BookOpen :size="20" /></span><div><span class="overline">{{ lesson.course_title }} · {{ kindNames[lesson.kind] }}</span><h3>{{ lesson.title }}</h3><p>{{ lesson.summary }}</p></div><ArrowUpRight :size="20" /></a></div>
    <div v-else class="course-grid">
      <RouterLink v-for="(course, index) in items" :key="course.id" :to="{ path: course.detail_url, state: { catalogFrom: route.fullPath } }" class="course-card">
        <div class="course-art">
          <img :src="course.cover.url" :alt="course.cover.alt" :loading="index ? 'lazy' : 'eager'">
          <span class="course-level">{{ ({ introductory: '入门基础', intermediate: '进阶课程', advanced: '深入专题' } as Record<string, string>)[course.level || ''] || '交互式课程' }}</span>
          <span class="art-arrow" aria-hidden="true"><ArrowUpRight :size="18" /></span>
        </div>
        <div class="course-card-body">
          <div class="card-tags"><span v-for="item in course.tags.slice(0, 3)" :key="item">{{ item }}</span></div>
          <h3>{{ course.title }}</h3>
          <p>{{ course.summary }}</p>
          <div class="card-author"><span class="mini-avatar">{{ course.creators[0]?.name.slice(0, 1) }}</span><span>{{ course.creators.map(c => c.name).join(' · ') }}</span></div>
          <div class="course-card-footer"><span><Layers3 :size="15" />{{ course.counts.lesson_count }} 个课时</span><span><Clock3 :size="15" />{{ course.counts.lessons_without_duration ? '自主节奏' : course.counts.known_duration_minutes + ' 分钟' }}</span></div>
        </div>
      </RouterLink>
    </div>

    <div v-if="!loading && !error && total" class="pagination"><span>共 {{ total }} {{ lessonMode ? '个课时' : '门课程' }}</span><div><button class="button small secondary" :disabled="page === 1" @click="goPage(page - 1)">上一页</button><span>{{ page }} / {{ Math.max(1, Math.ceil(total / pageSize)) }}</span><button class="button small secondary" :disabled="page * pageSize >= total" @click="goPage(page + 1)">下一页</button></div></div>
  </section>
</template>
