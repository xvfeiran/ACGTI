<template>
  <div class="home">
    <UpdatePopup />

    <HeroSection />

    <StatsSection />

    <FeaturedStream />

    <section class="feature feature-light" v-reveal>
      <div class="container feature-layout">
        <article>
          <p class="feature-tag tag-green">Personality Types</p>
          <h2 class="feature-title">{{ t('home.featureA.title') }}</h2>
          <p class="feature-copy">{{ t('home.featureA.copy') }}</p>
          <div class="feature-actions">
            <RouterLink to="/about" class="btn btn-green">{{ t('home.featureA.button') }}</RouterLink>
            <RouterLink to="/about" class="link-green">{{ t('home.featureA.link') }}</RouterLink>
          </div>
        </article>
        <aside class="feature-illustration office-1" aria-hidden="true">
          <div class="window"></div>
          <div class="window"></div>
          <div class="figure a"></div>
          <div class="figure b"></div>
          <div class="figure c"></div>
          <div class="desk"></div>
        </aside>
      </div>
    </section>

    <section class="feature feature-alt" v-reveal>
      <div class="container feature-layout reverse">
        <aside class="feature-illustration office-2" aria-hidden="true">
          <div class="figure d"></div>
          <div class="figure e"></div>
          <div class="figure f"></div>
          <div class="desk"></div>
        </aside>
        <article>
          <p class="feature-tag tag-blue">Results</p>
          <h2 class="feature-title">{{ t('home.featureB.title') }}</h2>
          <p class="feature-copy">{{ t('home.featureB.copy') }}</p>
          <RouterLink to="/quiz" class="btn btn-blue">{{ t('home.featureB.button') }}</RouterLink>
        </article>
      </div>
    </section>

    <TestimonialsSection />

    <!-- Stats / Leaderboard entry -->
    <section class="feature feature-light text-center" style="padding-top: 4rem; padding-bottom: 4rem;" v-reveal>
      <div class="container">
        <p class="feature-copy" style="max-width: 500px; margin: 0 auto 1.5rem; color: #666;">
          {{ t('home.statsLink').replace(' →', '') }}
        </p>
        <RouterLink to="/stats" class="btn btn-green" style="display: inline-flex; align-items: center; gap: 0.5rem;">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="width: 1.1rem; height: 1.1rem;"><path d="M18 20V10"/><path d="M12 20V4"/><path d="M6 20v-6"/></svg>
          {{ t('home.statsLink') }}
        </RouterLink>
      </div>
    </section>

    <section class="cta">
      <div class="cta-top-wave"></div>
      <div class="container cta-inner">
        <h2>{{ t('home.ctaTitle') }}</h2>
        <RouterLink to="/quiz" class="hero-button">{{ t('home.ctaButton') }}</RouterLink>
      </div>
      <div class="cta-bottom-wave"></div>
    </section>
  </div>
</template>

<script setup lang="ts">
import AdsenseSlot from '../components/AdsenseSlot.vue'
import UpdatePopup from '../components/home/UpdatePopup.vue'
import HeroSection from '../components/home/HeroSection.vue'
import StatsSection from '../components/home/StatsSection.vue'
import FeaturedStream from '../components/home/FeaturedStream.vue'
import TestimonialsSection from '../components/home/TestimonialsSection.vue'
import { computed } from 'vue'
import { useI18n } from '../i18n'
import { useSeo } from '../composables/useSeo'

useSeo({
  title: 'ACGTI 官网 - ACG Type Indicator | 二次元角色原型测试',
  description: 'ACGTI 官网，ACG Type Indicator 二次元角色原型测试。回答 39 道情境式问题，获得唯一命中的角色代码，查看 MBTI 维度倾向与二次元角色原型解析。',
  path: '/',
  jsonLd: {
    '@context': 'https://schema.org',
    '@type': 'WebSite',
    name: 'ACGTI',
    alternateName: 'ACG Type Indicator',
    url: 'https://github.com/xvfeiran/ACGTI',
    description: '以 MBTI 为基础的二次元角色原型测试',
    potentialAction: {
      '@type': 'TakeAction',
      target: 'https://github.com/xvfeiran/ACGTI',
      name: '开始测试',
    },
  },
})

const homeAdSlot = String(import.meta.env.VITE_ADSENSE_SLOT_HOME ?? '').trim()
const { t, tm } = useI18n()

const communityCards = computed(() => {
  const raw = tm<Array<{ title: string; desc: string; icon: string }>>('home.communityCards')
  return Array.isArray(raw) ? raw : []
})
</script>

<style scoped>
.home {
  background: #fff;
  color: #333;
}

.container {
  width: min(1200px, calc(100% - 2rem));
  margin: 0 auto;
  position: relative;
  z-index: 1;
}

.ad-section {
  padding: 0 0 3rem;
}

.feature {
  position: relative;
  padding: 5.5rem 0;
  overflow: hidden;
}

