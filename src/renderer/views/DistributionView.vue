<template>
<div>
  <div class="mb-4 flex items-center gap-4">
    <h2 class="text-xl font-semibold">{{ viewText.distribution }}</h2>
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
  <DistributionChart v-if="currentPoolData" :data="currentPoolData" :i18n="i18n" :gacha-type="selectedPool"></DistributionChart>
</div>
</template>

<script setup>
import { ref, computed } from 'vue'
import DistributionChart from '../components/DistributionChart.vue'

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

const viewText = computed(() => props.i18n.ui.view)

// 当前选中的卡池索引（默认选择第一个卡池）
const selectedPool = ref(Array.from(props.detail.keys())[0])

// 当前选中卡池的数据
const currentPoolData = computed(() => {
  if (props.detail && selectedPool.value) {
    const data = props.detail.get(selectedPool.value)
    return data || null
  }
  return null
})
</script>