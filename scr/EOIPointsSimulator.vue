<template>
  <div class="eoi-simulator">
    <h1>Australian Skilled Migration EOI Points Calculator</h1>

    <div class="layout">
      <form class="form" @submit.prevent>
        <section>
          <h2>Core Points</h2>
          <label>
            Age
            <select v-model="state.age">
              <option value="">Select</option>
              <option v-for="option in ageOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>

          <label>
            English Proficiency
            <select v-model="state.english">
              <option value="">Select</option>
              <option v-for="option in englishOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>

          <label>
            Overseas Skilled Employment (last 10 years)
            <select v-model="state.overseasExp">
              <option value="">Select</option>
              <option v-for="option in overseasExperienceOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>

          <label>
            Australian Skilled Employment (last 10 years)
            <select v-model="state.australianExp">
              <option value="">Select</option>
              <option v-for="option in australianExperienceOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>

          <label>
            Highest Qualification
            <select v-model="state.education">
              <option value="">Select</option>
              <option v-for="option in educationOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>
        </section>

        <section>
          <h2>Additional Points</h2>
          <label class="checkbox">
            <input type="checkbox" v-model="state.australianStudy" />
            Australian study requirement completed (+5)
          </label>
          <label class="checkbox">
            <input type="checkbox" v-model="state.specialistEducation" />
            Specialist STEM postgraduate qualification (+10)
          </label>
          <label class="checkbox">
            <input type="checkbox" v-model="state.professionalYear" />
            Professional Year in Australia (+5)
          </label>
          <label class="checkbox">
            <input type="checkbox" v-model="state.communityLanguage" />
            NAATI CCL accreditation (+5)
          </label>
          <label class="checkbox">
            <input type="checkbox" v-model="state.regionalStudy" />
            Study or live in regional Australia (+5)
          </label>
        </section>

        <section>
          <h2>Partner & Nomination</h2>
          <label>
            Partner Status
            <select v-model="state.partner">
              <option value="">Select</option>
              <option v-for="option in partnerOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>
          <label>
            Nomination / Sponsorship
            <select v-model="state.nomination">
              <option value="">Select</option>
              <option v-for="option in nominationOptions" :key="option.value" :value="option.value">
                {{ option.label }}
              </option>
            </select>
          </label>
        </section>
      </form>

      <aside class="summary">
        <h2>Total Points: {{ totalScore }}</h2>
        <ul>
          <li v-for="item in breakdown" :key="item.label">
            {{ item.label }}: {{ item.points }} pts
          </li>
        </ul>
        <p class="tip">Hint: This tool is for reference only. Final assessment is made by the Department of Home Affairs.</p>
      </aside>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed } from 'vue';

const ageOptions = [
  { label: '18-24 years (25 pts)', value: '18-24', points: 25 },
  { label: '25-32 years (30 pts)', value: '25-32', points: 30 },
  { label: '33-39 years (25 pts)', value: '33-39', points: 25 },
  { label: '40-44 years (15 pts)', value: '40-44', points: 15 },
  { label: '45+ years (0 pts)', value: '45+', points: 0 }
];

const englishOptions = [
  { label: 'Competent English (0 pts)', value: 'competent', points: 0 },
  { label: 'Proficient English (10 pts)', value: 'proficient', points: 10 },
  { label: 'Superior English (20 pts)', value: 'superior', points: 20 }
];

const overseasExperienceOptions = [
  { label: 'Less than 3 years (0 pts)', value: 'lt3', points: 0 },
  { label: '3-4 years (5 pts)', value: '3-4', points: 5 },
  { label: '5-7 years (10 pts)', value: '5-7', points: 10 },
  { label: '8+ years (15 pts)', value: '8+', points: 15 }
];

const australianExperienceOptions = [
  { label: 'Less than 1 year (0 pts)', value: 'lt1', points: 0 },
  { label: '1-2 years (5 pts)', value: '1-2', points: 5 },
  { label: '3-4 years (10 pts)', value: '3-4', points: 10 },
  { label: '5-7 years (15 pts)', value: '5-7', points: 15 },
  { label: '8+ years (20 pts)', value: '8+', points: 20 }
];

const educationOptions = [
  { label: 'Doctorate (20 pts)', value: 'phd', points: 20 },
  { label: 'Bachelor or Master degree (15 pts)', value: 'bachelor', points: 15 },
  { label: 'Australian diploma or trade qualification (10 pts)', value: 'diploma', points: 10 },
  { label: 'Recognised qualification by assessing authority (10 pts)', value: 'assessed', points: 10 },
  { label: 'Other / None (0 pts)', value: 'none', points: 0 }
];

