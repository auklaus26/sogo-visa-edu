<script setup>
import { ref } from 'vue';

const activeFaq = ref('0');

const faqs = [
  {
    question: 'How far in advance should I prepare for Australian university applications?',
    answer: 'Begin 12-18 months ahead to secure language scores, portfolios, financial documentation, and preferred intake dates.',
  },
  {
    question: 'What are the best ways to increase migration points?',
    answer: 'Optimise your occupation choice, improve language scores, pursue state nomination, and obtain NAATI or Professional Year points.',
  },
  {
    question: 'Is it difficult to find a job after graduation?',
    answer: 'Early planning, internships, and professional certifications significantly improve employability. We provide employer introductions and workplace coaching.',
  },
];

const insights = [
  {
    title: '2025 Skilled Occupation List Highlights',
    date: '2025-09-10',
    summary: 'IT, engineering, and healthcare roles remain in demand, with extra state nomination places for regional areas.',
  },
  {
    title: 'Post-Study 485 Visa Extension Update',
    date: '2025-08-28',
    summary: 'Priority graduates can now secure up to four years of work rights to accumulate local experience.',
  },
  {
    title: 'Australia Expands Education Partnerships',
    date: '2025-08-12',
    summary: 'Government confirms additional higher education places, creating more opportunities for international students.',
  },
];
</script>

<template>
  <section class="section" id="resources">
    <div class="section-header">
      <h2>Guides & Insights</h2>
      <p>Stay ahead of the latest education and migration trends to capitalise on every opportunity window.</p>
    </div>
    <el-row :gutter="24">
      <el-col :md="12" :sm="24">
        <el-card class="faq-card" shadow="never">
          <h3>Frequently Asked Questions</h3>
          <el-collapse v-model="activeFaq" accordion>
            <el-collapse-item
              v-for="(faq, index) in faqs"
              :key="faq.question"
              :title="faq.question"
              :name="String(index)"
            >
              <p>{{ faq.answer }}</p>
            </el-collapse-item>
          </el-collapse>
        </el-card>
      </el-col>
      <el-col :md="12" :sm="24">
        <el-card class="insight-card" shadow="never">
          <h3>Weekly Insights</h3>
          <ul>
            <li v-for="insight in insights" :key="insight.title">
              <div class="insight-header">
                <strong>{{ insight.title }}</strong>
                <span>{{ insight.date }}</span>
              </div>
              <p>{{ insight.summary }}</p>
            </li>
          </ul>
        </el-card>
      </el-col>
    </el-row>
  </section>
</template>

<style scoped>
.section {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.section-header h2 {
  font-size: 1.75rem;
  color: #1f2d3d;
  margin-bottom: 8px;
}

.section-header p {
  color: #5c6c7c;
  margin: 0;
}

.faq-card,
.insight-card {
  height: 100%;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.faq-card ul,
.insight-card ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.insight-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
  color: #1f2d3d;
  gap: 12px;
}

@media (max-width: 768px) {
  .section-header {
    text-align: center;
  }

  .faq-card,
  .insight-card {
    gap: 12px;
  }

  .insight-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .insight-card ul {
    gap: 12px;
  }
}

@media (max-width: 480px) {
  .section-header h2 {
    font-size: 1.5rem;
  }

  .section-header p {
    font-size: 0.95rem;
  }
}
</style>
