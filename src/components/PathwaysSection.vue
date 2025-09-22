<script setup>
const pathways = [
  {
    title: "Master's Study + 485 Visa + Skilled Independent PR",
    duration: '3-5 year plan',
    steps: [
      {
        title: 'Stage 1: University Offers',
        description: 'Target shortage occupations to ensure your course delivers migration points and professional outcomes.',
      },
      {
        title: 'Stage 2: Graduate 485 Visa',
        description: 'Secure a post-study work visa and gain local, full-time experience in your nominated occupation.',
      },
      {
        title: 'Stage 3: Skills Assessment',
        description: 'Complete professional accreditation, NAATI, or language upgrades to raise your EOI score.',
      },
      {
        title: 'Stage 4: 189/190 Invitation',
        description: 'Submit the EOI, monitor invitations, and finalise PR visa approval.',
      },
    ],
  },
  {
    title: 'Nursing & IT Fast-Track Pathway',
    duration: '2-3 year plan',
    steps: [
      {
        title: 'Stage 1: Bridge Programs',
        description: 'Complete the local coursework and placement requirements to meet licensing standards.',
      },
      {
        title: 'Stage 2: Employer Sponsorship',
        description: 'Match with healthcare or tech employers offering temporary or permanent sponsorship.',
      },
      {
        title: 'Stage 3: PR Conversion',
        description: 'Leverage state nomination to transition into PR or skilled regional visas.',
      },
    ],
  },
];
</script>

<template>
  <section class="section" id="pathways">
    <div class="section-header">
      <h2>Popular Migration Pathways</h2>
      <p>Blend visa rules and state nomination policies to design the best route for your background.</p>
    </div>
    <el-row :gutter="24">
      <el-col v-for="path in pathways" :key="path.title" :lg="12" :md="24">
        <el-card shadow="never" class="pathway-card">
          <div class="pathway-header">
            <h3>{{ path.title }}</h3>
            <el-tag type="success" effect="dark">{{ path.duration }}</el-tag>
          </div>
          <el-steps direction="vertical" :active="path.steps.length">
            <el-step
              v-for="step in path.steps"
              :key="step.title"
              :title="step.title"
              :description="step.description"
            />
          </el-steps>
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

.pathway-card {
  min-height: 280px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 24px;
}

.pathway-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 4px;
}

:deep(.pathway-card .el-steps) {
  margin-top: 8px;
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

  .pathway-card {
    min-height: auto;
    padding: 20px;
  }

  .pathway-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
}

@media (max-width: 600px) {
  :deep(.pathway-card .el-step__title) {
    font-size: 0.95rem;
  }

  :deep(.pathway-card .el-step__description) {
    font-size: 0.85rem;
  }
}
</style>
