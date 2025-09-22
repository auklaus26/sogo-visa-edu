<script setup>
import { reactive, computed } from 'vue';

const skilledStreams = [
  {
    name: '189 Skilled Independent Visa',
    summary: 'Ideal for high-scoring applicants in priority occupations who want the flexibility to live anywhere in Australia.',
    pointsCutoff: 'Current round cut-off: 80 points',
    checklist: ['Positive skills assessment', 'Superior or proficient English', 'EOI lodged in SkillSelect'],
  },
  {
    name: '190 Skilled Nominated Visa',
    summary: 'State sponsorship pathway with faster invitations for candidates meeting occupation ceilings and residency commitments.',
    pointsCutoff: 'Current round cut-off: 70 points + nomination',
    checklist: ['Register with state migration portal', 'Commit to 2 years in nominating state', 'Occupation on state list'],
  },
  {
    name: '491 Skilled Regional Visa',
    summary: 'Regional employers and state authorities offer extra points and longer post-arrival support for professionals willing to live regionally.',
    pointsCutoff: 'Current round cut-off: 65 points + regional nomination',
    checklist: ['Regional job offer or invitation', 'Prove genuine regional commitment', 'Meet minimum income threshold after arrival'],
  },
];

const preparationMilestones = [
  {
    title: 'Stage 1 – Competency Assessment',
    detail: 'Gather employment references, qualification transcripts, and skills assessments tailored to your nominated occupation.',
  },
  {
    title: 'Stage 2 – Points Maximisation',
    detail: 'Secure superior English scores, NAATI credentials, partner skills points, or professional year bonuses to surpass cut-offs.',
  },
  {
    title: 'Stage 3 – Invitation Management',
    detail: 'Monitor invitation rounds, update EOI claims, and respond to state nomination requests within required timeframes.',
  },
  {
    title: 'Stage 4 – Visa Lodgement',
    detail: 'Submit supporting evidence, arrange health checks and police clearances, and follow post-lodgement updates closely.',
  },
];

const ageOptions = [
  { value: '18-24', label: '18 - 24 years', points: 25 },
  { value: '25-32', label: '25 - 32 years', points: 30 },
  { value: '33-39', label: '33 - 39 years', points: 25 },
  { value: '40-44', label: '40 - 44 years', points: 15 },
  { value: '45+', label: '45 years and above', points: 0 },
];

const englishOptions = [
  { value: 'competent', label: 'Competent English (IELTS 6 / PTE 50)', points: 0 },
  { value: 'proficient', label: 'Proficient English (IELTS 7 / PTE 65)', points: 10 },
  { value: 'superior', label: 'Superior English (IELTS 8 / PTE 79)', points: 20 },
];

const australianExperienceOptions = [
  { value: '0', label: 'Less than 1 year', points: 0 },
  { value: '1-2', label: '1 - 2 years', points: 5 },
  { value: '3-4', label: '3 - 4 years', points: 10 },
  { value: '5-7', label: '5 - 7 years', points: 15 },
  { value: '8+', label: '8 years or more', points: 20 },
];

const overseasExperienceOptions = [
  { value: 'lt3', label: 'Less than 3 years', points: 0 },
  { value: '3-4', label: '3 - 4 years', points: 5 },
  { value: '5-7', label: '5 - 7 years', points: 10 },
  { value: '8+', label: '8 years or more', points: 15 },
];

const educationOptions = [
  { value: 'trade', label: 'Australian trade qualification or diploma', points: 10 },
  { value: 'bachelor', label: 'Bachelor degree (including Honours)', points: 15 },
  { value: 'masters', label: 'Masters or Doctorate', points: 20 },
];

const partnerOptions = [
  { value: 'single', label: 'Single / Partner is Australian citizen or PR', points: 10 },
  { value: 'partner-skilled', label: 'Partner with skills assessment and competent English', points: 10 },
  { value: 'partner-english', label: 'Partner with competent English only', points: 5 },
  { value: 'none', label: 'No partner points', points: 0 },
];

const stateOptions = [
  { value: 'nsw', label: 'New South Wales', note: 'High competition' },
  { value: 'vic', label: 'Victoria', note: 'Target STEM & health' },
  { value: 'qld', label: 'Queensland', note: 'Regional priority' },
  { value: 'sa', label: 'South Australia', note: 'Flexible offshore options' },
  { value: 'wa', label: 'Western Australia', note: 'Resources & tech focus' },
  { value: 'tas', label: 'Tasmania', note: 'Graduate friendly' },
  { value: 'act', label: 'Australian Capital Territory', note: 'Canberra Matrix' },
  { value: 'nt', label: 'Northern Territory', note: 'Regional growth incentives' },
];

