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

// 根据卡池类型获取软保底阈值
const getSoftPityThreshold = () => {
  // 302是武器池，软保底63抽
  if (props.gachaType === '302') {
    return 63;
  }
  // 角色池和其他池子都是72抽
  return 72;
};

const chart = ref(null);

// 常驻5星角色列表
const permanentCharacters = new Set([
  '七七',
  '迪卢克',
  '莫娜',
  '刻晴',
  '提纳里',
  '琴',
  '迪希雅',
  '梦见月瑞希',
  // 添加其他语言版本的角色名
  'Qiqi', 'Diluc', 'Mona', 'Keqing', 'Tighnari', 'Jean', 'Dehya',
  // 日语
  '七七', 'ディルック', 'モナ', '刻晴', 'ティナリ', 'ジン', 'ディシア',
  // 韩语
  '치치', '다이루크', '모나', '각청', '타이나리', '진', '데히야',
  // 其他可能的翻译
  'Чи-чи', 'Дилюк', 'Кэ Цин', 'Тайнари', 'Дехья'
]);

const parseData = (detail, gachaType) => {
  // 安全检查：确保 detail 存在
  if (!detail) {
    console.warn('BarChart parseData: detail is undefined');
    return {
      names: [],
      pulls: [],
      times: [],
      types: [],
      isLost: []
    };
  }
  
  const text = props.i18n.ui.data;
  
  // 检查 ssrPos 是否存在且有数据
  if (!detail.ssrPos || detail.ssrPos.length === 0) {
    console.warn('BarChart parseData: ssrPos is empty or undefined');
    return {
      names: [],
      pulls: [],
      times: [],
      types: [],
      isLost: []
    };
  }
  
  const ssrData = detail.ssrPos;
  
  // 按时间顺序（数组已经是按时间排序的）
  const names = ssrData.map(item => item[0]); // 角色名称
  const pulls = ssrData.map(item => item[1]); // 抽数
  const times = ssrData.map(item => item[2]); // 时间
  const types = ssrData.map(item => item[3]); // 卡池类型
  
  // 判断是否歪了
  const isLost = ssrData.map(item => {
    const characterName = item[0];
    // 在301和400卡池中，如果角色是常驻角色，就是歪了
    return ['301', '400'].includes(gachaType) && permanentCharacters.has(characterName);
  });
  
  return {
    names,
    pulls,
    times,
    types,
    isLost
  };
};

let barChart = null;
const updateChart = throttle(() => {
  if (!barChart) {
    barChart = init(chart.value);
  }

  // 安全检查：确保 data 存在
  if (!props.data) {
    console.warn('BarChart: No data available');
    return;
  }

  const chartData = parseData(props.data, props.gachaType);
  const colon = props.i18n.symbol.colon;
  
  // 如果没有数据，不渲染图表
  if (chartData.names.length === 0) {
    console.warn('BarChart: No ssrPos data');
    return;
  }
  
  // 根据数据数量动态设置高度
  const height = Math.max(400, chartData.names.length * 30);
  chart.value.style.height = `${height}px`;

  const option = {
    tooltip: {
      trigger: "axis",
      axisPointer: {
        type: "shadow",
      },
      formatter: (params) => {
        const idx = params[0].dataIndex;
        return `${chartData.times[idx]}`;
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
      type: "value",
      name: "",
      axisLine: {
        show: false,
      },
      axisTick: {
        show: false,
      },
      axisLabel: {
        show: false,
      },
      splitLine: {
        show: false,
      },
    },
    yAxis: {
      type: "category",
      data: chartData.names.map((name, idx) => {
        // 判断是否是限定角色：在角色活动祈愿（301）中，且不是歪的（不在常驻角色列表中）
        const isLimited = props.gachaType === '301' && !chartData.isLost[idx];
        return isLimited ? `{bold|${name}}` : name;
      }),
      axisLabel: {
        interval: 0,
        fontSize: 12,
        rich: {
          bold: {
            fontWeight: 'bold',
            fontSize: 12
          }
        }
      },
      inverse: false, // 不反转Y轴，最早的在最下面，最新的在最上面
    },
    series: [
      {
        name: text.value.gapCount,
        type: "bar",
        itemStyle: {
          color: (params) => {
            const threshold = getSoftPityThreshold();
            // 武器池63抽以下绿色，角色池72抽以下绿色
            return chartData.pulls[params.dataIndex] < threshold ? '#16a34a' : '#dc2626';
          },
        },
        label: {
          show: true,
          position: "insideLeft",
          formatter: (params) => {
            const idx = params.dataIndex;
            const pullCount = chartData.pulls[idx];
            const isLost = chartData.isLost[idx];
            // 如果歪了，在数字后面添加"歪"
            return isLost ? `${pullCount}抽 (歪)` : `${pullCount}抽`;
          },
          color: '#fff',
          fontSize: 12
        },
        data: chartData.pulls,
      },
    ],
  };

  barChart.setOption(option);
  barChart.resize();
}, 1000);

onUpdated(() => {
  updateChart();
});

onMounted(() => {
  updateChart();
  window.addEventListener("resize", updateChart);
});
</script>
