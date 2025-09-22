<script setup>
import { reactive } from 'vue';
import { ElMessage } from 'element-plus';

const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
});

const handleSubmit = () => {
  ElMessage.success('Thank you for your enquiry. A consultant will contact you shortly.');
};
</script>

<template>
  <section class="section" id="contact">
    <el-card class="contact-card" shadow="always">
      <el-row :gutter="24">
        <el-col :md="12" :sm="24">
          <div class="section-header">
            <h2>Book a One-on-One Consultation</h2>
            <p>Leave your details and our registered migration agent will be in touch within 24 hours.</p>
          </div>
          <el-descriptions :column="1" border>
            <el-descriptions-item label="Phone">+61 2 8000 1234</el-descriptions-item>
            <el-descriptions-item label="Email">hello@aussiepathway.com</el-descriptions-item>
            <el-descriptions-item label="Office">
              Level 18, 123 George Street, Sydney NSW
            </el-descriptions-item>
            <el-descriptions-item label="Hours">Monday - Saturday 09:00 - 18:00 (AEST)</el-descriptions-item>
          </el-descriptions>
        </el-col>
        <el-col :md="12" :sm="24">
          <el-form :model="contactForm" label-position="top" class="contact-form" @submit.prevent="handleSubmit">
            <el-form-item label="Name">
              <el-input v-model="contactForm.name" placeholder="Example: Alex Chen" />
            </el-form-item>
            <el-form-item label="Email">
              <el-input v-model="contactForm.email" placeholder="We will send your tailored plan here" />
            </el-form-item>
            <el-form-item label="Phone / WeChat">
              <el-input v-model="contactForm.phone" placeholder="So our consultant can reach you quickly" />
            </el-form-item>
            <el-form-item label="How can we help?">
              <el-input
                v-model="contactForm.message"
                type="textarea"
                :rows="4"
                placeholder="Share your background, major, and migration goals"
              />
            </el-form-item>
            <div class="form-actions">
              <el-button type="primary" native-type="submit">Submit Enquiry</el-button>
              <el-button type="success" plain>Join Info Session</el-button>
            </div>
          </el-form>
        </el-col>
      </el-row>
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

.contact-card {
  border-radius: 16px;
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.contact-form {
  margin-top: 12px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

:deep(.contact-form .el-form-item) {
  margin-bottom: 0;
}

.form-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}

@media (max-width: 1024px) {
  .contact-card {
    padding: 24px;
  }

  .form-actions {
    justify-content: flex-start;
  }
}

@media (max-width: 768px) {
  .section-header {
    text-align: center;
  }

  .form-actions {
    width: 100%;
  }
}

@media (max-width: 600px) {
  .form-actions {
    flex-direction: column;
    align-items: stretch;
  }

  .contact-card {
    padding: 20px;
  }

  :deep(.contact-card .el-descriptions__label) {
    width: auto;
  }
}
</style>
