<template>
  <div class="global-footer" v-show="!isFirstSlide">
    <div>Speaker: Abdul Owhab</div> 
    <div>Idea to Ship - Agentic Software Engineering</div>
    <div>Organized By: Coder71 Limited</div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const nav = useNav()
const isFirstSlide = computed(() => nav.currentPage.value === 1)
</script>

<style scoped>
.global-footer {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 4px 24px;
  font-size: 11px;
  color: #6b7280;
  background: rgba(17, 24, 39, 0.85);
  z-index: 10;
  pointer-events: none;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
</style>
