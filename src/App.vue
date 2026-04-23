<script setup lang="ts">
import { computed, ref, onMounted, onUnmounted, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import { useI18n } from './i18n'
import { socialIcons } from './data/socialIcons'

const route = useRoute()
const router = useRouter()
const { locale, localeOptions, setLocale, t } = useI18n()

const isFirstLoad = ref(true)

const dismissLoading = () => {
  const el = document.getElementById('loading-screen')
  if (el && !el.classList.contains('loaded')) {
    el.classList.add('loaded')
    const remove = () => el.remove()
    el.addEventListener('transitionend', remove, { once: true })
    setTimeout(remove, 600)
  }
}

router.isReady().then(() => {
  requestAnimationFrame(dismissLoading)
})

const onAfterEnter = () => {
  isFirstLoad.value = false
}

type AuthorSocialLink = {
  label: string
  href: string
  title: string
  brand: 'xiaoheihe' | 'bilibili' | 'xiaohongshu' | 'github'
}

const isLangOpen = ref(false)
const isNavOpen = ref(false)
const langDropdownRef = ref<HTMLElement | null>(null)

const currentLabel = computed(() => {
  return localeOptions.find(o => o.code === locale.value)?.label || 'Language'
})

const toggleLangDropdown = () => {
  isLangOpen.value = !isLangOpen.value
}

const toggleNav = () => {
  isNavOpen.value = !isNavOpen.value
}

const handleResize = () => {
  if (window.innerWidth > 768) {
    isNavOpen.value = false
  }
}

const handleNavClick = (e: MouseEvent) => {
  const target = e.target as HTMLElement | null
  if (target?.closest('a')) {
    isNavOpen.value = false
    isLangOpen.value = false
  }
}

const selectLanguage = (code: string) => {
  setLocale(code as never)
  isLangOpen.value = false
  isNavOpen.value = false
}

const closeLangDropdown = (e: MouseEvent) => {
  if (langDropdownRef.value && !langDropdownRef.value.contains(e.target as Node)) {
    isLangOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', closeLangDropdown)
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  document.removeEventListener('click', closeLangDropdown)
  window.removeEventListener('resize', handleResize)
})

watch(() => route.path, () => {
  isNavOpen.value = false
  isLangOpen.value = false
})

const showFooter = computed(() => route.path !== '/quiz')
const routeTransitionName = computed(() => {
  if (isFirstLoad.value) return ''
  return route.path === '/quiz' ? 'page-fade-static' : 'page-fade'
})

const authorSocialLinks: AuthorSocialLink[] = []
</script>

<template>
  <div class="site-shell">
    <header class="site-header">
      <RouterLink class="brand-lockup" to="/">
        <div class="brand-logo" aria-hidden="true">
          <span class="dot dot-1"></span>
          <span class="dot dot-2"></span>
          <span class="dot dot-3"></span>
          <span class="dot dot-4"></span>
        </div>
        <span class="brand-name">ACGTI</span>
      </RouterLink>

      <button
        class="mobile-nav-toggle"
        type="button"
        @click="toggleNav"
        :aria-expanded="isNavOpen"
        :aria-label="isNavOpen ? 'Close navigation' : 'Open navigation'"
      >
        <svg v-if="!isNavOpen" viewBox="0 0 24 24" width="24" height="24" stroke="currentColor" stroke-width="2" fill="none" aria-hidden="true">
          <path d="M3 6h18M3 12h18M3 18h18" />
        </svg>
        <svg v-else viewBox="0 0 24 24" width="24" height="24" stroke="currentColor" stroke-width="2" fill="none" aria-hidden="true">
          <path d="M18 6L6 18M6 6l12 12" />
        </svg>
      </button>

      <nav class="site-nav" :class="{ 'is-open': isNavOpen }" @click="handleNavClick">
        <div class="lang-dropdown" :class="{ 'is-open': isLangOpen }" ref="langDropdownRef">
          <button class="lang-dropdown-trigger" type="button" @click.prevent="toggleLangDropdown" :aria-label="t('app.language.label')" :aria-expanded="isLangOpen">
            {{ currentLabel }}
            <span class="arrow"></span>
          </button>
          <transition name="dropdown">
            <ul class="lang-dropdown-menu" v-show="isLangOpen" role="listbox">
              <li 
                v-for="option in localeOptions" 
                :key="option.code"
                role="option"
                :aria-selected="option.code === locale"
                :class="{ active: option.code === locale }"
                @click.stop="selectLanguage(option.code)"
              >
                {{ option.label }}
              </li>
            </ul>
          </transition>
        </div>
        <RouterLink to="/characters">{{ t('app.nav.characters') }}</RouterLink>
        <RouterLink to="/stats">{{ t('app.nav.stats') || 'Stats' }}</RouterLink>
        <RouterLink to="/about">{{ t('app.nav.about') }}</RouterLink>
        <RouterLink to="/result">{{ t('app.nav.result') }}</RouterLink>
        <RouterLink to="/quiz" class="button button-primary nav-cta">{{ t('app.nav.cta') }}</RouterLink>
      </nav>
    </header>

    <main class="site-main">
      <router-view v-slot="{ Component }">
        <transition :name="routeTransitionName" mode="out-in" @after-enter="onAfterEnter">
          <component :is="Component" />
        </transition>
      </router-view>
    </main>

    <footer v-if="showFooter" class="site-footer">
      <div class="footer-bottom">
        <p class="footer-copyright">© 2026 ACGTI Project · <a href="https://beian.miit.gov.cn/" target="_blank" rel="noopener noreferrer" style="color: inherit; text-decoration: none;">湘ICP备2026014578号</a></p>
      </div>
    </footer>
  </div>
</template>


