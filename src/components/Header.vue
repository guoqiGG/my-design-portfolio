<template>
  <header class="header">
    <div class="container mx-auto px-4 py-4">
      <div class="flex items-center justify-between">
        <!-- Logo和网站名称 -->
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-full bg-gradient-to-r from-blue-400 to-cyan-300 flex items-center justify-center">
            <span class="text-white font-bold text-xl">Z</span>
          </div>
          <h1 class="text-xl font-bold text-white">Design Portfolio</h1>
        </div>
        
        <!-- 导航链接 - 桌面端 -->
        <nav class="hidden md:flex items-center gap-8">
          <router-link to="/" class="text-gray-300 hover:text-blue-400 transition-colors font-medium">
            首页
          </router-link>
          <router-link to="/about" class="text-gray-300 hover:text-blue-400 transition-colors font-medium">
            关于
          </router-link>
          <router-link to="/projects" class="text-gray-300 hover:text-blue-400 transition-colors font-medium">
            项目
          </router-link>
          <router-link to="/contact" class="text-gray-300 hover:text-blue-400 transition-colors font-medium">
            联系
          </router-link>
        </nav>
        
        <!-- 移动端菜单按钮 -->
        <button class="md:hidden text-white focus:outline-none" @click="toggleMenu">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
      </div>
      
      <!-- 移动端导航菜单 -->
      <div v-if="isMenuOpen" class="md:hidden mt-4 py-4 border-t border-gray-800">
        <nav class="flex flex-col gap-4">
          <router-link to="/" class="text-gray-300 hover:text-blue-400 transition-colors font-medium py-2" @click="toggleMenu">
            首页
          </router-link>
          <router-link to="/about" class="text-gray-300 hover:text-blue-400 transition-colors font-medium py-2" @click="toggleMenu">
            关于
          </router-link>
          <router-link to="/projects" class="text-gray-300 hover:text-blue-400 transition-colors font-medium py-2" @click="toggleMenu">
            项目
          </router-link>
          <router-link to="/contact" class="text-gray-300 hover:text-blue-400 transition-colors font-medium py-2" @click="toggleMenu">
            联系
          </router-link>
        </nav>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref } from 'vue';

// 移动端菜单状态
const isMenuOpen = ref(false);

// 切换菜单显示/隐藏
const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value;
};
</script>

<style scoped>
.header {
  background-color: rgba(10, 10, 10, 0.95);
  backdrop-filter: blur(10px);
  position: sticky;
  top: 0;
  z-index: 100;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}
</style>