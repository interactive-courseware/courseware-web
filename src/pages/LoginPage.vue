<script setup lang="ts">
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ArrowRight, BookOpen, Eye, EyeOff, LockKeyhole } from 'lucide-vue-next'
import { auth, errorText, signIn } from '../api'
const username = ref(''), password = ref(''), visible = ref(false), busy = ref(false), error = ref('')
const router = useRouter(), route = useRoute()
async function submit() {
  busy.value = true; error.value = ''
  try {
    await signIn(username.value.trim(), password.value)
    const next = typeof route.query.next === 'string' ? route.query.next : ''
    await router.replace(auth.user?.must_change_password ? '/password' : next.startsWith('/') && !next.startsWith('//') && !next.includes('\\') && next !== '/login' ? next : '/catalog')
  } catch (e) { error.value = errorText(e) } finally { busy.value = false }
}
</script>
<template>
  <div class="login-page"><section class="login-story"><div class="brand"><span class="brand-icon"><BookOpen :size="22" /></span><span>courseware</span></div><div class="login-story-content"><p class="eyebrow">交互式课程平台</p><h1>推导、图像与实验，<br>在课堂里<span>彼此印证。</span></h1><p>统一管理多门理工科交互式课程、分讲讲义与可编辑课件，支持按账号授权与版本化发布。</p><div class="login-graph" aria-hidden="true"><div class="graph-axis"></div><div class="graph-line line-one"></div><div class="graph-line line-two"></div><div class="graph-line line-three"></div><span class="graph-point"></span></div></div><span class="login-footnote">COURSEWARE · 教学与实验入口</span></section><section class="login-form-section"><form class="login-form" @submit.prevent="submit"><span class="overline">成员登录</span><h2>进入课程空间</h2><p class="muted">使用管理员分配的账号与密码登录。</p><div v-if="route.query.changed" class="alert success" role="status">密码已更新，请使用新密码登录。</div><div v-if="error" class="alert error" role="alert">{{ error }}</div><label for="username">用户名</label><input id="username" v-model="username" autocomplete="username" required maxlength="80" placeholder="输入你的用户名" autofocus><label for="password">密码</label><div class="password-input"><input id="password" v-model="password" :type="visible ? 'text' : 'password'" autocomplete="current-password" required maxlength="200" placeholder="输入密码"><button type="button" class="icon-button" :aria-label="visible ? '隐藏密码' : '显示密码'" @click="visible = !visible"><EyeOff v-if="visible" :size="18" /><Eye v-else :size="18" /></button></div><button class="button primary login-submit" :disabled="busy">{{ busy ? '正在登录…' : '进入学习空间' }}<ArrowRight :size="18" /></button><p class="login-help"><LockKeyhole :size="14" />账号由管理员创建。如需账号或重置密码，请联系管理员。</p></form></section></div>
</template>
