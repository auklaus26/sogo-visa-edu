<script setup>
import { Reading, Suitcase, TrendCharts } from '@element-plus/icons-vue';

const services = [
  {
    title: 'Study Planning & Applications',
    description:
      'Senior consultants build personalized university roadmaps including program selection, statement coaching, and scholarship preparation.',
    tags: ['Course Matching', 'GTE Coaching', 'Application Editing'],
    icon: Reading,
  },
  {
    title: 'Visa & Migration Strategies',
    description:
      'Registered migration agents craft visa strategies, verify documentation, and manage the full EOI submission timeline.',
    tags: ['Visa Lodgement', 'Skills Assessment', 'Family Sponsorship'],
    icon: Suitcase,
  },
  {
    title: 'Career Launch & Employment Support',
    description:
      'We align with the Australian occupation lists to connect you with internships, job offers, and professional accreditation.',
    tags: ['Skills Assessment', 'Employer Sponsorship', 'Career Coaching'],
    icon: TrendCharts,
  },
];
</script>

<template>
  <section class="section" id="services">
    <div class="section-header">
      <h2>Core Services</h2>
      <p>Result-driven solutions covering admissions, visas, and settlement in Australia.</p>
    </div>
    <el-row :gutter="24">
      <el-col v-for="service in services" :key="service.title" :lg="8" :md="12" :sm="24">
        <el-card shadow="hover" class="service-card">
          <div class="service-icon">
            <el-icon :size="28">
              <component :is="service.icon" />
            </el-icon>
          </div>
          <h3>{{ service.title }}</h3>
          <p>{{ service.description }}</p>
          <el-divider />
          <el-space wrap>
            <el-tag
              v-for="tag in service.tags"
              :key="tag"
              type="info"
              effect="light"
            >
              {{ tag }}
            </el-tag>
          </el-space>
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

.service-card {
  min-height: 240px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 24px;
}

.service-card p {
  color: #4c5a6a;
  flex: 1;
  margin: 0;
}

.service-icon {
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 14px;
  background: rgba(64, 158, 255, 0.12);
  color: #409eff;
  margin-bottom: 16px;
}

@media (max-width: 1024px) {
  .section {
    gap: 20px;
  }
}

@media (max-width: 768px) {
  .section-header {
    text-align: center;
  }

  .service-card {
    min-height: auto;
    padding: 20px;
  }

  .service-card h3 {
    font-size: 1.1rem;
  }

  .service-card p {
    font-size: 0.95rem;
  }
}

@media (max-width: 600px) {
  .section {
    gap: 20px;
  }

  .section-header p {
    font-size: 0.95rem;
  }

  .service-icon {
    margin-bottom: 12px;
  }

  :deep(.service-card .el-space) {
    width: 100%;
  }
}
</style>
