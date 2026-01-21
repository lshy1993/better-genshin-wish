<template>
  <div 
    :class="[state.collapsed ? 'w-16' : 'w-32']" 
    class="h-full bg-gray-50 flex flex-col transition-all duration-300 border-r border-gray-200"
  >
    <!-- 标题和切换按钮 -->
    <div class="p-4 border-b border-gray-300 flex items-center justify-between">
      <button 
        @click="toggleCollapse" 
        class="text-gray-600 hover:text-gray-900 focus:outline-none text-xl"
        :title="state.collapsed ? '展开菜单' : '收起菜单'"
      >
        {{ state.collapsed ? '→' : '←' }}
      </button>
    </div>
    
    <!-- 菜单列表 -->
    <div class="flex-1 overflow-y-auto">
      <div class="py-2">
        <!-- 数据概览 -->
        <div 
          @click="handleMenuClick('original')"
          :class="getMenuItemClass('original')"
          class="menu-item"
        >
          <span v-show="state.collapsed" class="icon" :title="text.original">📊</span>
          <span v-show="!state.collapsed" class="text">{{ text.original }}</span>
        </div>
        
        <!-- 五星统计 -->
        <div 
          @click="handleMenuClick('statistics')"
          :class="getMenuItemClass('statistics')"
          class="menu-item"
        >
          <span v-show="state.collapsed" class="icon" :title="text.statistics">⭐</span>
          <span v-show="!state.collapsed" class="text">{{ text.statistics }}</span>
        </div>
        
        <!-- 时间线视图 -->
        <div 
          @click="handleMenuClick('timeline')"
          :class="getMenuItemClass('timeline')"
          class="menu-item"
        >
          <span v-show="state.collapsed" class="icon" :title="text.timeline">📈</span>
          <span v-show="!state.collapsed" class="text">{{ text.timeline }}</span>
        </div>
        
        <!-- 表格视图 -->
        <div 
          @click="handleMenuClick('table')"
          :class="getMenuItemClass('table')"
          class="menu-item"
        >
          <span v-show="state.collapsed" class="icon" :title="text.table">📋</span>
          <span v-show="!state.collapsed" class="text">{{ text.table }}</span>
        </div>
        
        <!-- 分布统计 -->
        <div 
          @click="handleMenuClick('distribution')"
          :class="getMenuItemClass('distribution')"
          class="menu-item"
        >
          <span v-show="state.collapsed" class="icon" :title="text.distribution">📊</span>
          <span v-show="!state.collapsed" class="text">{{ text.distribution }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed, watch } from 'vue'

// 定义接收的 props
const props = defineProps({
  i18n: {
    type: Object,
    required: true
  },
  activeView: {
    type: String,
    default: 'overview'
  }
})

// 定义发出的事件
const emit = defineEmits(['update:activeView'])

// 计算属性：获取 UI 文本
const text = computed(() => props.i18n.ui.view)

// 状态管理
const state = reactive({
  activeMenu: 'original',
  collapsed: false
})

// 获取菜单项样式类
const getMenuItemClass = (menuKey) => {
  return state.activeMenu === menuKey ? 'active' : ''
}

// 处理菜单点击
const handleMenuClick = (menuKey) => {
  state.activeMenu = menuKey
  
  // 发出 v-model 更新事件
  emit('update:activeView', menuKey)
}

// 切换展开/收起
const toggleCollapse = () => {
  state.collapsed = !state.collapsed
  localStorage.setItem('sideMenuCollapsed', state.collapsed ? '1' : '0')
}

// 加载保存的设置
const loadSettings = () => {
  // 使用父组件传入的 activeView 或默认值
  if (props.activeView) {
    state.activeMenu = props.activeView
  }
  
  // 只保留折叠状态的持久化
  const savedCollapsed = localStorage.getItem('sideMenuCollapsed')
  if (savedCollapsed === '1') {
    state.collapsed = true
  }
}

// 监听父组件传入的 activeView 变化
watch(() => props.activeView, (newView) => {
  if (newView) {
    state.activeMenu = newView
  }
})

// 组件挂载时加载设置
loadSettings()
</script>

<style scoped>
.menu-item {
  display: flex;
  align-items: center;
  padding: 12px 20px;
  cursor: pointer;
  transition: all 0.2s ease;
  user-select: none;
}

.menu-item:hover {
  background-color: rgba(64, 158, 255, 0.08);
}

.menu-item.active {
  background-color: rgba(64, 158, 255, 0.12);
  border-right: 3px solid #409eff;
  color: #409eff;
  font-weight: 500;
}

.menu-item .icon {
  font-size: 18px;
  margin-right: 12px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 24px;
}

.menu-item .text {
  font-size: 14px;
  flex: 1;
}
</style>