<script setup>
import { ArrowRight } from '@element-plus/icons-vue';

const { navigate } = defineProps({
  navigate: {
    type: Function,
    required: true,
  },
});

const visaPathways = [
  {
    title: 'Skilled Independent 189',
    summary: 'High scoring STEM, health and teaching occupations remain competitive with 85+ point EOIs.',
    highlights: [
      'Occupation ceilings refreshed in July 2025',
      'Median invite currently 80-85 points',
      '3-6 month decision timeframe once lodged',
    ],
    actionLabel: 'Review occupation ceilings',
  },
  {
    title: 'State Nominated 190',
    summary: 'State programs prioritise onshore graduates with targeted work history and commitment statements.',
    highlights: [
      'NSW and VIC open with rolling monthly selection',
      'Extra five points boosts STEM graduates to 90+',
      'Critical to maintain compliant settlement plans',
    ],
    actionLabel: 'Compare state requirements',
  },
  {
    title: 'Regional Provisional 491',
    summary: 'Regional employers and study pathways offer flexible options for families and mid-career applicants.',
    highlights: [
      'Regional sponsorship lists updated quarterly',
      'Combine 491 to 191 for permanent residency',
      'Document provisional income requirement early',
    ],
    actionLabel: 'Plan a regional strategy',
  },
];
</script>

<template>
  <section id="pathways" class="sv-section">
    <div class="sv-section__header">
      <h2>Visa pathways at a glance</h2>
      <p>We monitor invitations, quotas and policy changes across key subclasses every week.</p>
    </div>
    <div class="sv-card-grid">
      <article
        v-for="path in visaPathways"
        :key="path.title"
        class="sv-card"
      >
        <span class="sv-card__tag">Pathway</span>
        <h3>{{ path.title }}</h3>
        <p class="sv-card__summary">{{ path.summary }}</p>
        <ul class="sv-card__list">
          <li v-for="item in path.highlights" :key="item">{{ item }}</li>
        </ul>
        <el-button type="primary" text class="sv-card__action" @click="navigate('insights')">
          {{ path.actionLabel }}
          <el-icon><ArrowRight /></el-icon>
        </el-button>
      </article>
    </div>
  </section>
</template>
