<script setup>
defineProps({
  navigate: {
    type: Function,
    default: undefined,
  },
});
const supportChannels = [
  {
    title: '1:1 strategy consult',
    description: 'Map your best-fit visa, study or work route with our registered migration agents.',
  },
  {
    title: 'Document readiness review',
    description: 'Pre-lodge review covering skills assessments, English, partner docs and compliance.',
  },
  {
    title: 'Study pathway advisory',
    description: 'Align courses, locations and scholarships with long-term residency goals.',
  },
];
</script>

<template>
  <section id="contact" class="sv-section sv-section--highlight">
    <div class="sv-contact">
      <div class="sv-contact__intro">
        <h2>Let's chart your next visa move</h2>
        <p>Bring your current visa, work history and study goals. We'll map the quickest compliant route to permanent residency.</p>
        <ul>
          <li>Personalised pathway matrix within 48 hours</li>
          <li>Partner, family and regional considerations covered</li>
          <li>Clear action plan with milestone reminders</li>
        </ul>
        <div class="sv-contact__actions">
          <el-button type="primary" size="large">Book a strategy consult</el-button>
          <el-button size="large" plain>Chat with an advisor</el-button>
        </div>
      </div>
      <div class="sv-contact__support">
        <h3>How we support you</h3>
        <div
          v-for="channel in supportChannels"
          :key="channel.title"
          class="sv-support-card"
        >
          <h4>{{ channel.title }}</h4>
          <p>{{ channel.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>
