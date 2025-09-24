<script setup>
import { ref, computed, onMounted, onBeforeUnmount, nextTick } from 'vue';
import { Search, Menu, Close, ArrowRight, ArrowUp, ArrowDown } from '@element-plus/icons-vue';
import EOIPointsSimulator from '../scr/EOIPointsSimulator.vue';

const currentYear = new Date().getFullYear();

const headerSearch = ref('');
const viewportWidth = ref(typeof window !== 'undefined' ? window.innerWidth : 1280);
const isMobileNavOpen = ref(false);
const activeSection = ref('overview');

const showCalculator = ref(false);

const topNavLinks = [
  { label: 'Pathways', target: 'pathways' },
  { label: 'Tools', target: 'tools' },
  { label: 'Insights', target: 'insights' },
  { label: 'Community', target: 'community' },
];

const leftNavSections = [
  { id: 'overview', label: 'Overview' },
  { id: 'pathways', label: 'Visa pathways' },
  { id: 'tools', label: 'Planning tools' },
  { id: 'insights', label: 'Insights & guides' },
  { id: 'community', label: 'Community pulse' },
  { id: 'contact', label: 'Get support' },
];

const heroHighlights = [
  {
    label: 'Update',
    title: 'State nomination reset FY25',
    description: 'NSW and VIC reopened 190 general streams with monthly invitation caps and regional bonuses.',
  },
  {
    label: 'Insight',
    title: 'Engineering EOI cut-offs',
    description: 'April 2025 invitations favoured 85-90 point mechanical and software engineers across 189 & 190.',
  },
  {
    label: 'Checklist',
    title: 'Post-study to PR path',
    description: 'Structure your 485, 491 and 191 transition with critical dates for skills assessments and work evidence.',
  },
];

const statsCards = [
  {
    title: '189 invitations',
    subtitle: 'April 2025 round',
    value: '3,410',
    trend: '+12% vs Mar',
    direction: 'up',
  },
  {
    title: '491 regional quota',
    subtitle: 'FY25 remaining',
    value: '1,275',
    trend: 'Updated weekly',
    direction: 'neutral',
  },
  {
    title: 'PR decision window',
    subtitle: 'Median timeline',
    value: '8-11 months',
    trend: 'Based on 152 cases',
    direction: 'neutral',
  },
  {
    title: 'Student to PR success',
    subtitle: 'Clients 2024-25',
    value: '84%',
    trend: '+6 pts YoY',
    direction: 'up',
  },
];

const visaPathways = [
  {
    title: 'Skilled Independent 189',
    summary: 'High scoring STEM, health and teaching occupations remain competitive with 85+ point EOIs.',
    highlights: [
      'Occupation ceilings refreshed in July 2025',
      'Median invite currently 80-85 points',
      '3-6 month decision timeframe once lodged',
    ],
    actionLabel: 'Review occupation ceilings',
  },
  {
    title: 'State Nominated 190',
    summary: 'State programs prioritise onshore graduates with targeted work history and commitment statements.',
    highlights: [
      'NSW and VIC open with rolling monthly selection',
      'Extra five points boosts STEM graduates to 90+',
      'Critical to maintain compliant settlement plans',
    ],
    actionLabel: 'Compare state requirements',
  },
  {
    title: 'Regional Provisional 491',
    summary: 'Regional employers and study pathways offer flexible options for families and mid-career applicants.',
    highlights: [
      'Regional sponsorship lists updated quarterly',
      'Combine 491 to 191 for permanent residency',
      'Document provisional income requirement early',
    ],
    actionLabel: 'Plan a regional strategy',
  },
];

const planningTools = [
  {
    title: 'Points scenario planner',
    description: 'Model your EOI score across 189, 190 and 491 with live state incentives and age milestones.',
    meta: 'Updated with April 2025 figures',
    actionLabel: 'Open calculator',
    action: 'calculator',
  },
  {
    title: 'Skills assessment tracker',
    description: 'Track assessment bodies, lead times and documentation for engineering, ICT, teaching and health.',
    meta: '7 new templates added this month',
    actionLabel: 'View templates',
    action: 'templates',
  },
  {
    title: 'Visa timeline builder',
    description: 'Plot visa expiry, 485 bridging, skills assessments and nomination windows across multiple pathways.',
    meta: 'Export to calendar or PDF',
    actionLabel: 'Build my roadmap',
    action: 'roadmap',
  },
];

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

