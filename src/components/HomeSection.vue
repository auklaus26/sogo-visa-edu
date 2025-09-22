<script setup>
const migrationUpdates = [
  {
    title: 'Latest 189 Skilled Independent Invitation Score',
    detail: 'Minimum points currently sit at 80, with engineering and IT applicants seeing the strongest results.',
  },
  {
    title: 'Student Visa Financial Capacity Changes',
    detail: 'From 2025, the annual living cost benchmark rises to AUD 29,710 for primary applicants.',
  },
  {
    title: 'Regional Visa Incentives Extended',
    detail: 'Additional five-point benefit for the 491 regional visa now confirmed through 2027.',
  },
];
</script>

<template>
  <section class="hero" id="home">
    <el-card shadow="never" class="hero-card">
      <el-row :gutter="24" align="middle">
        <el-col :md="14" :sm="24">
          <h1>Design Your Australian Study and Migration Journey</h1>
          <p>
            Partner with our registered migration agents who combine campus insights with career planning to
            deliver an end-to-end pathway from admissions to permanent residency.
          </p>
          <div class="hero-actions">
            <el-button type="primary" size="large">Build My Study Plan</el-button>
            <el-button type="info" plain size="large">Download Service Guide</el-button>
          </div>
          <el-row class="hero-highlights" :gutter="16">
            <el-col :span="12">
              <el-statistic title="Successful Cases" :value="1200" suffix="+" />
            </el-col>
            <el-col :span="12">
              <el-statistic title="Partner Institutions" :value="85" suffix="" />
            </el-col>
          </el-row>
        </el-col>
        <el-col :md="10" :sm="24">
          <el-card class="visa-update" shadow="hover">
            <h3>Policy Headlines</h3>
            <ul>
              <li v-for="item in migrationUpdates" :key="item.title">
                <strong>{{ item.title }}</strong>
                <p>{{ item.detail }}</p>
              </li>
            </ul>
          </el-card>
        </el-col>
      </el-row>
    </el-card>
  </section>
</template>

<style scoped>
.hero-card {
  background: linear-gradient(135deg, #ffffff 0%, #eef5ff 100%);
  border: none;
  padding: 32px 36px;
}

.hero-card h1 {
  font-size: 2.2rem;
  margin-bottom: 12px;
  color: #1f2d3d;
}

.hero-card p {
  font-size: 1rem;
  color: #4c5a6a;
  margin-bottom: 20px;
}

.hero-actions {
  display: flex;
  gap: 16px;
  margin-bottom: 24px;
  flex-wrap: wrap;
}

.hero-actions .el-button {
  flex: 1 1 180px;
}

.hero-highlights {
  margin-top: 16px;
}

.visa-update {
  height: 100%;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.visa-update h3 {
  margin: 0;
  color: #1f2d3d;
}

.visa-update ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.visa-update li strong {
  display: block;
  color: #1f2d3d;
  margin-bottom: 4px;
}

.visa-update li p {
  margin: 0;
  color: #4c5a6a;
  font-size: 0.95rem;
}

@media (max-width: 1024px) {
  .hero-card {
    padding: 28px 30px;
  }
}

@media (max-width: 768px) {
  .hero-card {
    padding: 24px;
  }

  .hero-card h1 {
    font-size: 1.9rem;
  }

  .hero-actions {
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
  }

  .hero-actions .el-button {
    width: 100%;
  }

  .visa-update {
    margin-top: 24px;
  }
}

@media (max-width: 600px) {
  .hero-card {
    padding: 20px;
  }

  .hero-card h1 {
    font-size: 1.65rem;
  }

  .hero-card p {
    font-size: 0.95rem;
  }

  .hero-highlights {
    margin-top: 24px;
  }
}
</style>
