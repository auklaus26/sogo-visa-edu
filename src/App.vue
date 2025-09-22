<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';
import { Search, Bell, Setting, ArrowDown, UserFilled, Menu, Close, MoreFilled } from '@element-plus/icons-vue';
import HomeSection from './components/HomeSection.vue';
import ServicesSection from './components/ServicesSection.vue';
import PathwaysSection from './components/PathwaysSection.vue';
import SkilledMigrationSection from './components/SkilledMigrationSection.vue';
import StoriesSection from './components/StoriesSection.vue';
import ResourcesSection from './components/ResourcesSection.vue';
import ContactSection from './components/ContactSection.vue';

const activeMenu = ref('home');
const currentYear = new Date().getFullYear();
const headerSearch = ref('');
const darkMode = ref(false);
const notificationCount = ref(2);
const headerUser = ref('Guest');
const isSearchExpanded = ref(false);

const menuItems = [
  { index: 'home', label: 'Home' },
  { index: 'services', label: 'Services' },
  {
    index: 'pathways',
    label: 'Migration Pathways',
    children: [
      { index: 'pathways-overview', label: 'Overview' },
      { index: 'pathways-skilled', label: 'Skilled Migration' },
    ],
  },
  { index: 'stories', label: 'Success Stories' },
  { index: 'resources', label: 'Resources' },
  { index: 'contact', label: 'Contact' },
];

const viewportWidth = ref(typeof window !== 'undefined' ? window.innerWidth : 1200);
const isMobileNavOpen = ref(false);

const updateViewport = () => {
  if (typeof window === 'undefined') {
    return;
  }
  viewportWidth.value = window.innerWidth;
  if (window.innerWidth >= 992) {
    isMobileNavOpen.value = false;
    isSearchExpanded.value = false;
  }
};

const isMobile = computed(() => viewportWidth.value < 992);

onMounted(() => {
  updateViewport();
  if (typeof window !== 'undefined') {
    window.addEventListener('resize', updateViewport);
  }
});

onBeforeUnmount(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('resize', updateViewport);
  }
});

const openMobileNav = () => {
  isMobileNavOpen.value = true;
};

const closeMobileNav = () => {
  isMobileNavOpen.value = false;
};

const toggleSearch = () => {
  if (!isMobile.value) {
    return;
  }
  isSearchExpanded.value = !isSearchExpanded.value;
};

const handleMenuSelect = (index) => {
  activeMenu.value = index;
  if (isMobile.value) {
    closeMobileNav();
    isSearchExpanded.value = false;
  }
};
</script>