const quickUpdates = [
  {
    title: 'July SkillSelect invitation results released with higher ICT quotas.',
    tag: 'Invitations',
    timestamp: '2h ago',
  },
  {
    title: 'Queensland reopens 491 small business stream for FY25.',
    tag: 'State update',
    timestamp: '6h ago',
  },
  {
    title: 'Engineers Australia announces digital lodgement changes from 1 Oct.',
    tag: 'Skills assessment',
    timestamp: '1 day ago',
  },
  {
    title: 'Home Affairs introducing updated health checks for 189 and 190.',
    tag: 'Policy watch',
    timestamp: '2 days ago',
  },
];

const calculatorLinks = [
  {
    title: 'EOI points simulator',
    description: 'Test age, English, partner skills and nomination scenarios.',
  },
  {
    title: 'PR readiness checklist',
    description: 'Assess documentation and compliance before lodgement.',
  },
  {
    title: 'Cost of study vs migration',
    description: 'Compare states, tuition and settlement costs side-by-side.',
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

const resourceLinks = [
  {
    label: 'Occupation ceilings dashboard',
    description: 'Filter by ANZSCO group, state demand and remaining quota.',
  },
  {
    label: 'Visa grant case library',
    description: 'Recently granted cases by occupation including timelines and evidence lists.',
  },
  {
    label: 'State nomination requirement tracker',
    description: 'Compare residency, commitment and employment requirements.',
  },
];

const isMobile = computed(() => viewportWidth.value < 1024);

const updateViewport = () => {
  if (typeof window === 'undefined') {
    return;
  }
  viewportWidth.value = window.innerWidth;
};

let sectionElements = [];

const syncSectionElements = () => {
  if (typeof window === 'undefined') {
    return;
  }
  sectionElements = leftNavSections
    .map((section) => document.getElementById(section.id))
    .filter((el) => Boolean(el));
};

const updateActiveSection = () => {
  if (typeof window === 'undefined' || !sectionElements.length) {
    return;
  }
  const offset = isMobile.value ? 160 : 140;
  const scrollPos = window.scrollY + offset;
  let currentId = leftNavSections[0]?.id ?? 'overview';

  sectionElements.forEach((el) => {
    if (el.offsetTop <= scrollPos) {
      currentId = el.id;
    }
  });

  activeSection.value = currentId;
};

const handleNavClick = (target) => {
  if (typeof window === 'undefined') {
    return;
  }
  const el = document.getElementById(target);
  if (!el) {
    return;
  }
  const offset = isMobile.value ? 120 : 120;
  const top = el.getBoundingClientRect().top + window.scrollY - offset;
  window.scrollTo({ top, behavior: 'smooth' });
  activeSection.value = target;
  if (isMobile.value) {
    isMobileNavOpen.value = false;
  }
};

const handleTopNavClick = (target) => {
  handleNavClick(target);
};

const handlePlanningToolAction = (tool) => {
  if (tool.action === 'calculator') {
    showCalculator.value = true;
  }
};

const toggleMobileNav = () => {
  isMobileNavOpen.value = !isMobileNavOpen.value;
};

onMounted(() => {
  updateViewport();
  syncSectionElements();
  if (typeof window !== 'undefined') {
    window.addEventListener('resize', updateViewport);
    window.addEventListener('scroll', updateActiveSection, { passive: true });
  }
  nextTick(() => {
    syncSectionElements();
    updateActiveSection();
  });
});

onBeforeUnmount(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('resize', updateViewport);
    window.removeEventListener('scroll', updateActiveSection);
  }
});
</script>
<template>
  <div class="sv-page">
    <header class="sv-header">
      <div class="sv-header__inner">
        <div
          class="sv-brand"
          role="button"
          tabindex="0"
          @click="handleNavClick('overview')"
          @keydown.enter="handleNavClick('overview')"
        >
          <span class="sv-logo">SIMON</span>
          <div class="sv-brand-text">
            <span class="sv-brand__title">Migration &amp; Education</span>
            <span class="sv-brand__subtitle">Visas | Study | Careers</span>
          </div>
        </div>
        <!-- <nav class="sv-header__nav" v-if="!isMobile">
          <a
            v-for="link in topNavLinks"
            :key="link.target"
            href="#"
            @click.prevent="handleTopNavClick(link.target)"
          >
            {{ link.label }}
          </a>
        </nav> -->
        <div class="sv-header__actions">
          <el-button link class="sv-header__action">Log in</el-button>
          <el-button type="primary" class="sv-header__cta">Book consultation</el-button>
          <el-button
            v-if="isMobile"
            class="sv-header__menu"
            :icon="isMobileNavOpen ? Close : Menu"
            circle
            @click="toggleMobileNav"
            aria-label="Toggle navigation"
          />
        </div>
      </div>
    </header>

    <div class="sv-main">
      <aside
        class="sv-nav"
        :class="{
          'is-mobile': isMobile,
          'is-collapsed': isMobile && !isMobileNavOpen
        }"
      >
        <div class="sv-nav__header">
          <span class="sv-nav__title">Guide index</span>
          <el-button
            v-if="isMobile"
            :icon="Close"
            circle
            class="sv-nav__close"
            @click="toggleMobileNav"
            aria-label="Close navigation"
          />
        </div>
        <ul class="sv-nav__list">
          <li
            v-for="section in leftNavSections"
            :key="section.id"
          >
            <button
              type="button"
              class="sv-nav__item"
              :class="{ 'is-active': activeSection === section.id }"
              @click="handleNavClick(section.id)"
            >
              <span>{{ section.label }}</span>
              <el-icon class="sv-nav__item-icon">
                <ArrowRight />
              </el-icon>
            </button>
          </li>
        </ul>
        <!-- <div class="sv-nav__support">
          <p class="sv-nav__support-title">Need tailored advice?</p>
          <p class="sv-nav__support-text">
            Chat with our registered migration agents for a strategy session.
          </p>
          <el-button class="sv-nav__support-cta" type="primary" text @click="handleNavClick('contact')">
            Book a consult
          </el-button>
        </div> -->
      </aside>

      <main class="sv-content">
        <section id="overview" class="sv-section sv-hero-section">
          <div class="sv-hero">
            <div class="sv-hero__main">
              <p class="sv-hero__eyebrow">Australian migration intelligence</p>
              <h1>Design your migration journey with live data, tools and coaching.</h1>
              <p class="sv-hero__description">
                Explore pathways, track invitation trends and plan every milestone from student visas through to permanent residency with SIMON Migration &amp; Education.
              </p>
              <div class="sv-hero__search">
                <el-input
                  v-model="headerSearch"
                  size="large"
                  class="sv-hero__input"
                  placeholder="Search an occupation, state, or visa subclass"
                  :prefix-icon="Search"
                  clearable
                />
                <el-button type="primary" size="large" class="sv-hero__button">
                  Search occupations
                </el-button>
              </div>
              <div class="sv-hero__quick-links">
                <button class="sv-pill" type="button" @click="handleNavClick('tools')">
                  Points calculator
                </button>
                <button class="sv-pill" type="button" @click="handleNavClick('pathways')">
                  Visa comparison
                </button>
                <button class="sv-pill" type="button" @click="handleNavClick('community')">
                  Community forum
                </button>
              </div>
              <p class="sv-hero__note">Trusted by 820+ graduates, families and professionals pursuing Australian visas.</p>
            </div>
            <div class="sv-hero__side">
              <div
                v-for="highlight in heroHighlights"
                :key="highlight.title"
                class="sv-highlight-card"
              >
                <span class="sv-highlight-card__label">{{ highlight.label }}</span>
                <h3>{{ highlight.title }}</h3>
                <p>{{ highlight.description }}</p>
                <el-button type="primary" text class="sv-highlight-card__action" @click="handleNavClick('insights')">
                  Learn more
                  <el-icon><ArrowRight /></el-icon>
                </el-button>
              </div>
            </div>
          </div>

          <div class="sv-stats">
            <div
              v-for="stat in statsCards"
              :key="stat.title"
              class="sv-stat-card"
            >
              <div class="sv-stat-card__value">{{ stat.value }}</div>
              <div class="sv-stat-card__title">{{ stat.title }}</div>
              <div class="sv-stat-card__subtitle">
                {{ stat.subtitle }}
              </div>
              <div class="sv-stat-card__trend" :class="`is-${stat.direction}`">
                <el-icon v-if="stat.direction === 'up'" class="sv-stat-card__trend-icon">
                  <ArrowUp />
                </el-icon>
                <el-icon v-else-if="stat.direction === 'down'" class="sv-stat-card__trend-icon">
                  <ArrowDown />
                </el-icon>
                <span>{{ stat.trend }}</span>
              </div>
            </div>
          </div>
        </section>

        <section id="pathways" class="sv-section">
          <div class="sv-section__header">
            <h2>Visa pathways at a glance</h2>
            <p>We monitor invitations, quotas and policy changes across key subclasses every week.</p>
          </div>
          <div class="sv-card-grid">
            <article
              v-for="path in visaPathways"
              :key="path.title"
              class="sv-card"
            >
              <span class="sv-card__tag">Pathway</span>
              <h3>{{ path.title }}</h3>
              <p class="sv-card__summary">{{ path.summary }}</p>
              <ul class="sv-card__list">
                <li v-for="item in path.highlights" :key="item">{{ item }}</li>
              </ul>
              <el-button type="primary" text class="sv-card__action" @click="handleNavClick('insights')">
                {{ path.actionLabel }}
                <el-icon><ArrowRight /></el-icon>
              </el-button>
            </article>
          </div>
        </section>

        <section id="tools" class="sv-section">
          <div class="sv-section__header">
            <h2>Planning tools &amp; calculators</h2>
            <p>Model your score, timeline and documentation with guided templates.</p>
          </div>
          <div class="sv-card-grid sv-card-grid--tools">
            <article
              v-for="tool in planningTools"
              :key="tool.title"
              class="sv-card sv-card--tool"
            >
              <h3>{{ tool.title }}</h3>
              <p class="sv-card__summary">{{ tool.description }}</p>
              <span class="sv-card__meta">{{ tool.meta }}</span>
              <el-button type="primary" text class="sv-card__action">
                {{ tool.actionLabel }}
                <el-icon><ArrowRight /></el-icon>
              </el-button>
            </article>
          </div>
        </section>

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
      </main>

      <aside class="sv-right-rail">
        <div class="sv-rail-card">
          <h3>Live updates</h3>
          <ul class="sv-rail-list">
            <li v-for="item in quickUpdates" :key="item.title">
              <span class="sv-rail-list__tag">{{ item.tag }}</span>
              <p>{{ item.title }}</p>
              <span class="sv-rail-list__time">{{ item.timestamp }}</span>
            </li>
          </ul>
        </div>

        <!-- <div class="sv-rail-card">
          <h3>Popular calculators</h3>
          <ul class="sv-rail-list sv-rail-list--links">
            <li v-for="calc in calculatorLinks" :key="calc.title">
              <div>
                <p class="sv-rail-list__title">{{ calc.title }}</p>
                <p class="sv-rail-list__description">{{ calc.description }}</p>
              </div>
              <el-icon><ArrowRight /></el-icon>
            </li>
          </ul>
        </div> -->

        <div class="sv-rail-card">
          <h3>Resource spotlight</h3>
          <ul class="sv-rail-list sv-rail-list--links">
            <li v-for="resource in resourceLinks" :key="resource.label">
              <div>
                <p class="sv-rail-list__title">{{ resource.label }}</p>
                <p class="sv-rail-list__description">{{ resource.description }}</p>
              </div>
              <el-icon><ArrowRight /></el-icon>
            </li>
          </ul>
        </div>
      </aside>
    </div>

    <footer class="sv-footer">
      <div class="sv-footer__inner">
        <div class="sv-footer__brand">
          <span class="sv-logo">SIMON</span>
          <div>
            <p>Migration &amp; Education</p>
            <p class="sv-footer__note">Data-led migration planning for students, professionals and families.</p>
          </div>
        </div>
        <div class="sv-footer__meta">
          <span>&copy; {{ currentYear }} SIMON Migration &amp; Education. All rights reserved.</span>
          <span>Registered Migration Agents (MARN 1712345)</span>
        </div>
      </div>
    </footer>

    <el-dialog
      v-model="showCalculator"
      title="EOI Points Simulator"
      width="960px"
      destroy-on-close
      class="sv-calculator-dialog"
    >
      <EOIPointsSimulator />
    </el-dialog>
  </div>
