<template>
<div class="gap-4 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 2xl:grid-cols-4">
  <div class="mb-4" v-for="(item, i) of detail" :key="i">
    <div :class="{hidden: config.hideNovice && item[0] === '100'}">
      <p class="text-center text-gray-600 my-2">{{typeMap.get(item[0])}}</p>
      <pie-chart :i18n="i18n" :data="item" :typeMap="typeMap"></pie-chart>
      <gacha-detail :i18n="i18n" :data="item" :typeMap="typeMap"></gacha-detail>
    </div>
  </div>
</div>
</template>

<script setup>
import PieChart from '../components/PieChart.vue'
import GachaDetail from '../components/GachaDetail.vue'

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
console.log(props.typeMap)
console.log(props.detail)
</script>