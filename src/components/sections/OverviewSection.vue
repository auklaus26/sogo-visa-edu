<script setup>
import { ref } from 'vue';
import { Search, ArrowRight, ArrowUp, ArrowDown } from '@element-plus/icons-vue';

const { navigate } = defineProps({
  navigate: {
    type: Function,
    required: true,
  },
});

const headerSearch = ref('');

const heroHighlights = [
  {
    label: 'Update',
    title: 'State nomination reset FY25',
    description: 'NSW and VIC reopened 190 general streams with monthly invitation caps and regional bonuses.',
  },
  {
    label: 'Insight',
    title: 'Engineering EOI cut-offs',
    description: 'April 2025 invitations favoured 85-90 point mechanical and software engineers across 189 & 190.',
  },
  {
    label: 'Checklist',
    title: 'Post-study to PR path',
    description: 'Structure your 485, 491 and 191 transition with critical dates for skills assessments and work evidence.',
  },
];

const statsCards = [
  {
    title: '189 invitations',
    subtitle: 'April 2025 round',
    value: '3,410',
    trend: '+12% vs Mar',
    direction: 'up',
  },
  {
    title: '491 regional quota',
    subtitle: 'FY25 remaining',
    value: '1,275',
    trend: 'Updated weekly',
    direction: 'neutral',
  },
  {
    title: 'PR decision window',
    subtitle: 'Median timeline',
    value: '8-11 months',
    trend: 'Based on 152 cases',
    direction: 'neutral',
  },
  {
    title: 'Student to PR success',
    subtitle: 'Clients 2024-25',
    value: '84%',
    trend: '+6 pts YoY',
    direction: 'up',
  },
];
</script>

<template>
  <section id="overview" class="sv-section sv-hero-section">
    <div class="sv-hero">
      <div class="sv-hero__main">
        <p class="sv-hero__eyebrow">Australian migration intelligence</p>
        <h1>Design your migration journey with live data, tools and coaching.</h1>
        <p class="sv-hero__description">
          Explore pathways, track invitation trends and plan every milestone from student visas through to permanent residency with SIMON Migration &amp; Education.
        </p>
        <div class="sv-hero__search">
          <el-input
            v-model="headerSearch"
            size="large"
            class="sv-hero__input"
            placeholder="Search an occupation, state, or visa subclass"
            :prefix-icon="Search"
            clearable
          />
          <el-button type="primary" size="large" class="sv-hero__button">
            Search occupations
          </el-button>
        </div>
        <div class="sv-hero__quick-links">
          <button class="sv-pill" type="button" @click="navigate('tools')">
            Points calculator
          </button>
          <button class="sv-pill" type="button" @click="navigate('pathways')">
            Visa comparison
          </button>
          <button class="sv-pill" type="button" @click="navigate('community')">
            Community forum
          </button>
        </div>
        <p class="sv-hero__note">Trusted by 820+ graduates, families and professionals pursuing Australian visas.</p>
      </div>
      <div class="sv-hero__side">
        <div
          v-for="highlight in heroHighlights"
          :key="highlight.title"
          class="sv-highlight-card"
        >
          <span class="sv-highlight-card__label">{{ highlight.label }}</span>
          <h3>{{ highlight.title }}</h3>
          <p>{{ highlight.description }}</p>
          <el-button type="primary" text class="sv-highlight-card__action" @click="navigate('insights')">
            Learn more
            <el-icon><ArrowRight /></el-icon>
          </el-button>
        </div>
      </div>
    </div>

    <div class="sv-stats">
      <div
        v-for="stat in statsCards"
        :key="stat.title"
        class="sv-stat-card"
      >
        <div class="sv-stat-card__value">{{ stat.value }}</div>
        <div class="sv-stat-card__title">{{ stat.title }}</div>
        <div class="sv-stat-card__subtitle">
          {{ stat.subtitle }}
        </div>
        <div class="sv-stat-card__trend" :class="`is-${stat.direction}`">
          <el-icon v-if="stat.direction === 'up'" class="sv-stat-card__trend-icon">
            <ArrowUp />
          </el-icon>
          <el-icon v-else-if="stat.direction === 'down'" class="sv-stat-card__trend-icon">
            <ArrowDown />
          </el-icon>
          <span>{{ stat.trend }}</span>
        </div>
      </div>
    </div>
  </section>
</template>
