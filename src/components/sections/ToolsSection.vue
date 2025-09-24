<script setup>
import { ArrowRight } from '@element-plus/icons-vue';

const props = defineProps({
  navigate: {
    type: Function,
    default: undefined,
  },
  onToolAction: {
    type: Function,
    default: undefined,
  },
});

const planningTools = [
  {
    title: 'Points scenario planner',
    description: 'Model your EOI score across 189, 190 and 491 with live state incentives and age milestones.',
    meta: 'Updated with April 2025 figures',
    actionLabel: 'Open calculator',
    action: 'calculator',
  },
  {
    title: 'Skills assessment tracker',
    description: 'Track assessment bodies, lead times and documentation for engineering, ICT, teaching and health.',
    meta: '7 new templates added this month',
    actionLabel: 'View templates',
    action: 'templates',
  },
  {
    title: 'State nomination readiness',
    description: 'Prioritise states with the strongest demand for your occupation and plan commitment evidence.',
    meta: 'Strategy worksheets included',
    actionLabel: 'Compare states',
    action: 'states',
  },
  {
    title: 'EOI review checklist',
    description: 'Prevent common rejections with document checklists, timeline guidance and sample submissions.',
    meta: 'Used by 820+ applicants',
    actionLabel: 'Download checklist',
    action: 'checklist',
  },
  {
    title: 'Migration risk radar',
    description: 'Monitor policy changes, occupation ceilings and processing trends tailored to your visa goals.',
    meta: 'Live data feed integration',
    actionLabel: 'Set alerts',
    action: 'alerts',
  },
  {
    title: 'Partner visa roadmap',
    description: 'Align your partner, family and regional plans with long-term residency outcomes.',
    meta: 'Updated for 2025 requirements',
    actionLabel: 'Build roadmap',
    action: 'roadmap',
  },
];

const handleToolClick = (tool) => {
  if (props.onToolAction) {
    props.onToolAction(tool);
  }
};
</script>

<template>
  <section id="tools" class="sv-section">
    <div class="sv-section__header">
      <h2>Planning tools &amp; calculators</h2>
      <p>Model your score, timeline and documentation with guided templates.</p>
    </div>
    <div class="sv-card-grid sv-card-grid--tools">
      <article
        v-for="tool in planningTools"
        :key="tool.title"
        class="sv-card sv-card--tool"
      >
        <h3>{{ tool.title }}</h3>
        <p class="sv-card__summary">{{ tool.description }}</p>
        <span class="sv-card__meta">{{ tool.meta }}</span>
        <el-button type="primary" text class="sv-card__action" @click="handleToolClick(tool)">
          {{ tool.actionLabel }}
          <el-icon><ArrowRight /></el-icon>
        </el-button>
      </article>
    </div>
  </section>
</template>
