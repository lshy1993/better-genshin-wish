<template>
<div>
  <div class="mb-4">
    <h2 class="text-xl font-semibold">{{ viewText.statistics }}</h2>
  </div>

  <div v-if="detail && detail.size > 0">
    <!-- 角色统计 -->
    <div v-if="charactersData.length > 0" class="mb-8">
      <h3 class="text-lg font-semibold mb-4 text-gray-700">{{ text.character }}</h3>
      <div class="flex flex-wrap gap-4">
        <div 
          v-for="item in charactersData" 
          :key="item.name"
          class="relative bg-gradient-to-br from-yellow-100 to-yellow-50 border-2 border-yellow-400 rounded-lg p-4 w-32 h-32 flex flex-col items-center justify-center shadow-md hover:shadow-lg transition-shadow">
          <!-- 数量标签 -->
          <div class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full w-8 h-8 flex items-center justify-center font-bold text-sm shadow-md">
            {{ item.count }}
          </div>
          <!-- 角色名称 -->
          <div class="text-center">
            <div class="text-3xl mb-2">⭐</div>
            <div class="text-sm font-semibold text-gray-800 break-words">{{ item.name }}</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 武器统计 -->
    <div v-if="weaponsData.length > 0">
      <h3 class="text-lg font-semibold mb-4 text-gray-700">{{ text.weapon }}</h3>
      <div class="flex flex-wrap gap-4">
        <div 
          v-for="item in weaponsData" 
          :key="item.name"
          class="relative bg-gradient-to-br from-purple-100 to-purple-50 border-2 border-purple-400 rounded-lg p-4 w-32 h-32 flex flex-col items-center justify-center shadow-md hover:shadow-lg transition-shadow">
          <!-- 数量标签 -->
          <div class="absolute -top-2 -right-2 bg-red-500 text-white rounded-full w-8 h-8 flex items-center justify-center font-bold text-sm shadow-md">
            {{ item.count }}
          </div>
          <!-- 武器名称 -->
          <div class="text-center">
            <div class="text-3xl mb-2">⚔️</div>
            <div class="text-sm font-semibold text-gray-800 break-words">{{ item.name }}</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 无数据提示 -->
    <div v-if="charactersData.length === 0 && weaponsData.length === 0" class="text-center text-gray-500 py-8">
      {{ text.noData }}
    </div>
  </div>
  <div v-else class="text-center text-gray-500 py-8">
    {{ text.noData }}
  </div>
</div>
</template>

<script setup>
import { computed } from 'vue'

// 定义接收的 props
const props = defineProps({
  detail: {
    type: Map,
    required: true
  },
  typeMap: {
    type: Map,
    required: true
  },
  i18n: {
    type: Object,
    required: true
  },
  config: {
    type: Object,
    required: true
  }
})

const text = computed(() => props.i18n.ui.data)
const viewText = computed(() => props.i18n.ui.view)

// 角色统计数据（合并所有卡池，按数量降序排列）
const charactersData = computed(() => {
  if (!props.detail || props.detail.size === 0) {
    return []
  }
  
  // 合并所有卡池的角色数据
  const mergedChar5Map = new Map()
  
  for (let [poolKey, poolData] of props.detail) {
    if (poolData.char5) {
      for (let [name, count] of poolData.char5) {
        if (mergedChar5Map.has(name)) {
          mergedChar5Map.set(name, mergedChar5Map.get(name) + count)
        } else {
          mergedChar5Map.set(name, count)
        }
      }
    }
  }
  
  const dataArray = Array.from(mergedChar5Map.entries()).map(([name, count]) => ({
    name,
    count
  }))
  
  // 按数量降序排列
  return dataArray.sort((a, b) => b.count - a.count)
})

// 武器统计数据（合并所有卡池，按数量降序排列）
const weaponsData = computed(() => {
  if (!props.detail || props.detail.size === 0) {
    return []
  }
  
  // 合并所有卡池的武器数据
  const mergedWeapon5Map = new Map()
  
  for (let [poolKey, poolData] of props.detail) {
    if (poolData.weapon5) {
      for (let [name, count] of poolData.weapon5) {
        if (mergedWeapon5Map.has(name)) {
          mergedWeapon5Map.set(name, mergedWeapon5Map.get(name) + count)
        } else {
          mergedWeapon5Map.set(name, count)
        }
      }
    }
  }
  
  const dataArray = Array.from(mergedWeapon5Map.entries()).map(([name, count]) => ({
    name,
    count
  }))
  
  // 按数量降序排列
  return dataArray.sort((a, b) => b.count - a.count)
})
</script>

