<template>
  <div class="about">
    <h2>关于</h2>
    <p>MyHome 是一个现代化的 Vue 前端项目模板。</p>
    <h3>特性</h3>
    <ul>
      <li>✨ Vue 3 Composition API</li>
      <li>⚡️ Vite 极速开发体验</li>
      <li>🛣️ Vue Router 路由管理</li>
      <li>📦 Pinia 状态管理</li>
      <li>🎨 Sass 样式预处理</li>
      <li>🔍 ESLint 代码检查</li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'About',
}
</script>

<style scoped>
.about {
  max-width: 600px;
  margin: 0 auto;
}

h3 {
  margin-top: 20px;
}

ul {
  text-align: left;
  font-size: 16px;
  line-height: 2;
}
</style>