const occupationOptions = [
  { value: '261313', label: 'Software Engineer (ANZSCO 261313)' },
  { value: '233512', label: 'Mechanical Engineer (ANZSCO 233512)' },
  { value: '254499', label: 'Registered Nurse NEC (ANZSCO 254499)' },
  { value: '221111', label: 'Accountant (ANZSCO 221111)' },
  { value: '511112', label: 'Program or Project Administrator (ANZSCO 511112)' },
  { value: '271311', label: 'Solicitor (ANZSCO 271311)' },
];

const scoringForm = reactive({
  age: ageOptions[1].value,
  english: englishOptions[0].value,
  australianExperience: australianExperienceOptions[0].value,
  overseasExperience: overseasExperienceOptions[0].value,
  education: educationOptions[1].value,
  partner: partnerOptions[0].value,
  studyRegional: false,
  professionalYear: false,
  preferState: stateOptions[0].value,
  occupationCode: occupationOptions[0].value,
});

const optionPoints = (options, value) => {
  const match = options.find((option) => option.value === value);
  return match ? match.points : 0;
};

const breakdown = computed(() => [
  { label: 'Age', points: optionPoints(ageOptions, scoringForm.age) },
  { label: 'English language', points: optionPoints(englishOptions, scoringForm.english) },
  { label: 'Skilled employment in Australia', points: optionPoints(australianExperienceOptions, scoringForm.australianExperience) },
  { label: 'Skilled employment overseas', points: optionPoints(overseasExperienceOptions, scoringForm.overseasExperience) },
  { label: 'Highest qualification', points: optionPoints(educationOptions, scoringForm.education) },
  { label: 'Partner points', points: optionPoints(partnerOptions, scoringForm.partner) },
  { label: 'Regional study bonus', points: scoringForm.studyRegional ? 5 : 0 },
  { label: 'Professional Year completed', points: scoringForm.professionalYear ? 5 : 0 },
]);

const totalPoints = computed(() =>
  breakdown.value.reduce((sum, entry) => sum + entry.points, 0),
);
</script>

<template>
  <section class="section" id="skilled-migration">
    <div class="section-header">
      <h2>Skilled Migration Roadmap</h2>
      <p>Compare skilled visa streams and prepare documentation that unlocks invitation rounds faster.</p>
    </div>
    <el-row :gutter="24">
      <el-col
        v-for="stream in skilledStreams"
        :key="stream.name"
        :lg="8"
        :md="12"
        :sm="24"
      >
        <el-card class="stream-card" shadow="hover">
          <h3>{{ stream.name }}</h3>
          <p class="stream-summary">{{ stream.summary }}</p>
          <el-tag type="success" effect="plain">{{ stream.pointsCutoff }}</el-tag>
          <el-divider />
          <ul>
            <li v-for="item in stream.checklist" :key="item">{{ item }}</li>
          </ul>
        </el-card>
      </el-col>
    </el-row>

    <el-card class="scoring-card" shadow="hover">
      <el-row :gutter="24">
        <el-col :md="14" :sm="24">
          <h3>EOI Points Estimator</h3>
          <el-form :model="scoringForm" label-position="top" class="scoring-form">
            <el-form-item label="Age">
              <el-select v-model="scoringForm.age" placeholder="Select age range">
                <el-option
                  v-for="option in ageOptions"
                  :key="option.value"
                  :label="`${option.label} (${option.points} pts)`"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="English language level">
              <el-select v-model="scoringForm.english" placeholder="Select English level">
                <el-option
                  v-for="option in englishOptions"
                  :key="option.value"
                  :label="`${option.label} (${option.points} pts)`"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="Skilled employment in Australia">
              <el-select v-model="scoringForm.australianExperience" placeholder="Select Australian experience">
                <el-option
                  v-for="option in australianExperienceOptions"
                  :key="option.value"
                  :label="`${option.label} (${option.points} pts)`"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="Skilled employment overseas">
              <el-select v-model="scoringForm.overseasExperience" placeholder="Select overseas experience">
                <el-option
                  v-for="option in overseasExperienceOptions"
                  :key="option.value"
                  :label="`${option.label} (${option.points} pts)`"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="Highest qualification">
              <el-select v-model="scoringForm.education" placeholder="Select qualification">
                <el-option
                  v-for="option in educationOptions"
                  :key="option.value"
                  :label="`${option.label} (${option.points} pts)`"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="Partner points">
              <el-select v-model="scoringForm.partner" placeholder="Select partner status">
                <el-option
                  v-for="option in partnerOptions"
                  :key="option.value"
                  :label="`${option.label} (${option.points} pts)`"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="Preferred state">
              <el-select v-model="scoringForm.preferState" placeholder="Select preferred state">
                <el-option
                  v-for="option in stateOptions"
                  :key="option.value"
                  :label="`${option.label} — ${option.note}`"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="Occupation assessment code">
              <el-select v-model="scoringForm.occupationCode" placeholder="Select ANZSCO code">
                <el-option
                  v-for="option in occupationOptions"
                  :key="option.value"
                  :label="option.label"
                  :value="option.value"
                />
              </el-select>
            </el-form-item>

            <el-form-item label="Regional study bonus">
              <el-switch v-model="scoringForm.studyRegional" active-text="Yes" inactive-text="No" />
            </el-form-item>

            <el-form-item label="Professional Year completed">
              <el-switch v-model="scoringForm.professionalYear" active-text="Yes" inactive-text="No" />
            </el-form-item>
          </el-form>
        </el-col>
        <el-col :md="10" :sm="24">
          <div class="score-panel">
            <div class="score-total">
              <span class="score-value">{{ totalPoints }}</span>
              <span class="score-label">Estimated EOI Points</span>
            </div>

            <el-alert
              title="Use this as a planning guide only. Final points depend on official SkillSelect assessment."
              type="info"
              :closable="false"
              show-icon
            />
            <el-descriptions :column="1" border>
              <el-descriptions-item
                v-for="item in breakdown"
                :key="item.label"
                :label="item.label"
              >
                {{ item.points }} pts
              </el-descriptions-item>
            </el-descriptions>

            <el-button type="primary" size="large" class="score-action">Calculate Invitation Probability</el-button>
            <el-tooltip
              placement="bottom"
              effect="light"
              content=""
            >
              <p class="score-hint">Invitation chance uses your chosen state and occupation to estimate competition.</p>
            </el-tooltip>
            <el-alert
              title="We’ll benchmark your occupation code against current quotas and state demand trends."
              type="primary"
              :closable="false"
              show-icon
            />
          </div>
        </el-col>
      </el-row>
    </el-card>

    <el-card class="milestone-card" shadow="never">
      <h3>Preparation Milestones</h3>
      <el-steps :active="preparationMilestones.length" finish-status="success" align-center>
        <el-step
          v-for="milestone in preparationMilestones"
          :key="milestone.title"
          :title="milestone.title"
          :description="milestone.detail"
        />
      </el-steps>
    </el-card>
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

