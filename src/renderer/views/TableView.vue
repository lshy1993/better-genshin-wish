<template>
<div>
  <div class="mb-4 flex items-center gap-4">
    <h2 class="text-xl font-semibold">{{ viewText.table }}</h2>
    <el-select v-model="selectedPool" @change="resetPage" placeholder="选择卡池" class="w-48">
      <el-option
          v-for="(item, i) of detail"
          :key="i"
          :label="typeMap.get(item[0])"
          :value="item[0]"
          :disabled="config.hideNovice && item[0] === '100'">
      </el-option>
    </el-select>
  </div>

  <div v-if="paginatedData.length > 0" class="overflow-x-auto">
    <el-table 
      :data="paginatedData" 
      stripe 
      style="width: 100%"
      :default-sort="{ prop: 'time', order: 'descending' }">
      <el-table-column 
        prop="poolName" 
        label="卡池" 
        width="180">
      </el-table-column>
      <el-table-column 
        prop="displayName" 
        label="名称" 
        width="200">
        <template #default="scope">
          <span :class="{ 'font-bold': scope.row.isLimited, 'text-red-600': scope.row.isLost }">
            {{ scope.row.displayName }}
          </span>
        </template>
      </el-table-column>
      <el-table-column 
        prop="pulls" 
        label="抽数" 
        width="80"
        sortable>
        <template #default="scope">
          <span :class="{ 'text-green-600': scope.row.pulls < getSoftPityThreshold(), 'text-red-600': scope.row.pulls >= getSoftPityThreshold() }">
            {{ scope.row.pulls }}
          </span>
        </template>
      </el-table-column>
      <el-table-column 
        prop="rank" 
        label="星级" 
        width="80">
        <template #default="scope">
          <span class="text-yellow-500">{{ scope.row.rank }}★</span>
        </template>
      </el-table-column>
      <el-table-column 
        prop="type" 
        label="类型" 
        width="100">
      </el-table-column>
      <el-table-column 
        prop="time" 
        label="时间" 
        sortable
        min-width="180">
      </el-table-column>
    </el-table>
    
    <!-- 分页组件 -->
    <div class="mt-4 flex justify-center">
      <el-pagination
        v-model:current-page="currentPage"
        :page-size="pageSize"
        :total="tableData.length"
        layout="total, prev, pager, next, jumper"
        background>
      </el-pagination>
    </div>
  </div>
  <div v-else class="text-center text-gray-500 py-8">
    {{ text.noData }}
  </div>
</div>
</template>

<script setup>
import { ref, computed } from 'vue'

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

// 分页相关状态
const currentPage = ref(1)
const pageSize = ref(50)

// 当前选中的卡池索引（默认选择第一个卡池）
const selectedPool = ref(Array.from(props.detail.keys())[0])

// 根据卡池类型获取软保底阈值
const getSoftPityThreshold = () => {
  // 302是武器池，软保底63抽
  if (selectedPool.value === '302') {
    return 63;
  }
  // 角色池和其他池子都是72抽
  return 72;
}

// 监听卡池切换，重置页码
const resetPage = () => {
  currentPage.value = 1
}

// 判断是否是角色
const isCharacterType = (typeName) => {
  const characterNames = ['角色', 'Character', '캐릭터', 'キャラクター', 'Personaje', 'Personnage', 'Персонажи', 'ตัวละคร', 'Nhân Vật', 'Figur', 'Karakter', 'Personagem'];
  return characterNames.includes(typeName);
}

// 判断是否是武器
const isWeaponType = (typeName) => {
  const weaponNames = ['武器', 'Weapon', '무기', 'Arma', 'Arme', 'Оружие', 'อาวุธ', 'Vũ Khí', 'Waffe', 'Senjata'];
  return weaponNames.includes(typeName);
}

// 当前表格数据
const tableData = computed(() => {
  if (!props.detail || !selectedPool.value) {
    return [];
  }

  const poolData = props.detail.get(selectedPool.value);
  if (!poolData || !poolData.ssrPos || poolData.ssrPos.length === 0) {
    return [];
  }

  const poolName = props.typeMap.get(selectedPool.value);
  const isActivityPool = selectedPool.value === '301'; // 角色活动祈愿

  return poolData.ssrPos.map((item, index) => {
    const [name, pulls, time, wishType] = item;
    
    // 判断是否歪了（仅限活动池）
    const isLost = isActivityPool && permanentCharacters.has(name);
    
    // 判断是否是限定角色（活动池中非常驻角色）
    const isLimited = isActivityPool && !isLost;
    
    // 判断保底类型
    let sizeLabel = '';
    if (isActivityPool) {
      if (isLost) {
        sizeLabel = '(歪)';
      } else {
        // 检查是否是小保底或大保底
        // 如果上一个是歪的，这个就是大保底
        if (index > 0) {
          const prevItem = poolData.ssrPos[index - 1];
          const prevName = prevItem[0];
          const prevIsLost = permanentCharacters.has(prevName);
          if (prevIsLost) {
            sizeLabel = '(大)';
          } else {
            sizeLabel = '(小)';
          }
        } else {
          // 第一个默认是小保底
          sizeLabel = '(小)';
        }
      }
    }
    
    const displayName = sizeLabel ? `${sizeLabel}${name}` : name;
    
    // 获取类型文本
    const typeText = isCharacterType(name) ? text.value.character : text.value.weapon;
    
    return {
      poolName,
      name,
      displayName,
      pulls,
      rank: 5,
      type: typeText,
      time,
      isLost,
      isLimited
    };
  }).reverse(); // 反转数组，使最新的在最上面
})

// 分页后的数据
const paginatedData = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value
  const end = start + pageSize.value
  return tableData.value.slice(start, end)
})
</script>
