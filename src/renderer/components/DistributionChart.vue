<template>
  <div class="chart mb-2 relative" style="height: auto; min-height: 400px;">
    <div ref="chart" style="width: 100%; height: 100%;"></div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUpdated, computed } from "vue";
import { use, init } from "echarts/core";
import {
  TitleComponent,
  TooltipComponent,
  GridComponent,
  LegendComponent,
} from "echarts/components";
import { BarChart } from "echarts/charts";
import { CanvasRenderer } from "echarts/renderers";
import throttle from "lodash-es/throttle";

use([
  TitleComponent,
  TooltipComponent,
  GridComponent,
  LegendComponent,
  BarChart,
  CanvasRenderer,
]);

const props = defineProps({
  data: Object,
  i18n: Object,
  gachaType: String,
});

const text = computed(() => props.i18n.ui.data);

const chart = ref(null);

const parseData = (detail) => {
  // 安全检查
  if (!detail || !detail.ssrPos || detail.ssrPos.length === 0) {
    console.warn('DistributionChart: No ssrPos data');
    return {
      distribution: new Map(),
      hasData: false
    };
  }
  
  // 统计各个抽数的出现次数
  const distributionMap = new Map();
  
  detail.ssrPos.forEach(item => {
    const pulls = item[1]; // 抽数
    if (distributionMap.has(pulls)) {
      distributionMap.set(pulls, distributionMap.get(pulls) + 1);
    } else {
      distributionMap.set(pulls, 1);
    }
  });
  
  return {
    distribution: distributionMap,
    hasData: distributionMap.size > 0
  };
};

let distributionChart = null;
const updateChart = throttle(() => {
  if (!distributionChart) {
    distributionChart = init(chart.value);
  }

  if (!props.data) {
    console.warn('DistributionChart: No data available');
    return;
  }

  const chartData = parseData(props.data);

  if (!chartData.hasData) {
    const option = {
      title: {
        text: text.value.noData,
        left: "center",
        top: "center",
        textStyle: {
          color: "#999",
          fontSize: 14,
        },
      },
    };
    distributionChart.setOption(option);
    return;
  }

  // 创建1-90抽的完整数据数组
  const pulls = [];
  const counts = [];
  
  for (let i = 1; i <= 90; i++) {
    pulls.push(i);
    counts.push(chartData.distribution.get(i) || 0);
  }

  // 设置固定高度
  chart.value.style.height = '400px';

  const option = {
    tooltip: {
      trigger: "axis",
      axisPointer: {
        type: "shadow",
      },
      formatter: (params) => {
        const pulls = params[0].name;
        const count = params[0].value;
        return `${pulls}抽: ${count}次`;
      },
    },
    grid: {
      left: "3%",
      right: "3%",
      bottom: "1%",
      top: "1%",
      containLabel: true,
      borderWidth: 0,
    },
    xAxis: {
      type: "category",
      data: pulls,
      axisLabel: {
        interval: 'auto',
        fontSize: 12,
        rotate: 0,
      },
      name: props.i18n.ui.data.gapCount || "抽数",
      nameLocation: "middle",
      nameGap: 25,
    },
    yAxis: {
      type: "value",
      name: "次数",
      nameLocation: "middle",
      nameGap: 30,
      minInterval: 1,
    },
    series: [
      {
        name: "次数",
        type: "bar",
        itemStyle: {
          color: '#5470c6',
        },
        label: {
          show: false,
        },
        data: counts,
      },
    ],
  };

  distributionChart.setOption(option);
  distributionChart.resize();
}, 1000);

onUpdated(() => {
  updateChart();
});

onMounted(() => {
  updateChart();
  window.addEventListener("resize", updateChart);
});
</script>
