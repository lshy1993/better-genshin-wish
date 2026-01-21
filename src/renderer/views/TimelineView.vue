<template>
<div>
  <div class="mb-4 flex items-center gap-4">
    <h2 class="text-xl font-semibold">{{ viewText.timeline }}</h2>
    <el-select v-model="selectedPool" placeholder="选择卡池" class="w-48">
      <el-option
          v-for="(item, i) of detail"
          :key="i"
          :label="typeMap.get(item[0])"
          :value="item[0]"
          :disabled="config.hideNovice && item[0] === '100'">
      </el-option>
    </el-select>
  </div>
  <!-- 当前抽卡进度柱状图 -->
  <div v-if="currentPoolData && currentPoolData.countMio > 0" class="mb-6 p-4 bg-gradient-to-r from-blue-50 to-purple-50 rounded-lg border border-gray-200">
    <div class="flex items-center justify-between mb-2">
      <span class="text-sm font-medium text-gray-700">{{ text.currentProgress }}</span>
      <span class="text-lg font-bold" :style="{ color: getProgressColor(currentPoolData.countMio) }">
        {{ currentPoolData.countMio }} / {{ getHardPity() }} {{ text.wish }}
      </span>
    </div>
    <div class="relative w-full h-8 bg-gray-200 rounded-full overflow-hidden">
      <div 
        class="absolute left-0 top-0 h-full transition-all duration-300 flex items-center justify-center text-white font-semibold text-sm"
        :style="{ 
          width: `${Math.min((currentPoolData.countMio / getHardPity()) * 100, 100)}%`,
          background: `linear-gradient(to right, #22c55e, ${getProgressColor(currentPoolData.countMio)})`
        }">
        <span v-if="currentPoolData.countMio >= 10">{{ currentPoolData.countMio }}</span>
      </div>
    </div>
    <div class="flex justify-between text-xs text-gray-500 mt-1">
      <span>0</span>
      <span>{{ getHardPity() }}</span>
    </div>
  </div>
  <!-- <pre>{{ JSON.stringify(currentPoolData, null, 2) }}</pre> -->
  <BarChart v-if="currentPoolData" :data="currentPoolData" :i18n="i18n" :gacha-type="selectedPool"></BarChart>
</div>
</template>

<script setup>
import { ref, computed } from 'vue'
import BarChart from '../components/BarChart.vue'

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

// 根据卡池类型获取硬保底数值
const getHardPity = () => {
  // 302是武器池，硬保底80抽
  if (selectedPool.value === '302') {
    return 80;
  }
  // 角色池和其他池子都是90抽
  return 90;
}

// 根据抽数计算渐变色
const getProgressColor = (count) => {
  const maxPity = getHardPity();
  const ratio = Math.min(count / maxPity, 1)
  // 从绿色(#22c55e)渐变到红色(#dc2626)
  // 使用HSL: 绿色hue=142, 红色hue=0
  const hue = 142 - (ratio * 142) // 从142度渐变到0度
  const saturation = 70 + (ratio * 10) // 饱和度从70%到80%
  const lightness = 55 - (ratio * 15) // 亮度从55%到40%
  return `hsl(${hue}, ${saturation}%, ${lightness}%)`
}

// 当前选中的卡池索引（默认选择第一个卡池）
const selectedPool = ref(Array.from(props.detail.keys())[0])

// 当前选中卡池的数据
const currentPoolData = computed(() => {
  if (props.detail && selectedPool.value) {
    // Map 用 .get() 方法获取值
    const data = props.detail.get(selectedPool.value)
    console.log('当前选中卡池数据:', data)
    
    // 直接返回 data 对象
    return data || null
  }
  return null
})
</script>