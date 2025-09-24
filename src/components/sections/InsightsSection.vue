<script setup>
defineProps({
  navigate: {
    type: Function,
    default: undefined,
  },
});
const insightArticles = [
  {
    title: 'How to align state nomination criteria with your post-study work history',
    summary: 'Break down commitment statements, settlement evidence and employer references that differentiate successful 190 nominations.',
    readTime: '7 min read',
    category: 'Strategy',
  },
  {
    title: '2025 occupation ceilings decoded',
    summary: 'We unpack SkillSelect ceilings, occupational groupings and what the July refresh means for common STEM roles.',
    readTime: '9 min read',
    category: 'Data update',
  },
  {
    title: 'EOI writing: what case officers really look for',
    summary: 'Insights from recently granted cases on the evidence bundles, narration style and supporting documents that stand out.',
    readTime: '6 min read',
    category: 'Case study',
  },
];
</script>

<template>
  <section id="insights" class="sv-section">
    <div class="sv-section__header">
      <h2>Latest insights &amp; guides</h2>
      <p>Deep dives written by registered migration agents and education strategists.</p>
    </div>
    <div class="sv-insights">
      <div class="sv-insights__list">
        <article
          v-for="article in insightArticles"
          :key="article.title"
          class="sv-insight-card"
        >
          <span class="sv-insight-card__category">{{ article.category }}</span>
          <h3>{{ article.title }}</h3>
          <p>{{ article.summary }}</p>
          <div class="sv-insight-card__meta">
            {{ article.readTime }}
          </div>
        </article>
      </div>
      <aside class="sv-insights__cta">
        <h3>Download the 2025 Migration Playbook</h3>
        <p>Step-by-step frameworks to move from student visas to permanent residency with minimal downtime.</p>
        <el-button type="primary" size="large" class="sv-insights__cta-button">
          Get the playbook
        </el-button>
        <ul>
          <li>Invitation data visualisations</li>
          <li>Evidence checklists by occupation</li>
          <li>State nomination comparison charts</li>
        </ul>
      </aside>
    </div>
  </section>
</template>