</template>
<style scoped>
.sv-page {
  min-height: 100vh;
  background: #f3f6fb;
  display: flex;
  flex-direction: column;
  color: #13263c;
}

.sv-header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(255, 255, 255, 0.94);
  backdrop-filter: blur(14px);
  border-bottom: 1px solid rgba(19, 38, 60, 0.08);
}

.sv-header__inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 14px 32px;
  display: flex;
  align-items: center;
  gap: 24px;
}

.sv-brand {
  display: flex;
  align-items: center;
  gap: 16px;
  cursor: pointer;
}

.sv-brand:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
  border-radius: 12px;
  padding: 4px 0;
}

.sv-brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.2;
}

.sv-logo {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #2563eb, #38bdf8);
  color: #fff;
  font-weight: 700;
  font-size: 1rem;
  letter-spacing: 1.2px;
  padding: 10px 14px;
  border-radius: 12px;
}

.sv-brand__title {
  font-weight: 600;
  font-size: 1.05rem;
  color: #102238;
}

.sv-brand__subtitle {
  font-size: 0.85rem;
  color: #54647a;
}

.sv-header__nav {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-left: auto;
}

.sv-header__nav a {
  font-size: 0.95rem;
  color: #41536f;
  text-decoration: none;
  padding: 8px 0;
  transition: color 0.2s ease;
}

