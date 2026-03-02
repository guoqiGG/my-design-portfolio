<template>
  <section class="hero">
    <div class="container mx-auto px-4 py-16 md:py-24">
      <div class="flex flex-col items-center text-center">
        <!-- 头像 -->
        <div class="relative mb-8">
          <div class="w-32 h-32 md:w-40 md:h-40 rounded-full overflow-hidden border-4 border-white/10 shadow-lg">
            <img 
              src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=professional%20avatar%20of%20a%20designer%20with%20glasses%20and%20modern%20style&image_size=square_hd" 
              alt="设计师头像" 
              class="w-full h-full object-cover"
              loading="lazy"
            />
          </div>
          <div class="absolute -bottom-2 -right-2 w-12 h-12 md:w-16 md:h-16 bg-gradient-to-r from-blue-400 to-cyan-300 rounded-full flex items-center justify-center shadow-lg">
            <span class="text-white font-bold text-sm md:text-base">UI/UX</span>
          </div>
        </div>
        
        <!-- 大标题 -->
        <h1 class="text-4xl md:text-6xl font-bold mb-4 bg-gradient-to-r from-blue-400 to-cyan-300 bg-clip-text text-transparent">
          你好，我是一名设计师
        </h1>
        
        <!-- 简介 -->
        <p class="text-lg md:text-xl text-gray-300 max-w-2xl mb-8">
          专注于用户界面设计和用户体验，致力于创造美观、实用且具有创新性的数字产品
        </p>
        
        <!-- 按钮 -->
        <div class="flex flex-col sm:flex-row gap-4">
          <router-link to="/projects" class="px-8 py-3 bg-gradient-to-r from-blue-500 to-cyan-400 text-white font-medium rounded-full hover:opacity-90 transition-opacity text-center">
            查看作品
          </router-link>
          <router-link to="/contact" class="px-8 py-3 border border-white/20 text-white font-medium rounded-full hover:bg-white/10 transition-colors text-center">
            联系我
          </router-link>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
// Hero组件 - 包含大标题、简介和头像
</script>

<style scoped>
.hero {
  background-color: #0a0a0a;
  min-height: 80vh;
  display: flex;
  align-items: center;
}
</style>