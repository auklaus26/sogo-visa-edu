<script setup>
defineProps({
  navigate: {
    type: Function,
    default: undefined,
  },
});
const communityPulse = [
  {
    author: 'Ananya - UX Designer',
    topic: '491 to 191 timeline',
    summary: 'Shared how regional work evidence was compiled and what the 191 grant email included.',
    timeframe: 'Posted 3 hours ago',
  },
  {
    author: 'Miguel - Civil Engineer',
    topic: 'Points bumped from 80 to 90',
    summary: 'Explained how professional year + NAATI CLI added 10 points to secure 189 selection.',
    timeframe: 'Yesterday',
  },
  {
    author: 'Grace - Registered Nurse',
    topic: 'VIC 190 commitment tips',
    summary: 'Outlined the settlement plan and regional hospital contract that satisfied VIC nomination.',
    timeframe: '2 days ago',
  },
];

const upcomingEvents = [
  {
    title: 'Live Q&A - Engineering graduates',
    date: '27 Sep 2025',
    detail: 'Online | 60 minutes',
  },
  {
    title: 'Regional employer networking clinic',
    date: '9 Oct 2025',
    detail: 'Melbourne CBD | In-person',
  },
];
</script>

<template>
  <section id="community" class="sv-section">
    <div class="sv-section__header">
      <h2>Community pulse</h2>
      <p>What our community of graduates and professionals are sharing this week.</p>
    </div>
    <div class="sv-community">
      <div class="sv-community__feed">
        <article
          v-for="post in communityPulse"
          :key="post.topic"
          class="sv-community-card"
        >
          <span class="sv-community-card__author">{{ post.author }}</span>
          <h3>{{ post.topic }}</h3>
          <p>{{ post.summary }}</p>
          <span class="sv-community-card__time">{{ post.timeframe }}</span>
        </article>
      </div>
      <aside class="sv-community__side">
        <div class="sv-community__events">
          <h3>Upcoming sessions</h3>
          <div
            v-for="event in upcomingEvents"
            :key="event.title"
            class="sv-event-card"
          >
            <span class="sv-event-card__date">{{ event.date }}</span>
            <h4>{{ event.title }}</h4>
            <p>{{ event.detail }}</p>
          </div>
        </div>
        <div class="sv-community__cta">
          <h3>Stay in the loop</h3>
          <p>Subscribe for weekly invitation data, policy watch and strategy prompts.</p>
          <el-button type="primary" class="sv-community__cta-button">
            Join the newsletter
          </el-button>
        </div>
      </aside>
    </div>
  </section>
</template>