<template>
  <div class="page-frame">
    <header class="global-header">
      <div class="header-left">
        <el-button
          v-if="isMobile"
          class="mobile-menu-button"
          :icon="Menu"
          circle
          type="primary"
          aria-label="Open navigation"
          @click="openMobileNav"
        />
        <span class="header-title">SIMON Migration & Education</span>
        <el-tag type="info" effect="plain">Preview</el-tag>
      </div>
      <div class="header-actions">
        <el-input
          v-if="!isMobile || isSearchExpanded"
          v-model="headerSearch"
          class="header-search"
          placeholder="Search pathways or services"
          :prefix-icon="Search"
          clearable
        />
        <el-button
          v-if="isMobile"
          class="header-icon-button"
          :icon="isSearchExpanded ? Close : Search"
          circle
          type="primary"
          aria-label="Toggle search"
          @click="toggleSearch"
        />
        <div v-if="!isMobile" class="header-actions-desktop">
          <el-switch
            v-model="darkMode"
            class="header-switch"
            active-text="Dark"
            inactive-text="Light"
          />
          <el-badge :value="notificationCount" class="header-badge">
            <el-button :icon="Bell" circle />
          </el-badge>
          <el-button :icon="Setting" circle />
          <el-dropdown class="header-dropdown">
            <span class="header-avatar" role="button">
              <el-avatar :icon="UserFilled" />
              <span class="header-avatar-text">
                <span class="header-avatar-name">{{ headerUser }}</span>
                <span class="header-avatar-role">Personalise dashboard</span>
              </span>
              <el-icon><ArrowDown /></el-icon>
            </span>
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item>Account Centre</el-dropdown-item>
                <el-dropdown-item>Preference Settings</el-dropdown-item>
                <el-dropdown-item divided>Sign Out</el-dropdown-item>
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </div>
        <el-popover
          v-else
          placement="bottom-end"
          trigger="click"
          popper-class="header-actions-popover"
        >
          <template #reference>
            <el-button
              :icon="MoreFilled"
              circle
              class="header-icon-button"
              aria-label="Open quick actions"
            />
          </template>
          <div class="mobile-actions">
            <div class="mobile-action-row">
              <span class="mobile-action-label">Theme</span>
              <el-switch
                v-model="darkMode"
                class="header-switch"
                active-text="Dark"
                inactive-text="Light"
              />
            </div>
            <el-badge :value="notificationCount" class="mobile-action-badge">
              <el-button :icon="Bell" class="mobile-action-button" type="primary">Notifications</el-button>
            </el-badge>
            <el-button :icon="Setting" class="mobile-action-button" type="info" plain>Preferences</el-button>
            <el-dropdown class="mobile-action-dropdown" trigger="click">
              <span class="mobile-action-user" role="button">
                <el-avatar :icon="UserFilled" />
                <span class="mobile-action-user-text">
                  <span class="mobile-action-user-name">{{ headerUser }}</span>
                  <span class="mobile-action-user-role">Personalise dashboard</span>
                </span>
                <el-icon><ArrowDown /></el-icon>
              </span>
              <template #dropdown>
                <el-dropdown-menu>
                  <el-dropdown-item>Account Centre</el-dropdown-item>
                  <el-dropdown-item>Preference Settings</el-dropdown-item>
                  <el-dropdown-item divided>Sign Out</el-dropdown-item>
                </el-dropdown-menu>
              </template>
            </el-dropdown>
          </div>
        </el-popover>
      </div>
    </header>
    <el-drawer
      v-if="isMobile"
      v-model="isMobileNavOpen"
      direction="ltr"
      size="80%"
      :with-header="false"
      custom-class="mobile-nav-drawer"
    >
      <div class="mobile-nav-content">
        <div class="mobile-nav-header">
          <span class="mobile-nav-title">Navigate</span>
          <el-button
            :icon="Close"
            circle
            aria-label="Close navigation"
            @click="closeMobileNav"
          />
        </div>
        <el-menu
          class="nav-menu mobile-nav-menu"
          mode="vertical"
          :default-active="activeMenu"
          :ellipsis="false"
          @select="handleMenuSelect"
        >
          <template v-for="item in menuItems" :key="item.index">
            <el-sub-menu
              v-if="item.children"
              :index="item.index"
            >
              <template #title>{{ item.label }}</template>
              <el-menu-item
                v-for="child in item.children"
                :key="child.index"
                :index="child.index"
              >
                {{ child.label }}
              </el-menu-item>
            </el-sub-menu>
            <el-menu-item v-else :index="item.index">
              {{ item.label }}
            </el-menu-item>
          </template>
        </el-menu>
      </div>
    </el-drawer>
    <el-container class="app-shell">
      <el-aside v-if="!isMobile" width="280px" class="app-aside">
        <!-- <div class="brand">
          <span class="brand-title">SIMON</span>
          <span class="brand-subtitle">Study Abroad | Migration | Career Launch</span>
        </div> -->
        <el-menu
          class="nav-menu"
          mode="vertical"
          :default-active="activeMenu"
          :default-openeds="[]"
          :ellipsis="false"
          @select="handleMenuSelect"
        >
          <template v-for="item in menuItems" :key="item.index">
            <el-sub-menu
              v-if="item.children"
              :index="item.index"
            >
              <template #title>{{ item.label }}</template>
              <el-menu-item
                v-for="child in item.children"
                :key="child.index"
                :index="child.index"
              >
                {{ child.label }}
              </el-menu-item>
            </el-sub-menu>
            <el-menu-item v-else :index="item.index">
              {{ item.label }}
            </el-menu-item>
          </template>
        </el-menu>
        <!-- <div class="aside-footer">
          <el-button type="primary" class="cta-button">Book a Consultation</el-button>
        </div> -->
      </el-aside>
      <el-container class="content-area">
        <el-main class="app-main" id="content-scroll">
          <HomeSection v-if="activeMenu === 'home'" />
          <ServicesSection v-else-if="activeMenu === 'services'" />
          <PathwaysSection v-else-if="activeMenu === 'pathways-overview'" />
          <SkilledMigrationSection v-else-if="activeMenu === 'pathways-skilled'" />
          <StoriesSection v-else-if="activeMenu === 'stories'" />
          <ResourcesSection v-else-if="activeMenu === 'resources'" />
          <ContactSection v-else-if="activeMenu === 'contact'" />
        </el-main>

        <el-footer class="app-footer">
          <div>
            <span>&copy; {{ currentYear }} SIMON Migration & Education. All rights reserved.</span>
          </div>
        </el-footer>
      </el-container>
    </el-container>
  </div>
  <el-backtop :right="32" :bottom="32" target="#content-scroll" />
</template>

<style scoped>
.page-frame {
  background: #f5f7fa;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.global-header {
  position: sticky;
  top: 0;
  z-index: 20;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 16px 32px;
  background: #ffffff;
  box-shadow: 0 12px 28px rgba(31, 45, 61, 0.12);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.header-title {
  font-size: 1.25rem;
  font-weight: 600;
  color: #1f2d3d;
  letter-spacing: 0.3px;
}

.mobile-menu-button {
  display: none;
}

.mobile-nav-content {
  display: flex;
  flex-direction: column;
  height: 100%;
  gap: 16px;
}

.mobile-nav-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.mobile-nav-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: #1f2d3d;
}

