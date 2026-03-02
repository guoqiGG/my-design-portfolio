<template>
  <div class="project-detail">
    <div class="container mx-auto px-4 py-16">
      <div class="flex items-center mb-8">
        <router-link to="/projects" class="text-gray-400 hover:text-blue-400 transition-colors mb-4 flex items-center">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
          </svg>
          返回项目列表
        </router-link>
      </div>
      
      <!-- 项目标题和技术栈 -->
      <h1 class="text-3xl md:text-4xl font-bold mb-4 text-white">电商网站设计</h1>
      <div class="flex flex-wrap gap-2 mb-8">
        <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">Vue 3</span>
        <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">TypeScript</span>
        <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">Tailwind CSS</span>
        <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">Element Plus</span>
      </div>
      
      <!-- 项目截图 -->
      <div class="mb-12">
        <img 
          src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=modern%20web%20design%20project%20screenshot%20dark%20theme%20ecommerce&image_size=landscape_16_9" 
          alt="项目截图" 
          class="w-full rounded-xl shadow-lg"
          loading="lazy"
        />
      </div>
      
      <!-- 项目描述 -->
      <div class="max-w-3xl mb-12">
        <h2 class="text-2xl font-semibold mb-4 text-white">项目描述</h2>
        <p class="text-gray-400 mb-4">
          这是一个现代化电商平台设计项目，注重用户体验和视觉效果，旨在提升转化率和用户满意度。项目采用了响应式设计，适配不同屏幕尺寸，确保在移动端和桌面端都能提供良好的用户体验。
        </p>
        <p class="text-gray-400">
          设计过程中，我注重用户流程的优化，通过简化购物流程、提高页面加载速度和增强视觉吸引力，来提升用户的购买意愿和转化率。同时，我还考虑了无障碍设计，确保所有用户都能方便地使用这个平台。
        </p>
      </div>
      
      <!-- 项目特点 -->
      <div class="max-w-3xl mb-12">
        <h2 class="text-2xl font-semibold mb-4 text-white">项目特点</h2>
        <ul class="space-y-4">
          <li class="flex items-start">
            <div class="w-6 h-6 rounded-full bg-blue-500 flex items-center justify-center mr-3 mt-1 flex-shrink-0">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
            </div>
            <span class="text-gray-300">现代化的用户界面设计，采用深色主题和渐变色效果</span>
          </li>
          <li class="flex items-start">
            <div class="w-6 h-6 rounded-full bg-blue-500 flex items-center justify-center mr-3 mt-1 flex-shrink-0">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
            </div>
            <span class="text-gray-300">响应式设计，适配不同屏幕尺寸</span>
          </li>
          <li class="flex items-start">
            <div class="w-6 h-6 rounded-full bg-blue-500 flex items-center justify-center mr-3 mt-1 flex-shrink-0">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
            </div>
            <span class="text-gray-300">优化的用户流程，简化购物体验</span>
          </li>
          <li class="flex items-start">
            <div class="w-6 h-6 rounded-full bg-blue-500 flex items-center justify-center mr-3 mt-1 flex-shrink-0">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
            </div>
            <span class="text-gray-300">高性能的前端架构，确保页面加载速度</span>
          </li>
          <li class="flex items-start">
            <div class="w-6 h-6 rounded-full bg-blue-500 flex items-center justify-center mr-3 mt-1 flex-shrink-0">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
              </svg>
            </div>
            <span class="text-gray-300">无障碍设计，确保所有用户都能方便使用</span>
          </li>
        </ul>
      </div>
      
      <!-- 项目链接 -->
      <div class="max-w-3xl">
        <h2 class="text-2xl font-semibold mb-4 text-white">项目链接</h2>
        <div class="flex flex-wrap gap-4">
          <a href="#" class="px-6 py-3 bg-gray-800 text-white font-medium rounded-lg hover:bg-gray-700 transition-colors flex items-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
            </svg>
            GitHub 仓库
          </a>
          <a href="#" class="px-6 py-3 bg-gradient-to-r from-blue-500 to-cyan-400 text-white font-medium rounded-lg hover:opacity-90 transition-opacity flex items-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4" />
            </svg>
            在线预览
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
// 项目详情页面
</script>

<style scoped>
.project-detail {
  background-color: #0a0a0a;
  min-height: 100vh;
}
</style>