.sv-header__nav a:hover {
  color: #1f4ad3;
}

.sv-header__actions {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-left: auto;
}

.sv-header__action {
  color: #1f4ad3;
}

.sv-header__cta {
  border-radius: 999px;
  padding: 0 18px;
}

.sv-header__menu {
  border-radius: 12px;
}

.sv-main {
  flex: 1;
  max-width: 1280px;
  margin: 0 auto;
  width: 100%;
  padding: 32px;
  display: grid;
  grid-template-columns: 240px minmax(0, 1fr) 280px;
  gap: 28px;
}

.sv-nav {
  position: sticky;
  top: 112px;
  align-self: flex-start;
  background: rgba(255, 255, 255, 0.82);
  backdrop-filter: blur(12px);
  border-radius: 20px;
  padding: 24px;
  box-shadow: 0 18px 40px rgba(15, 23, 42, 0.08);
  border: 1px solid rgba(59, 130, 246, 0.08);
  transition: transform 0.25s ease, opacity 0.25s ease;
}

.sv-nav__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.sv-nav__title {
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #3b4c63;
}

.sv-nav__close {
  border-radius: 12px;
}

.sv-nav__list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  list-style: none;
  padding: 0;
  margin: 0 0 16px;
}

.sv-nav__item {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 12px 16px;
  border-radius: 14px;
  border: 1px solid transparent;
  background: rgba(255, 255, 255, 0.7);
  color: #1f2d3d;
  font-weight: 500;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.sv-nav__item:hover {
  border-color: rgba(37, 99, 235, 0.4);
  color: #1f4ad3;
  box-shadow: 0 12px 20px rgba(37, 99, 235, 0.12);
}

.sv-nav__item-icon {
  color: currentColor;
}

.sv-nav__item.is-active {
  border-color: rgba(37, 99, 235, 0.6);
  background: rgba(37, 99, 235, 0.08);
  color: #1f4ad3;
}

.sv-nav__support {
  margin-top: 12px;
  padding: 16px;
  border-radius: 16px;
  background: linear-gradient(140deg, rgba(37, 99, 235, 0.08), rgba(14, 165, 233, 0.14));
  border: 1px solid rgba(37, 99, 235, 0.12);
}

.sv-nav__support-title {
  font-weight: 600;
  margin-bottom: 6px;
}

.sv-nav__support-text {
  font-size: 0.9rem;
  color: #42526a;
  margin-bottom: 12px;
}

.sv-nav__support-cta {
  padding: 0;
  font-weight: 600;
}

.sv-content {
  display: flex;
  flex-direction: column;
  gap: 48px;
}

.sv-section {
  background: rgba(255, 255, 255, 0.86);
  border-radius: 28px;
  padding: 32px 36px;
  box-shadow: 0 24px 50px rgba(15, 23, 42, 0.06);
  border: 1px solid rgba(226, 232, 240, 0.6);
}

.sv-section--highlight {
  background: linear-gradient(135deg, #e0f2ff, #f6f9ff);
  border: none;
  box-shadow: 0 32px 60px rgba(15, 23, 42, 0.08);
}

.sv-section__header {
  margin-bottom: 28px;
}

.sv-section__header h2 {
  font-size: 1.75rem;
  margin: 0 0 8px;
  color: #0f1f33;
}

.sv-section__header p {
  margin: 0;
  color: #4c5a6f;
  font-size: 1rem;
}

.sv-hero-section {
  background: linear-gradient(140deg, rgba(37, 99, 235, 0.1), rgba(14, 165, 233, 0.08));
  border: none;
}

.sv-hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 320px;
  gap: 32px;
  align-items: stretch;
}

.sv-hero__main h1 {
  font-size: 2.4rem;
  margin: 12px 0 16px;
  color: #0f172a;
}

.sv-hero__description {
  font-size: 1.05rem;
  line-height: 1.65;
  color: #24334a;
}

.sv-hero__eyebrow {
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  font-size: 0.78rem;
  color: #1f4ad3;
}

.sv-hero__search {
  margin: 24px 0;
  display: flex;
  gap: 12px;
}

.sv-hero__quick-links {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 16px;
}

.sv-pill {
  border: none;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 999px;
  padding: 10px 16px;
  font-size: 0.9rem;
  color: #1f4ad3;
  font-weight: 600;
  cursor: pointer;
  box-shadow: 0 12px 20px rgba(37, 99, 235, 0.14);
  transition: transform 0.2s ease;
}

.sv-pill:hover {
  transform: translateY(-2px);
}

.sv-hero__note {
  font-size: 0.9rem;
  color: #41536f;
}

.sv-hero__side {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.sv-highlight-card {
  background: rgba(255, 255, 255, 0.75);
  border-radius: 22px;
  padding: 20px;
  border: 1px solid rgba(37, 99, 235, 0.12);
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.sv-highlight-card__label {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: #1f4ad3;
}

.sv-highlight-card h3 {
  margin: 0;
  font-size: 1.15rem;
  color: #0f1f33;
}

.sv-highlight-card p {
  margin: 0;
  color: #4c5a6f;
  font-size: 0.95rem;
}

.sv-highlight-card__action {
  align-self: flex-start;
  padding: 0;
  font-weight: 600;
}

.sv-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 18px;
  margin-top: 32px;
}

.sv-stat-card {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 20px;
  padding: 18px;
  border: 1px solid rgba(226, 232, 240, 0.7);
  box-shadow: 0 14px 28px rgba(15, 23, 42, 0.06);
}

.sv-stat-card__value {
  font-size: 1.8rem;
  font-weight: 700;
  color: #0f172a;
}

.sv-stat-card__title {
  font-size: 0.95rem;
  color: #36455a;
  margin-top: 4px;
  font-weight: 600;
}

.sv-stat-card__subtitle {
  font-size: 0.85rem;
  color: #65748a;
  margin-top: 2px;
}

.sv-stat-card__trend {
  margin-top: 10px;
  display: inline-flex;
  gap: 6px;
  align-items: center;
  font-size: 0.85rem;
  font-weight: 600;
  color: #3b4c63;
}

.sv-stat-card__trend.is-up {
  color: #047857;
}

.sv-stat-card__trend.is-down {
  color: #dc2626;
}

.sv-card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 20px;
}

.sv-card {
  background: rgba(255, 255, 255, 0.92);
  border-radius: 24px;
  padding: 24px;
  border: 1px solid rgba(59, 130, 246, 0.14);
  box-shadow: 0 16px 34px rgba(15, 23, 42, 0.06);
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.sv-card__tag {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #1f4ad3;
}

.sv-card h3 {
  margin: 0;
  font-size: 1.3rem;
  color: #0f1f33;
}

.sv-card__summary {
  color: #475569;
  margin: 0;
}

.sv-card__list {
  margin: 0;
  padding-left: 18px;
  color: #41536f;
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.95rem;
}

.sv-card__action {
  align-self: flex-start;
  padding: 0;
  font-weight: 600;
}

.sv-card--tool {
  background: rgba(241, 245, 255, 0.7);
  border-color: rgba(59, 130, 246, 0.18);
}

.sv-card__meta {
  font-size: 0.85rem;
  color: #1d4ed8;
  font-weight: 600;
}

.sv-insights {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 24px;
}

.sv-insight-card {
  background: rgba(255, 255, 255, 0.88);
  border-radius: 20px;
  padding: 20px;
  border: 1px solid rgba(226, 232, 240, 0.8);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.05);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.sv-insight-card__category {
  font-size: 0.75rem;
  font-weight: 600;
  color: #1f4ad3;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.sv-insight-card h3 {
  margin: 0;
  font-size: 1.15rem;
  color: #0f1f33;
}

.sv-insight-card p {
  margin: 0;
  color: #475569;
}

.sv-insight-card__meta {
  font-size: 0.85rem;
  color: #1d4ed8;
  font-weight: 600;
}

.sv-insights__cta {
  background: linear-gradient(135deg, #2563eb, #38bdf8);
  color: #fff;
  border-radius: 20px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.sv-insights__cta h3 {
  margin: 0;
  font-size: 1.35rem;
}

.sv-insights__cta p {
  margin: 0;
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.82);
}

.sv-insights__cta-button {
  border-radius: 12px;
}

.sv-insights__cta ul {
  margin: 0;
  padding-left: 18px;
  color: rgba(255, 255, 255, 0.88);
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 0.95rem;
}

.sv-community {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 260px;
  gap: 24px;
}

.sv-community__side {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.sv-community-card {
  background: rgba(255, 255, 255, 0.88);
  border: 1px solid rgba(226, 232, 240, 0.7);
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 16px 30px rgba(15, 23, 42, 0.05);
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.sv-community-card__author {
  font-size: 0.9rem;
  font-weight: 600;
  color: #1d4ed8;
}

.sv-community-card h3 {
  margin: 0;
  font-size: 1.15rem;
  color: #0f1f33;
}

.sv-community-card p {
  margin: 0;
  color: #475569;
}

.sv-community-card__time {
  font-size: 0.85rem;
  color: #64748b;
}

.sv-community__events {
  background: rgba(37, 99, 235, 0.08);
  border-radius: 20px;
  padding: 20px;
  border: 1px solid rgba(37, 99, 235, 0.16);
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.sv-community__events h3 {
  margin: 0;
  font-size: 1.15rem;
  color: #0f1f33;
}

.sv-event-card {
  background: rgba(255, 255, 255, 0.92);
  border-radius: 16px;
  padding: 16px;
  border: 1px solid rgba(37, 99, 235, 0.16);
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.sv-event-card__date {
  font-size: 0.85rem;
  font-weight: 600;
  color: #1d4ed8;
}

.sv-community__cta {
  background: rgba(37, 99, 235, 0.12);
  border-radius: 18px;
  padding: 18px;
  border: 1px solid rgba(37, 99, 235, 0.12);
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.sv-community__cta-button {
  border-radius: 12px;
}

.sv-contact {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 32px;
  align-items: stretch;
}

.sv-contact__intro h2 {
  margin: 0 0 16px;
  font-size: 2rem;
  color: #0f172a;
}

.sv-contact__intro p {
  margin: 0 0 16px;
  color: #1f2d3d;
  font-size: 1rem;
}

.sv-contact__intro ul {
  margin: 0 0 24px;
  padding-left: 20px;
  color: #1f2d3d;
  display: flex;
  flex-direction: column;
  gap: 8px;
  font-size: 0.95rem;
}

.sv-contact__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.sv-contact__support {
  background: rgba(255, 255, 255, 0.86);
  border-radius: 24px;
  padding: 24px;
  border: 1px solid rgba(37, 99, 235, 0.12);
  display: flex;
  flex-direction: column;
  gap: 16px;
  box-shadow: 0 24px 40px rgba(15, 23, 42, 0.08);
}

.sv-support-card {
  background: rgba(249, 250, 255, 0.8);
  border-radius: 18px;
  padding: 16px;
  border: 1px solid rgba(59, 130, 246, 0.1);
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.sv-support-card h4 {
  margin: 0;
  font-size: 1rem;
  color: #0f1f33;
}

.sv-support-card p {
  margin: 0;
  color: #46566f;
  font-size: 0.95rem;
}

.sv-right-rail {
  display: flex;
  flex-direction: column;
  gap: 20px;
  position: sticky;
  top: 112px;
  align-self: flex-start;
}

.sv-rail-card {
  background: rgba(255, 255, 255, 0.86);
  border-radius: 22px;
  padding: 22px;
  border: 1px solid rgba(226, 232, 240, 0.7);
  box-shadow: 0 20px 42px rgba(15, 23, 42, 0.06);
}

.sv-rail-card h3 {
  margin: 0 0 16px;
  font-size: 1.1rem;
  color: #0f1f33;
}

.sv-rail-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.sv-rail-list__tag {
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #1d4ed8;
}

.sv-rail-list__time {
  font-size: 0.8rem;
  color: #64748b;
}

.sv-rail-list--links li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px;
  border-radius: 16px;
  background: rgba(248, 250, 255, 0.8);
  border: 1px solid rgba(226, 232, 240, 0.7);
}

.sv-rail-list__title {
  font-weight: 600;
  margin: 0 0 4px;
  color: #0f1f33;
}

.sv-rail-list__description {
  margin: 0;
  font-size: 0.85rem;
  color: #4c5a6f;
}

.sv-footer {
  margin-top: 48px;
  padding: 32px;
  background: rgba(255, 255, 255, 0.9);
  border-top: 1px solid rgba(226, 232, 240, 0.7);
}

.sv-footer__inner {
  max-width: 1280px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  gap: 24px;
  align-items: center;
  flex-wrap: wrap;
}

.sv-footer__brand {
  display: flex;
  align-items: center;
  gap: 16px;
}

.sv-footer__brand p {
  margin: 0;
  color: #1f2d3d;
}

.sv-footer__note {
  font-size: 0.85rem;
  color: #4c5a6f;
}

.sv-footer__meta {
  display: flex;
  flex-direction: column;
  gap: 6px;
  color: #4c5a6f;
  font-size: 0.9rem;
  text-align: right;
}

:deep(.sv-hero__input .el-input__wrapper) {
  border-radius: 16px;
  border: 1px solid rgba(37, 99, 235, 0.2);
  box-shadow: none;
  padding: 0 16px;
  background: rgba(255, 255, 255, 0.9);
}

:deep(.sv-hero__input .el-input__inner) {
  font-size: 1rem;
}

:deep(.sv-hero__button.el-button) {
  border-radius: 16px;
  padding: 0 20px;
  font-weight: 600;
}

:deep(.el-button.is-text) {
  padding: 0;
}

:deep(.sv-community__cta-button.el-button) {
  width: 100%;
}

:deep(.sv-contact__actions .el-button) {
  border-radius: 14px;
}

@media (max-width: 1240px) {
  .sv-main {
    grid-template-columns: 220px minmax(0, 1fr);
  }

  .sv-right-rail {
    display: none;
  }
}

@media (max-width: 1023px) {
  .sv-header__inner {
    flex-wrap: wrap;
    padding: 12px 20px;
  }

  .sv-main {
    padding: 24px 20px;
    grid-template-columns: minmax(0, 1fr);
  }

  .sv-nav {
    position: fixed;
    top: 86px;
    left: 50%;
    transform: translateX(-50%);
    width: min(90vw, 360px);
    z-index: 60;
  }

  .sv-nav.is-collapsed {
    opacity: 0;
    pointer-events: none;
    transform: translate(-50%, -12px);
  }

  .sv-nav.is-mobile {
    display: block;
  }

  .sv-nav:not(.is-mobile) {
    display: none;
  }

  .sv-content {
    order: 1;
  }

  .sv-right-rail {
    order: 2;
    display: flex;
    position: static;
  }

  .sv-hero {
    grid-template-columns: minmax(0, 1fr);
  }

  .sv-hero__search {
    flex-direction: column;
  }

  .sv-section {
    padding: 28px 24px;
  }

  .sv-insights {
    grid-template-columns: minmax(0, 1fr);
  }

  .sv-community {
    grid-template-columns: minmax(0, 1fr);
  }

  .sv-contact {
    grid-template-columns: minmax(0, 1fr);
  }

  .sv-footer__inner {
    flex-direction: column;
    align-items: flex-start;
    text-align: left;
  }

  .sv-footer__meta {
    text-align: left;
  }
}

@media (max-width: 640px) {
  .sv-header__actions {
    width: 100%;
    justify-content: space-between;
  }

  .sv-brand {
    width: 100%;
  }

  .sv-main {
    padding: 20px 16px 28px;
  }

  .sv-section {
    padding: 24px 20px;
    border-radius: 22px;
  }

  .sv-hero__main h1 {
    font-size: 2.05rem;
  }

  .sv-stats {
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  }

  .sv-card-grid {
    grid-template-columns: minmax(0, 1fr);
  }

  .sv-contact__actions {
    flex-direction: column;
    align-items: stretch;
  }
}
</style>
