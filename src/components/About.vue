<template>
  <section class="about">
    <div class="container mx-auto px-4 py-16">
      <div class="text-center mb-12">
        <h2 class="text-3xl md:text-4xl font-bold mb-4 bg-gradient-to-r from-blue-400 to-cyan-300 bg-clip-text text-transparent">
          关于我
        </h2>
        <p class="text-gray-400 max-w-2xl mx-auto">
          了解我的背景、技能和专业经验
        </p>
      </div>
      
      <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
        <!-- 左侧：头像和基本信息 -->
        <div class="flex flex-col items-center">
          <div class="w-48 h-48 rounded-full overflow-hidden border-4 border-white/10 shadow-lg mb-6">
            <img 
              src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=professional%20portrait%20of%20a%20designer%20with%20modern%20style&image_size=square_hd" 
              alt="个人头像" 
              class="w-full h-full object-cover"
              loading="lazy"
            />
          </div>
          <h3 class="text-2xl font-bold text-white mb-2">张三</h3>
          <p class="text-gray-400 mb-6">UI/UX 设计师</p>
          
          <!-- 联系方式 -->
          <div class="w-full max-w-xs">
            <div class="flex items-center mb-4">
              <div class="w-10 h-10 rounded-full bg-gray-800 flex items-center justify-center mr-4">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-blue-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
                </svg>
              </div>
              <a href="mailto:zhangsan@qq.com" class="text-gray-300 hover:text-blue-400 transition-colors">zhangsan@qq.com</a>
            </div>
            <div class="flex items-center">
              <div class="w-10 h-10 rounded-full bg-gray-800 flex items-center justify-center mr-4">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-blue-400" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                </svg>
              </div>
              <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="text-gray-300 hover:text-blue-400 transition-colors">github.com/zhangsan</a>
            </div>
          </div>
        </div>
        
        <!-- 右侧：个人介绍和技能 -->
        <div>
          <!-- 个人介绍 -->
          <div class="mb-8">
            <h3 class="text-xl font-semibold mb-4 text-white">个人介绍</h3>
            <p class="text-gray-400 mb-4">
              我是一名专注于UI/UX设计的设计师，拥有5年的专业经验。我热爱创造美观、实用且具有创新性的数字产品，注重用户体验和视觉效果的完美结合。
            </p>
            <p class="text-gray-400">
              我擅长使用现代设计工具和技术，能够将复杂的问题转化为简洁明了的设计解决方案。我相信好的设计应该既美观又实用，能够为用户带来愉悦的体验。
            </p>
          </div>
          
          <!-- 掌握技能 -->
          <div>
            <h3 class="text-xl font-semibold mb-4 text-white">掌握技能</h3>
            <div class="grid grid-cols-2 gap-4">
              <div class="skill-item">
                <div class="flex justify-between mb-1">
                  <span class="text-gray-300">UI设计</span>
                  <span class="text-gray-400">95%</span>
                </div>
                <div class="w-full bg-gray-800 rounded-full h-2">
                  <div class="bg-gradient-to-r from-blue-400 to-cyan-300 h-2 rounded-full" style="width: 95%"></div>
                </div>
              </div>
              <div class="skill-item">
                <div class="flex justify-between mb-1">
                  <span class="text-gray-300">UX设计</span>
                  <span class="text-gray-400">90%</span>
                </div>
                <div class="w-full bg-gray-800 rounded-full h-2">
                  <div class="bg-gradient-to-r from-blue-400 to-cyan-300 h-2 rounded-full" style="width: 90%"></div>
                </div>
              </div>
              <div class="skill-item">
                <div class="flex justify-between mb-1">
                  <span class="text-gray-300">Figma</span>
                  <span class="text-gray-400">98%</span>
                </div>
                <div class="w-full bg-gray-800 rounded-full h-2">
                  <div class="bg-gradient-to-r from-blue-400 to-cyan-300 h-2 rounded-full" style="width: 98%"></div>
                </div>
              </div>
              <div class="skill-item">
                <div class="flex justify-between mb-1">
                  <span class="text-gray-300">Vue 3</span>
                  <span class="text-gray-400">85%</span>
                </div>
                <div class="w-full bg-gray-800 rounded-full h-2">
                  <div class="bg-gradient-to-r from-blue-400 to-cyan-300 h-2 rounded-full" style="width: 85%"></div>
                </div>
              </div>
              <div class="skill-item">
                <div class="flex justify-between mb-1">
                  <span class="text-gray-300">TypeScript</span>
                  <span class="text-gray-400">80%</span>
                </div>
                <div class="w-full bg-gray-800 rounded-full h-2">
                  <div class="bg-gradient-to-r from-blue-400 to-cyan-300 h-2 rounded-full" style="width: 80%"></div>
                </div>
              </div>
              <div class="skill-item">
                <div class="flex justify-between mb-1">
                  <span class="text-gray-300">Tailwind CSS</span>
                  <span class="text-gray-400">92%</span>
                </div>
                <div class="w-full bg-gray-800 rounded-full h-2">
                  <div class="bg-gradient-to-r from-blue-400 to-cyan-300 h-2 rounded-full" style="width: 92%"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
// About组件 - 展示个人简介
</script>

<style scoped>
.about {
  background-color: #0a0a0a;
}

.skill-item {
  margin-bottom: 1rem;
}
</style>