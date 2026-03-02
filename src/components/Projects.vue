<template>
  <section class="projects">
    <div class="container mx-auto px-4 py-16">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold mb-4 bg-gradient-to-r from-blue-400 to-cyan-300 bg-clip-text text-transparent">
          我的项目
        </h2>
        <p class="text-gray-400 max-w-2xl mx-auto">
          这里展示了我近期完成的一些设计项目，涵盖UI/UX设计、网页设计等多个领域
        </p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <!-- 项目卡片 1 -->
        <router-link to="/projects/1" class="project-card group block">
          <div class="relative overflow-hidden rounded-xl mb-4">
            <img 
              src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=modern%20web%20design%20project%20screenshot%20dark%20theme&image_size=landscape_16_9" 
              alt="项目截图" 
              class="w-full h-48 object-cover transition-transform duration-500 group-hover:scale-105"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end">
              <div class="p-4">
                <span class="text-white text-sm">查看详情</span>
              </div>
            </div>
          </div>
          <h3 class="text-xl font-semibold mb-2 text-white">电商网站设计</h3>
          <p class="text-gray-400 mb-4">现代化电商平台设计，注重用户体验和视觉效果，提升转化率</p>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">Vue 3</span>
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">TypeScript</span>
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">Tailwind CSS</span>
          </div>
        </router-link>
        
        <!-- 项目卡片 2 -->
        <router-link to="/projects/2" class="project-card group block">
          <div class="relative overflow-hidden rounded-xl mb-4">
            <img 
              src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=mobile%20app%20ui%20design%20dark%20theme&image_size=landscape_16_9" 
              alt="项目截图" 
              class="w-full h-48 object-cover transition-transform duration-500 group-hover:scale-105"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end">
              <div class="p-4">
                <span class="text-white text-sm">查看详情</span>
              </div>
            </div>
          </div>
          <h3 class="text-xl font-semibold mb-2 text-white">移动应用UI设计</h3>
          <p class="text-gray-400 mb-4">简洁美观的移动应用界面设计，提供流畅的用户体验</p>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">Figma</span>
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">UI/UX</span>
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">Mobile</span>
          </div>
        </router-link>
        
        <!-- 项目卡片 3 -->
        <router-link to="/projects/3" class="project-card group block">
          <div class="relative overflow-hidden rounded-xl mb-4">
            <img 
              src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=dashboard%20design%20dark%20theme%20data%20visualization&image_size=landscape_16_9" 
              alt="项目截图" 
              class="w-full h-48 object-cover transition-transform duration-500 group-hover:scale-105"
              loading="lazy"
            />
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end">
              <div class="p-4">
                <span class="text-white text-sm">查看详情</span>
              </div>
            </div>
          </div>
          <h3 class="text-xl font-semibold mb-2 text-white">数据仪表盘设计</h3>
          <p class="text-gray-400 mb-4">数据可视化仪表盘设计，清晰展示关键指标和趋势</p>
          <div class="flex flex-wrap gap-2">
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">React</span>
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">D3.js</span>
            <span class="px-3 py-1 bg-gray-800 text-gray-300 text-xs rounded-full">TypeScript</span>
          </div>
        </router-link>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
// Projects组件 - 展示项目列表
</script>

<style scoped>
.projects {
  background-color: #0a0a0a;
}

.project-card {
  background-color: #1a1a1a;
  border-radius: 12px;
  padding: 1.5rem;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.3);
}
</style>