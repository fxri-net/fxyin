<script setup lang="ts">
// 首页右侧卡片：PHP 装配代码片段，展示 KernelBuilder 链式装配与配置取值
</script>

<template>
  <div class="fx-hero-card fx-code">
    <div class="fx-code-tab">index.php</div>
    <pre class="fx-code-body"><code><span class="fx-k">$kernel</span> = <span class="fx-c">KernelBuilder</span>::<span class="fx-f">make</span>()
    -><span class="fx-f">withConfigDir</span>(<span class="fx-s">__DIR__ . '/config'</span>)
    -><span class="fx-f">build</span>();

<span class="fx-k">$config</span> = <span class="fx-k">$kernel</span>-><span class="fx-f">config</span>();</code></pre>
    <p class="fx-code-note">不引入容器、不接管路由，纯静态类随取随用</p>
  </div>
</template>

<style scoped>
.fx-hero-card {
  width: 100%;
  padding: 16px;
  border: 1px solid var(--fx-border, var(--vp-c-divider));
  border-radius: 16px;
  background: var(--fx-bg, var(--vp-c-bg));
  box-shadow: 0 10px 30px var(--fx-shadow, rgba(29, 33, 41, 0.08));
  color: var(--fx-text-1, var(--vp-c-text-1));
  font-size: 13px;
  line-height: 1.5;
}

.fx-code-tab {
  display: inline-block;
  padding: 4px 10px;
  border: 1px solid var(--fx-border, var(--vp-c-divider));
  border-bottom: 0;
  border-radius: 8px 8px 0 0;
  background: var(--fx-bg-alt, var(--vp-c-bg-alt));
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 12px;
  color: var(--fx-text-2, var(--vp-c-text-2));
}

.fx-code-body {
  margin: 0;
  padding: 14px;
  border: 1px solid var(--fx-border, var(--vp-c-divider));
  border-radius: 0 10px 10px 10px;
  background: var(--fx-bg-alt, var(--vp-c-bg-alt));
  overflow-x: auto;
  font-family: var(--vp-font-family-mono, ui-monospace, monospace);
  font-size: 12px;
  line-height: 1.7;
  color: var(--fx-text-1, var(--vp-c-text-1));
}

.fx-k {
  color: var(--fx-accent, var(--vp-c-brand-1));
}

.fx-c {
  color: var(--fx-text-1, var(--vp-c-text-1));
  font-weight: 600;
}

.fx-f {
  color: var(--fx-accent-strong, var(--vp-c-brand-2));
}

.fx-s {
  color: var(--fx-text-2, var(--vp-c-text-2));
}

.fx-code-note {
  margin: 12px 0 0;
  font-size: 12px;
  color: var(--fx-text-3, var(--vp-c-text-3));
}
</style>
