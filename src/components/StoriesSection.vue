<script setup>
const successStories = [
  {
    name: 'Alex Chen',
    location: 'Melbourne - Master of Information Systems',
    quote: 'From first application to a 189 PR grant in just 22 months. Study and migration goals achieved together.',
    highlights: ['485 to PR', 'IELTS 7 each band', 'ICT Skills Assessment'],
  },
  {
    name: 'Liu Family',
    location: 'Sydney - Nursing Professionals',
    quote: 'Regional employer sponsorship delivered a 186 visa and PR for the whole family on the first try.',
    highlights: ['Employer Sponsored', 'Regional Bonus Points', 'Family Migration'],
  },
  {
    name: 'Eric Wang',
    location: 'Brisbane - Civil Engineer',
    quote: 'Skills assessment cleared quickly; received 190 invitation and PR issued within 90 days.',
    highlights: ['Engineers Australia', 'State Nomination', 'Fast Approval'],
  },
];
</script>

<template>
  <section class="section" id="stories">
    <div class="section-header">
      <h2>Success Stories</h2>
      <p>Real clients, real outcomes from first offer letters to permanent residency grants.</p>
    </div>
    <el-carousel height="220px" type="card" :autoplay="false">
      <el-carousel-item v-for="story in successStories" :key="story.name">
        <el-card shadow="hover" class="story-card">
          <div class="story-header">
            <strong>{{ story.name }}</strong>
            <span>{{ story.location }}</span>
          </div>
          <p class="story-quote">"{{ story.quote }}"</p>
          <el-space wrap>
            <el-tag
              v-for="highlight in story.highlights"
              :key="highlight"
              type="primary"
              effect="plain"
            >
              {{ highlight }}
            </el-tag>
          </el-space>
        </el-card>
      </el-carousel-item>
    </el-carousel>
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

.story-card {
  height: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.story-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
  color: #1f2d3d;
  gap: 12px;
}

.story-quote {
  font-style: italic;
  color: #4c5a6a;
  margin: 0;
}

@media (max-width: 768px) {
  .section-header {
    text-align: center;
  }

  :deep(.el-carousel__container) {
    height: auto !important;
  }

  :deep(.el-carousel__item) {
    height: auto;
    padding: 12px 0;
  }

  .story-card {
    gap: 10px;
  }

  .story-quote {
    font-size: 0.95rem;
  }
}

@media (max-width: 480px) {
  .story-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
  }

  .section-header h2 {
    font-size: 1.5rem;
  }
}
</style>