const partnerOptions = [
  { label: 'Single or partner is Australian citizen/PR (10 pts)', value: 'single', points: 10 },
  { label: 'Partner meets skilled requirements (10 pts)', value: 'skilledPartner', points: 10 },
  { label: 'Partner has competent English only (5 pts)', value: 'englishPartner', points: 5 },
  { label: 'No partner points (0 pts)', value: 'none', points: 0 }
];

const nominationOptions = [
  { label: 'No nomination/sponsorship (0 pts)', value: 'none', points: 0 },
  { label: 'State nomination - subclass 190 (5 pts)', value: '190', points: 5 },
  { label: 'Regional or family sponsorship - subclass 491 (15 pts)', value: '491', points: 15 }
];

const state = reactive({
  age: '',
  english: '',
  overseasExp: '',
  australianExp: '',
  education: '',
  australianStudy: false,
  specialistEducation: false,
  professionalYear: false,
  communityLanguage: false,
  regionalStudy: false,
  partner: '',
  nomination: ''
});

const pointsFromValue = (options, value) => {
  const match = options.find((option) => option.value === value);
  return match ? match.points : 0;
};

const totalScore = computed(() => {
  let total = 0;
  total += pointsFromValue(ageOptions, state.age);
  total += pointsFromValue(englishOptions, state.english);
  total += pointsFromValue(overseasExperienceOptions, state.overseasExp);
  total += pointsFromValue(australianExperienceOptions, state.australianExp);
  total += pointsFromValue(educationOptions, state.education);
  total += state.australianStudy ? 5 : 0;
  total += state.specialistEducation ? 10 : 0;
  total += state.professionalYear ? 5 : 0;
  total += state.communityLanguage ? 5 : 0;
  total += state.regionalStudy ? 5 : 0;
  total += pointsFromValue(partnerOptions, state.partner);
  total += pointsFromValue(nominationOptions, state.nomination);
  return total;
});

const breakdown = computed(() => {
  const details = [
    { label: 'Age', points: pointsFromValue(ageOptions, state.age) },
    { label: 'English proficiency', points: pointsFromValue(englishOptions, state.english) },
    { label: 'Overseas skilled employment', points: pointsFromValue(overseasExperienceOptions, state.overseasExp) },
    { label: 'Australian skilled employment', points: pointsFromValue(australianExperienceOptions, state.australianExp) },
    { label: 'Qualification', points: pointsFromValue(educationOptions, state.education) },
    { label: 'Australian study requirement', points: state.australianStudy ? 5 : 0 },
    { label: 'Specialist STEM qualification', points: state.specialistEducation ? 10 : 0 },
    { label: 'Professional Year', points: state.professionalYear ? 5 : 0 },
    { label: 'NAATI CCL', points: state.communityLanguage ? 5 : 0 },
    { label: 'Regional study or residence', points: state.regionalStudy ? 5 : 0 },
    { label: 'Partner points', points: pointsFromValue(partnerOptions, state.partner) },
    { label: 'Nomination / sponsorship', points: pointsFromValue(nominationOptions, state.nomination) }
  ];

  return details.filter((item) => item.points > 0);
});
</script>

<style scoped>
.eoi-simulator {
  max-width: 960px;
  margin: 0 auto;
  padding: 24px;
  background-color: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 24px rgba(15, 23, 42, 0.08);
}

.eoi-simulator h1 {
  margin-bottom: 24px;
  font-size: 28px;
  font-weight: 600;
  text-align: center;
}

.layout {
  display: flex;
  gap: 32px;
}

.form {
  flex: 2;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

section {
  padding: 16px;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  display: grid;
  gap: 16px;
}

section h2 {
  font-size: 18px;
  font-weight: 600;
  margin: 0;
}

label {
  display: flex;
  flex-direction: column;
  font-size: 14px;
  gap: 6px;
}

select {
  height: 36px;
  padding: 0 12px;
  border-radius: 6px;
  border: 1px solid #cbd5f5;
  background-color: #f8fafc;
  font-size: 14px;
}

.checkbox {
  flex-direction: row;
  align-items: center;
  gap: 10px;
}

.checkbox input {
  width: 16px;
  height: 16px;
}

.summary {
  flex: 1;
  padding: 16px;
  border: 1px solid #6366f1;
  border-radius: 12px;
  background: linear-gradient(180deg, rgba(79, 70, 229, 0.1), rgba(79, 70, 229, 0.05));
  height: fit-content;
}

.summary h2 {
  margin-top: 0;
  font-size: 24px;
  font-weight: 700;
  color: #312e81;
}

.summary ul {
  list-style: none;
  padding: 0;
  margin: 16px 0;
  display: grid;
  gap: 8px;
  font-size: 14px;
}

.tip {
  font-size: 12px;
  color: #475569;
}

@media (max-width: 900px) {
  .layout {
    flex-direction: column;
  }

  .summary {
    position: sticky;
    top: 16px;
  }
}
</style>