.feature::before {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(170deg, #f7f8f9 0%, #fff 55%);
  z-index: 0;
}

.feature-alt::before {
  background: linear-gradient(192deg, #f7f8f9 0%, #fff 58%);
}

.feature-layout {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3.5rem;
  align-items: center;
}

.reverse {
  grid-template-columns: 1fr 1fr;
}

.feature-tag {
  margin: 0 0 1rem;
  font-size: 0.78rem;
  letter-spacing: 0.13em;
  font-weight: 800;
  text-transform: uppercase;
}

.tag-green { color: #3ba17c; }
.tag-blue { color: #4298b4; }

.feature-title {
  margin: 0;
  font-size: clamp(2rem, 4.5vw, 2.7rem);
  line-height: 1.2;
}

.feature-copy {
  margin: 1.3rem 0 1.8rem;
  color: #666;
  font-size: 1.125rem;
  line-height: 1.75;
}

.feature-actions {
  display: flex;
  gap: 1.1rem;
  flex-wrap: wrap;
  align-items: center;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 50px;
  border-radius: 999px;
  padding: 0 1.6rem;
  color: #fff;
  font-weight: 700;
}

.btn-green { background: #3ba17c; }
.btn-blue { background: #4298b4; }
.link-green {
  color: #3ba17c;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-size: 0.85rem;
}

.feature-illustration {
  height: 390px;
  border-radius: 18px;
  border: 1px solid #e7ebee;
  background: #fff;
  box-shadow: 0 20px 50px rgba(20, 33, 45, 0.08);
  position: relative;
  overflow: hidden;
}

.feature-illustration::before {
  content: "";
  position: absolute;
  inset: 0;
  background: rgba(246, 248, 249, 0.8);
  clip-path: polygon(0 0, 100% 6%, 100% 96%, 0 100%);
}

.office-1 .window {
  position: absolute;
  top: 42px;
  width: 36%;
  height: 96px;
  background: #d7e7ef;
  border-radius: 8px;
}

.office-1 .window:first-child { left: 8%; }
.office-1 .window:last-child { right: 8%; }

.figure {
  position: absolute;
  bottom: 52px;
  width: 58px;
  border-radius: 12px 12px 6px 6px;
}

.office-1 .a {
  left: 24%;
  height: 170px;
  background: #5aa273;
}

.office-1 .b {
  left: 44%;
  height: 136px;
  background: #8a609d;
}

.office-1 .c {
  left: 63%;
  height: 154px;
  background: #68b6ce;
}

.office-2 .d {
  left: 26%;
  height: 132px;
  background: #8a609d;
}

.office-2 .e {
  left: 48%;
  height: 176px;
  background: #5aa273;
}

.office-2 .f {
  left: 68%;
  height: 156px;
  background: #e5b540;
}

.desk {
  position: absolute;
  bottom: 26px;
  left: 10%;
  width: 80%;
  height: 16px;
  border-radius: 8px;
  background: #51575f;
}

.hero-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-size: 1.125rem;
  min-height: 56px;
  min-width: 196px;
  padding: 0 2.15rem;
  border-radius: 999px;
  background: #9474a4;
  color: #fff;
  font-weight: 700;
  letter-spacing: 0.01em;
  text-decoration: none;
  border: 1.5px solid #9474a4;
  box-shadow: 0 10px 24px rgba(89, 58, 104, 0.28);
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.hero-button:hover {
  background: #836592;
  transform: translateY(-2px);
  box-shadow: 0 14px 30px rgba(89, 58, 104, 0.28);
}

.cta {
  margin-top: 1rem;
  position: relative;
  background: #46a27e;
  padding: 8rem 0;
  overflow: hidden;
}

.cta-top-wave,
.cta-bottom-wave {
  position: absolute;
  left: 0;
  right: 0;
  height: 84px;
  background: #fff;
}

.cta-top-wave {
  top: 0;
  clip-path: polygon(0 0, 100% 0, 100% 12%, 48% 100%, 0 42%);
}

.cta-bottom-wave {
  bottom: 0;
  clip-path: polygon(0 78%, 52% 22%, 100% 90%, 100% 100%, 0 100%);
}

.cta-inner {
  position: relative;
  z-index: 2;
  text-align: center;
  color: #fff;
}

.cta-inner h2 {
  margin: 0 0 2rem;
  font-size: clamp(2rem, 4.5vw, 3rem);
  line-height: 1.2;
}

@media (max-width: 1024px) {
  .feature-layout,
  .reverse {
    grid-template-columns: 1fr;
  }

  .feature-illustration {
    height: 320px;
  }
}

@media (max-width: 768px) {
  .cta {
    padding: 7rem 0;
  }
}

.community-section {
  padding-top: 4rem;
  padding-bottom: 4rem;
}

.community-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-top: 2rem;
  max-width: 900px;
  margin-left: auto;
  margin-right: auto;
}

.community-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  padding: 28px 16px 22px;
  border-radius: 18px;
  border: 1px solid #e8ecef;
  background: linear-gradient(180deg, #ffffff, #fbfdfb);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.04);
  text-decoration: none;
  color: inherit;
  transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
}

.community-card:hover {
  transform: translateY(-4px);
  border-color: #b8ddd0;
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.08);
}

.community-card-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 14px;
  margin-bottom: 4px;
}

.community-card-icon svg {
  width: 24px;
  height: 24px;
}

.icon-nominate { background: #f3fbf7; color: #33a474; }
.icon-bug { background: #fef5f5; color: #e26666; }
.icon-announce { background: #fef9f0; color: #e4ae3a; }
.icon-share { background: #f3f0f8; color: #88619a; }

.community-card-title {
  margin: 0;
  font-size: 16px;
  font-weight: 700;
  color: #2f3a45;
}

.community-card-desc {
  margin: 0;
  font-size: 13px;
  line-height: 1.5;
  color: #6c7780;
  text-align: center;
}

@media (max-width: 768px) {
  .community-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 14px;
  }

  .community-card {
    padding: 20px 12px 18px;
  }
}

@media (max-width: 480px) {
  .community-grid {
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }

  .community-card-title {
    font-size: 14px;
  }

  .community-card-desc {
    font-size: 12px;
  }
}
</style>
