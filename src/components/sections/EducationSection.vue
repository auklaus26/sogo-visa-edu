<script setup>
import { ArrowRight } from '@element-plus/icons-vue';

const { navigate } = defineProps({
  navigate: {
    type: Function,
    required: true,
  },
});

const educationSupport = [
  {
    title: 'School & university matching',
    summary:
      'We work with many schools and universities in Australia to help you shortlist programs that align with your goals.',
    highlights: ['Undergraduate, postgraduate, and VET pathways', 'Metro and regional campus options', 'Entry pathways for academic and English requirements'],
  },
  {
    title: 'Course planning for visa outcomes',
    summary:
      'Map study choices to graduate visas, regional incentives, and long-term migration plans.',
    highlights: ['Course-to-occupation alignment guidance', 'Graduate visa timeline planning', 'State nomination readiness checks'],
  },
  {
    title: 'Applications & enrolment support',
    summary:
      'We coordinate admissions steps and keep you on track with key documents and deadlines.',
    highlights: ['Offer and acceptance management', 'GTE and document preparation', 'Orientation and arrival planning'],
  },
];

const partnerNetwork = [
  'Group of Eight and research-led universities',
  'Regional universities with graduate incentives',
  'TAFE and industry-aligned vocational providers',
  'Private colleges with flexible intakes',
];
</script>

<template>
  <section id="education" class="sv-section">
    <div class="sv-section__header">
      <h2>Education in Australia</h2>
      <p>Find the right course and campus with local expertise and trusted institution partners.</p>
    </div>
    <div class="sv-education">
      <div class="sv-education__main">
        <div class="sv-card-grid">
          <article
            v-for="item in educationSupport"
            :key="item.title"
            class="sv-card"
          >
            <span class="sv-card__tag">Education</span>
            <h3>{{ item.title }}</h3>
            <p class="sv-card__summary">{{ item.summary }}</p>
            <ul class="sv-card__list">
              <li v-for="point in item.highlights" :key="point">{{ point }}</li>
            </ul>
          </article>
        </div>
      </div>
      <aside class="sv-education__aside">
        <div class="sv-education__callout">
          <h3>Our partner network</h3>
          <p>We collaborate with a wide range of Australian institutions so you can choose the best-fit education plan.</p>
          <ul>
            <li v-for="partner in partnerNetwork" :key="partner">{{ partner }}</li>
          </ul>
          <el-button type="primary" class="sv-education__cta" @click="navigate('contact')">
            Talk to our education team
            <el-icon><ArrowRight /></el-icon>
          </el-button>
        </div>
      </aside>
    </div>
  </section>
</template>