.mobile-nav-menu {
  flex: 1;
  overflow-y: auto;
  padding-bottom: 8px;
}

.mobile-nav-drawer .el-drawer__body {
  padding: 16px 20px 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.header-search {
  width: 280px;
}

.header-switch :deep(.el-switch__label) {
  color: #748a9d;
}

.header-badge {
  line-height: 0;
}

.header-avatar {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  color: #1f2d3d;
}

.header-avatar-text {
  display: flex;
  flex-direction: column;
  line-height: 1.2;
}

.header-avatar-name {
  font-weight: 600;
}

.header-avatar-role {
  font-size: 0.75rem;
  color: #748a9d;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.header-actions-desktop {
  display: flex;
  align-items: center;
  gap: 16px;
}

.header-search {
  width: 280px;
  max-width: 100%;
}

.header-icon-button {
  min-width: 44px;
  height: 44px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.header-actions-popover {
  padding: 16px !important;
  width: 260px;
  max-width: calc(100vw - 40px);
}

.mobile-actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.mobile-action-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.mobile-action-label {
  font-size: 0.95rem;
  color: #4c5a6a;
}

.mobile-action-button {
  width: 100%;
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  gap: 8px;
}

.mobile-actions :deep(.el-button) {
  gap: 8px;
}

.mobile-action-badge {
  width: 100%;
}

.mobile-action-badge :deep(.el-button) {
  width: 100%;
  justify-content: flex-start;
}

.mobile-action-dropdown {
  width: 100%;
}

.mobile-action-user {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  width: 100%;
  padding: 10px 12px;
  border-radius: 12px;
  background: #f5f7fa;
  color: #1f2d3d;
}

.mobile-action-user-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
  flex: 1;
}

.mobile-action-user-name {
  font-weight: 600;
}

.mobile-action-user-role {
  font-size: 0.85rem;
  color: #748a9d;
}



.app-shell {
  flex: 1;
  display: flex;
  min-height: 0;
  padding: 32px;
  gap: 24px;
}

.app-aside {
  position: sticky;
  top: 32px;
  height: 512px;
  display: flex;
  flex-direction: column;
  gap: 32px;
  padding: 32px 24px;
  background: #ffffff;
  border-radius: 20px;
  border: 1px solid #e4e7ed;
  box-sizing: border-box;
  box-shadow: 0 18px 30px rgba(31, 45, 61, 0.04);
}

.brand {
  display: flex;
  flex-direction: column;
  gap: 4px;
  line-height: 1.2;
}

.brand-title {
  font-size: 1.6rem;
  font-weight: 700;
  color: #1f2d3d;
}

.brand-subtitle {
  font-size: 0.875rem;
  color: #748a9d;
}

.nav-menu {
  flex: 1;
  border-right: none;
  background: transparent;
  padding: 0;
}

:deep(.nav-menu .el-menu-item),
:deep(.nav-menu .el-sub-menu__title) {
  height: 40px;
  line-height: 36px;
  border-radius: 12px;
  margin-bottom: 8px;
  font-size: 1rem;
  transition: all 0.25s ease;
}

:deep(.nav-menu .el-menu-item.is-active) {
  background: rgba(64, 158, 255, 0.12);
  color: #409eff;
}

:deep(.menu-sub-active > .el-sub-menu__title) {
  background: rgba(64, 158, 255, 0.12);
  color: #409eff;
}

:deep(.nav-menu .el-menu-item:hover),
:deep(.nav-menu .el-sub-menu__title:hover) {
  background: rgba(64, 158, 255, 0.08);
}

.aside-footer {
  margin-top: auto;
}

.cta-button {
  width: 100%;
  white-space: nowrap;
}

.content-area {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.app-main {
  flex: 1;
  padding: 40px 48px;
  overflow-y: auto;
  box-sizing: border-box;
}

.app-footer {
  background: linear-gradient(135deg, #d4d1d1 0%, #8b8a8a 100%);
  color: #00060c;
  padding: 24px 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 20px;
  margin-top: 24px;
}

@media (max-width: 1280px) {
  .header-search {
    width: 220px;
  }
}

@media (max-width: 1024px) {
  .mobile-menu-button {
    display: inline-flex;
  }

  .global-header {
    flex-wrap: wrap;
    align-items: center;
    padding: 16px 20px;
    gap: 12px;
  }

  .header-left {
    width: 100%;
    justify-content: space-between;
  }

  .header-actions {
    width: 100%;
    justify-content: space-between;
  }

  .header-search {
    flex: 1 1 auto;
  }

  .app-shell {
    flex-direction: column;
    padding: 24px 20px;
  }

  .app-aside {
    display: none;
  }

  .content-area {
    width: 100%;
  }

  .app-main {
    padding: 24px 20px;
    overflow: visible;
  }

  .app-footer {
    margin-top: 16px;
  }
}</style>