.stream-card {
  min-height: 280px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 24px;
}

.stream-card h3 {
  margin: 0;
  color: #1f2d3d;
}

.stream-summary {
  color: #4c5a6a;
  min-height: 72px;
}

.stream-card ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
  color: #4c5a6a;
}

.scoring-card {
  border-radius: 16px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.scoring-card h3 {
  margin: 0;
  color: #1f2d3d;
}

.scoring-form {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

:deep(.scoring-form .el-form-item) {
  margin-bottom: 0;
}

.score-panel {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.score-total {
  background: linear-gradient(135deg, #ecf5ff 0%, #e3f3ff 100%);
  border-radius: 16px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 8px;
}

.score-value {
  font-size: 2.2rem;
  font-weight: 700;
  color: #1f2d3d;
}

.score-label {
  font-size: 0.95rem;
  color: #4c5a6a;
}

.score-action {
  align-self: stretch;
}

.score-hint {
  margin: 0;
  font-size: 0.85rem;
  color: #748a9d;
}

.score-panel .el-alert {
  margin-top: auto;
}

.milestone-card {
  padding: 24px;
}

.milestone-card h3 {
  margin-bottom: 16px;
  color: #1f2d3d;
}

@media (max-width: 1200px) {
  .scoring-form {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 900px) {
  .stream-summary {
    min-height: auto;
  }
}

@media (max-width: 768px) {
  .stream-card {
    min-height: auto;
    padding: 20px;
  }

  .scoring-card {
    padding: 20px;
  }

  .score-total {
    padding: 20px;
  }

  .milestone-card {
    padding: 20px;
  }
}

@media (max-width: 600px) {
  .score-panel {
    gap: 16px;
  }

  .score-value {
    font-size: 1.9rem;
  }

  .score-total {
    gap: 4px;
  }

  :deep(.scoring-form .el-form-item__label) {
    font-size: 0.95rem;
  }

  .milestone-card {
    padding: 18px;
  }
}

@media (max-width: 480px) {
  .section-header h2 {
    font-size: 1.5rem;
  }

  .score-value {
    font-size: 1.7rem;
  }

  .score-label {
    font-size: 0.9rem;
  }

  .score-hint {
    font-size: 0.8rem;
  }
}
</style>
