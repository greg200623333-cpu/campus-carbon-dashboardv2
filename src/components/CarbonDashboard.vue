<script setup lang="ts">

import { ref, computed } from 'vue'
import VChart from 'vue-echarts'

import EnergyPage   from './pages/EnergyPage.vue'
import CarbonPage   from './pages/CarbonPage.vue'
import OptimizePage from './pages/OptimizePage.vue'
import SettingsPage from './pages/SettingsPage.vue'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart, BarChart, PieChart } from 'echarts/charts'
import {
  GridComponent,
  TooltipComponent,
  LegendComponent,
  TitleComponent,
} from 'echarts/components'


use([
  CanvasRenderer,
  LineChart,
  BarChart,
  PieChart,
  GridComponent,
  TooltipComponent,
  LegendComponent,
  TitleComponent,
])

// ─── ECharts 回调参数统一接口，避免 any 报错 ───
interface ECParams {
  name: string
  value: number
  dataIndex: number
  [key: string]: unknown
}

// ─── 导航菜单配置 ───
interface NavItem {
  id: string
  icon: string
  label: string
}

const navItems: NavItem[] = [
  { id: 'home',     icon: '⬡', label: '首页概览'   },
  { id: 'energy',   icon: '⚡', label: '能耗监测'   },
  { id: 'carbon',   icon: '🌿', label: '碳排放分析' },
  { id: 'optimize', icon: '◈', label: '节能优化'   },
  { id: 'settings', icon: '⊙', label: '系统设置'   },
]
const activeNav = ref<string>('home')

// ─── 数字摘要卡片 Mock 数据 ───
const summaryCards = [
  { label: '今日总能耗', value: '8,452', unit: 'kW',   icon: '⚡', color: 'text-cyan-400',    glow: 'shadow-cyan-500/30'    },
  { label: '今日碳排放', value: '3.28',  unit: 'tCO₂', icon: '🌫', color: 'text-emerald-400', glow: 'shadow-emerald-500/30' },
  { label: '已节省电量', value: '1,240', unit: 'kW',   icon: '✦',  color: 'text-amber-400',   glow: 'shadow-amber-500/30'   },
]

// ─────────────────────────────────────────────────────────
// 图表一：24 小时能耗趋势折线图（平滑曲线 + 渐变面积）
// ─────────────────────────────────────────────────────────
const hours = Array.from({ length: 24 }, (_, i) => `${String(i).padStart(2, '0')}:00`)

const lineChartOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: {
    trigger: 'axis',
    backgroundColor: 'rgba(15,23,42,0.85)',
    borderColor: 'rgba(255,255,255,0.08)',
    textStyle: { color: '#e2e8f0', fontSize: 12 },
    axisPointer: { lineStyle: { color: 'rgba(52,211,153,0.4)' } },
  },
  legend: {
    top: 0,
    right: 0,
    itemWidth: 14,
    itemHeight: 4,
    textStyle: { color: '#94a3b8', fontSize: 11 },
    data: ['电力(kW)', '水耗(m³)', '燃气(m³)'],
  },
  grid: { top: 36, right: 12, bottom: 28, left: 42, containLabel: false },
  xAxis: {
    type: 'category',
    data: hours,
    axisLine:  { lineStyle: { color: 'rgba(255,255,255,0.08)' } },
    axisTick:  { show: false },
    axisLabel: { color: '#475569', fontSize: 10, interval: 3 },
  },
  yAxis: {
    type: 'value',
    splitLine: { lineStyle: { color: 'rgba(255,255,255,0.05)', type: 'dashed' } },
    axisLabel:  { color: '#475569', fontSize: 10 },
  },
  series: [
    {
      name: '电力(kW)',
      type: 'line',
      smooth: true,
      symbol: 'none',
      data: [120,98,85,75,70,78,130,210,280,320,310,295,
             305,290,285,300,340,380,360,310,260,200,160,130],
      lineStyle: { color: '#34d399', width: 2 },
      areaStyle: {
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: 'rgba(52,211,153,0.35)' },
            { offset: 1, color: 'rgba(52,211,153,0.00)' },
          ],
        },
      },
    },
    {
      name: '水耗(m³)',
      type: 'line',
      smooth: true,
      symbol: 'none',
      data: [20,15,12,10,10,12,25,55,70,65,60,62,
             68,65,60,64,72,80,76,65,50,38,28,22],
      lineStyle: { color: '#38bdf8', width: 2 },
      areaStyle: {
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: 'rgba(56,189,248,0.30)' },
            { offset: 1, color: 'rgba(56,189,248,0.00)' },
          ],
        },
      },
    },
    {
      name: '燃气(m³)',
      type: 'line',
      smooth: true,
      symbol: 'none',
      data: [8,6,5,4,4,5,10,18,24,22,20,21,
             23,22,20,21,26,30,28,22,16,12,10,8],
      lineStyle: { color: '#fb923c', width: 2 },
      areaStyle: {
        color: {
          type: 'linear', x: 0, y: 0, x2: 0, y2: 1,
          colorStops: [
            { offset: 0, color: 'rgba(251,146,60,0.28)' },
            { offset: 1, color: 'rgba(251,146,60,0.00)' },
          ],
        },
      },
    },
  ],
}))

// ─────────────────────────────────────────────────────────
// 图表二：碳排放来源构成环形图（Donut Chart）
// ─────────────────────────────────────────────────────────
const donutChartOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: {
    trigger: 'item',
    backgroundColor: 'rgba(15,23,42,0.88)',
    borderColor: 'rgba(255,255,255,0.08)',
    textStyle: { color: '#e2e8f0', fontSize: 12 },
    // ✅ 用 unknown + 类型断言代替 any
    formatter: (params: unknown) => {
      const p = params as ECParams
      return `${p.name}：${p.value}%`
    },
  },
  legend: {
    orient: 'vertical',
    right: '4%',
    top: 'center',
    itemWidth: 10,
    itemHeight: 10,
    textStyle: { color: '#94a3b8', fontSize: 11 },
  },
  series: [
    {
      name: '碳排放来源',
      type: 'pie',
      radius: ['42%', '68%'],
      center: ['38%', '50%'],
      avoidLabelOverlap: false,
      itemStyle: {
        borderRadius: 6,
        borderColor: 'rgba(15,23,42,0.6)',
        borderWidth: 3,
      },
      label: { show: false },
      emphasis: {
        label: { show: true, fontSize: 13, fontWeight: 'bold', color: '#f1f5f9' },
        itemStyle: { shadowBlur: 12, shadowColor: 'rgba(0,0,0,0.4)' },
      },
      data: [
        { value: 45, name: '教学楼', itemStyle: { color: '#34d399' } },
        { value: 30, name: '宿舍区', itemStyle: { color: '#38bdf8' } },
        { value: 15, name: '食 堂', itemStyle: { color: '#fb923c' } },
        { value: 10, name: '交 通', itemStyle: { color: '#a78bfa' } },
      ],
    },
  ],
}))

// ─────────────────────────────────────────────────────────
// 图表三：楼宇能效红黑榜横向条形图（渐变色进度条）
// ─────────────────────────────────────────────────────────
const BAR_COLORS = ['#ef4444', '#f97316', '#eab308', '#84cc16', '#34d399']

// ─── 颜色映射辅助函数：将 Tailwind class 名映射为 CSS 颜色值 ───
function getColor(cls: string): Record<string, string> {
  const map: Record<string, string> = {
    'text-cyan-400':    '#22d3ee',
    'text-emerald-400': '#34d399',
    'text-amber-400':   '#fbbf24',
  }
  return { color: map[cls] ?? '#94a3b8' }
}
function getColorHex(cls: string): string {
  const map: Record<string, string> = {
    'text-cyan-400':    '#22d3ee',
    'text-emerald-400': '#34d399',
    'text-amber-400':   '#fbbf24',
  }
  return map[cls] ?? '#94a3b8'
}

const barChartOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: {
    trigger: 'axis',
    axisPointer: { type: 'shadow' },
    backgroundColor: 'rgba(15,23,42,0.88)',
    borderColor: 'rgba(255,255,255,0.08)',
    textStyle: { color: '#e2e8f0', fontSize: 12 },
    // ✅ 用 unknown + 类型断言代替 any
    formatter: (params: unknown) => {
      const list = params as ECParams[]
      return `${list[0].name}：${list[0].value} kW`
    },
  },
  grid: { top: 8, right: 52, bottom: 8, left: 8, containLabel: true },
  xAxis: {
    type: 'value',
    axisLabel: { color: '#475569', fontSize: 10 },
    splitLine: { lineStyle: { color: 'rgba(255,255,255,0.05)', type: 'dashed' } },
  },
  yAxis: {
    type: 'category',
    data: ['理工楼 A', '图书馆', '综合楼 B', '实验楼 C', '体育馆'],
    axisLine:  { show: false },
    axisTick:  { show: false },
    axisLabel: { color: '#94a3b8', fontSize: 11 },
  },
  series: [
    {
      type: 'bar',
      barMaxWidth: 14,
      data: [820, 740, 610, 490, 380],
      itemStyle: {
        borderRadius: [0, 4, 4, 0],
        // ✅ 用 unknown + 类型断言代替 any
        color: (params: unknown) => {
          const p = params as ECParams
          const c = BAR_COLORS[p.dataIndex]
          return {
            type: 'linear', x: 0, y: 0, x2: 1, y2: 0,
            colorStops: [
              { offset: 0, color: c },
              { offset: 1, color: c + '99' },
            ],
          }
        },
      },
      showBackground: true,
      backgroundStyle: {
        color: 'rgba(255,255,255,0.04)',
        borderRadius: [0, 4, 4, 0],
      },
      label: {
        show: true,
        position: 'right',
        color: '#94a3b8',
        fontSize: 10,
        formatter: '{c} kW',
      },
    },
  ],
}))
</script>

<template>
  <!--
    ╔══════════════════════════════════════════════════════════╗
    ║     校园碳足迹与节能监控平台  —  主布局容器              ║
    ║  整体采用三列 Bento Grid 布局：侧边栏 | 中央 | 右侧      ║
    ╚══════════════════════════════════════════════════════════╝
  -->
  <div class="dashboard-root">

    <!-- ══════════════════════════════════════════════════ -->
    <!--  SIDEBAR  左侧导航栏（固定宽度 250px）            -->
    <!-- ══════════════════════════════════════════════════ -->
    <aside class="sidebar-panel">

      <!-- Logo & 标题 -->
      <div class="sidebar-header">
        <div class="logo-mark">♻</div>
        <div>
          <p class="logo-sub">Campus</p>
          <p class="logo-title">碳足迹监控平台</p>
        </div>
      </div>

      <!-- 导航菜单 -->
      <nav class="nav-body">
        <p class="nav-section-label">主导航</p>
        <a
          v-for="item in navItems"
          :key="item.id"
          href="#"
          class="nav-item"
          :class="{ 'nav-item--active': activeNav === item.id }"
          @click.prevent="activeNav = item.id"
        >
          <span class="nav-icon">{{ item.icon }}</span>
          <span>{{ item.label }}</span>
          <span v-if="activeNav === item.id" class="nav-dot" />
        </a>
      </nav>

      <!-- 底部状态 -->
      <div class="sidebar-footer">
        <span class="status-dot" />
        <span class="status-text">系统运行正常 · v2.4.1</span>
      </div>
    </aside>

    <!-- ══════════════════════════════════════════════════════ -->
    <!--  MAIN CONTENT  主内容区（根据 activeNav 切换页面）  -->
    <!-- ══════════════════════════════════════════════════════ -->
    <main class="main-content">

      <!-- ────────────────────────────────────────── -->
      <!-- 首页概览：三栏 Bento 布局（保持原有设计）  -->
      <!-- ────────────────────────────────────────── -->
      <template v-if="activeNav === 'home'">

        <!-- 左侧数据面板 -->
        <section class="left-panel">
          <div class="glass-card chart-card">
            <div class="card-header">
              <h3 class="panel-title">24H 能耗趋势</h3>
              <span class="badge badge--cyan">实时</span>
            </div>
            <VChart class="flex-chart" :option="lineChartOption" autoresize />
          </div>
          <div class="summary-section">
            <h3 class="panel-title" style="padding: 0 4px 4px;">实时数据概览</h3>
            <div v-for="card in summaryCards" :key="card.label" class="glass-card summary-card">
              <div class="summary-icon">{{ card.icon }}</div>
              <div class="summary-body">
                <p class="summary-label">{{ card.label }}</p>
                <div class="summary-value-row">
                  <span class="summary-value" :style="getColor(card.color)">{{ card.value }}</span>
                  <span class="summary-unit">{{ card.unit }}</span>
                </div>
              </div>
              <div class="summary-bar-track">
                <div class="summary-bar-fill" :style="{ background: getColorHex(card.color) }" />
              </div>
            </div>
          </div>
        </section>

        <!-- 中央 3D 视窗 -->
        <section class="center-panel">
          <div class="glass-card top-bar">
            <div class="top-bar-left">
              <div class="ping-dot" />
              <h2 class="top-bar-title">校园 3D 能效动态追踪</h2>
            </div>
            <div class="top-bar-badges">
              <span class="badge badge--green">建筑 ×42</span>
              <span class="badge badge--cyan">传感器 ×1,280</span>
              <span class="badge badge--amber">告警 ×3</span>
            </div>
          </div>
          <div id="campus-3d-map" class="glass-card map-container">
            <div class="grid-bg" />
            <div class="scan-rings">
              <div class="scan-ring scan-ring-1" />
              <div class="scan-ring scan-ring-2" />
              <div class="scan-ring scan-ring-3" />
            </div>
            <div class="map-placeholder">
              <div class="map-placeholder-icon">⬡</div>
              <p class="map-placeholder-main">Three.js 3D 校园数字孪生模型加载区</p>
              <p class="map-placeholder-sub">在此挂载 Three.js / WebGL 场景容器，可实时渲染校园建筑能耗热力图、碳排放气泡及传感器点位</p>
              <div class="map-placeholder-line">
                <div class="h-line h-line--left" />
                <span class="map-placeholder-label">AWAITING 3D ENGINE</span>
                <div class="h-line h-line--right" />
              </div>
            </div>
            <div class="corner corner-tl" /><div class="corner corner-tr" />
            <div class="corner corner-bl" /><div class="corner corner-br" />
          </div>
        </section>

        <!-- 右侧图表面板 -->
        <section class="right-panel">
          <div class="glass-card donut-card">
            <div class="card-header">
              <h3 class="panel-title">碳排放来源构成</h3>
              <span class="badge badge--green">本月</span>
            </div>
            <VChart class="flex-chart" :option="donutChartOption" autoresize />
          </div>
          <div class="glass-card bar-card">
            <div class="card-header">
              <h3 class="panel-title">楼宇能效红黑榜</h3>
              <span class="badge badge--red">Top 5 耗能</span>
            </div>
            <VChart class="flex-chart" :option="barChartOption" autoresize />
          </div>
          <div class="glass-card alert-card">
            <h3 class="panel-title" style="margin-bottom: 12px;">最新告警</h3>
            <ul class="alert-list">
              <li v-for="(alert, i) in [
                { text: '理工楼 A 超负荷', level: 'red',   time: '02:14' },
                { text: '食堂热水管泄漏', level: 'amber', time: '03:51' },
                { text: '体育馆空调异常', level: 'amber', time: '05:30' },
              ]" :key="i" class="alert-item">
                <span class="alert-dot" :style="{ background: alert.level === 'red' ? '#f87171' : '#fbbf24', boxShadow: alert.level === 'red' ? '0 0 4px #f87171' : '0 0 4px #fbbf24' }" />
                <span class="alert-text">{{ alert.text }}</span>
                <span class="alert-time">{{ alert.time }}</span>
              </li>
            </ul>
          </div>
        </section>

      </template>

      <!-- ────────────────────────────────────────── -->
      <!-- 其他页面：全宽区域 + 页面顶部面包屑       -->
      <!-- ────────────────────────────────────────── -->
      <template v-else>
        <div class="full-page">

          <!-- 页面顶部标题栏 -->
          <div class="page-topbar glass-card">
            <div class="page-topbar-left">
              <span class="page-topbar-icon">
                {{ navItems.find(n => n.id === activeNav)?.icon }}
              </span>
              <div>
                <p class="page-breadcrumb">首页概览 / {{ navItems.find(n => n.id === activeNav)?.label }}</p>
                <h2 class="page-topbar-title">{{ navItems.find(n => n.id === activeNav)?.label }}</h2>
              </div>
            </div>
            <div class="page-topbar-right">
              <span class="badge badge--green">数据实时更新</span>
              <span class="page-topbar-time">{{ new Date().toLocaleDateString('zh-CN') }}</span>
            </div>
          </div>

          <!-- 子页面内容区：根据 activeNav 动态渲染对应组件 -->
          <div class="page-content">
            <EnergyPage   v-if="activeNav === 'energy'"   />
            <CarbonPage   v-if="activeNav === 'carbon'"   />
            <OptimizePage v-if="activeNav === 'optimize'" />
            <SettingsPage v-if="activeNav === 'settings'" />
          </div>

        </div>
      </template>

    </main>
  </div>
</template>



<style scoped>
/* ════════════════════════════════════════════════
   布局根节点
   ════════════════════════════════════════════════ */
.dashboard-root {
  display: flex;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background-color: #060b14;
  background-image:
    radial-gradient(ellipse 80% 50% at 20% -10%, rgba(52,211,153,0.08) 0%, transparent 60%),
    radial-gradient(ellipse 60% 40% at 80% 110%, rgba(56,189,248,0.06) 0%, transparent 60%);
  font-family: 'PingFang SC', 'Microsoft YaHei', 'Noto Sans SC', sans-serif;
  color: #cbd5e1;
}

/* ════════════════════════════════════════════════
   侧边栏
   ════════════════════════════════════════════════ */
.sidebar-panel {
  display: flex;
  flex-direction: column;
  width: 250px;
  flex-shrink: 0;
  background: rgba(255,255,255,0.025);
  border-right: 1px solid rgba(255,255,255,0.07);
}
.sidebar-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 24px 20px;
  border-bottom: 1px solid rgba(255,255,255,0.07);
}
.logo-mark {
  width: 36px;
  height: 36px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  flex-shrink: 0;
  background: linear-gradient(135deg, #34d399, #0ea5e9);
  color: #0f172a;
  font-weight: bold;
  box-shadow: 0 0 16px rgba(52,211,153,0.35);
}
.logo-sub   { font-size: 10px; color: #34d399; letter-spacing: 0.18em; text-transform: uppercase; font-weight: 600; }
.logo-title { font-size: 11px; color: #94a3b8; margin-top: 2px; line-height: 1.3; }

.nav-body { flex: 1; padding: 20px 12px; }
.nav-section-label {
  font-size: 10px;
  color: #334155;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  padding: 0 12px 8px;
}
.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 12px;
  font-size: 13px;
  color: #475569;
  text-decoration: none;
  transition: all 0.2s;
  margin-bottom: 2px;
  border: 1px solid transparent;
}
.nav-item:hover { color: #cbd5e1; background: rgba(255,255,255,0.04); }
.nav-item--active {
  color: #6ee7b7;
  background: linear-gradient(135deg, rgba(52,211,153,0.15), rgba(52,211,153,0.05));
  border-color: rgba(52,211,153,0.2);
}
.nav-icon { font-size: 15px; width: 20px; text-align: center; }
.nav-dot {
  margin-left: auto;
  width: 6px; height: 6px;
  border-radius: 50%;
  background: #34d399;
  box-shadow: 0 0 6px #34d399;
}

.sidebar-footer {
  padding: 16px 20px;
  border-top: 1px solid rgba(255,255,255,0.07);
  display: flex;
  align-items: center;
  gap: 8px;
}
.status-dot {
  width: 8px; height: 8px;
  border-radius: 50%;
  background: #34d399;
  box-shadow: 0 0 6px #34d399;
  animation: pulse 2s infinite;
}
.status-text { font-size: 11px; color: #475569; }
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.4; }
}

/* ════════════════════════════════════════════════
   主内容区
   ════════════════════════════════════════════════ */
.main-content {
  flex: 1;
  display: flex;
  gap: 16px;
  padding: 16px;
  overflow: hidden;
  min-width: 0;
}

/* ── 毛玻璃卡片通用样式 ── */
.glass-card {
  background: rgba(255,255,255,0.032);
  backdrop-filter: blur(12px) saturate(1.2);
  -webkit-backdrop-filter: blur(12px) saturate(1.2);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 16px;
}

/* ── 面板标题 ── */
.panel-title {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: #64748b;
  text-transform: uppercase;
}

/* ── 通用 card header ── */
.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

/* ── 徽章 ── */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 2px 8px;
  border-radius: 9999px;
  font-size: 10px;
  font-weight: 600;
  letter-spacing: 0.04em;
}
.badge--green { background: rgba(52,211,153,0.12); color: #34d399; border: 1px solid rgba(52,211,153,0.25); }
.badge--cyan  { background: rgba(56,189,248,0.12); color: #38bdf8; border: 1px solid rgba(56,189,248,0.25); }
.badge--amber { background: rgba(251,191,36,0.12);  color: #fbbf24; border: 1px solid rgba(251,191,36,0.25); }
.badge--red   { background: rgba(248,113,113,0.12); color: #f87171; border: 1px solid rgba(248,113,113,0.25); }

/* ── ECharts 容器充满父级 ── */
.flex-chart { flex: 1; min-height: 0; }

/* ════════════════════════════════════════════════
   左侧数据面板
   ════════════════════════════════════════════════ */
.left-panel {
  width: 280px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.chart-card {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  padding: 16px;
}
.summary-section { display: flex; flex-direction: column; gap: 10px; }
.summary-card {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 12px 16px;
}
.summary-icon  { font-size: 22px; width: 28px; text-align: center; }
.summary-body  { flex: 1; min-width: 0; }
.summary-label { font-size: 11px; color: #475569; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.summary-value-row { display: flex; align-items: baseline; gap: 4px; margin-top: 2px; }
.summary-value { font-size: 22px; font-weight: 700; font-variant-numeric: tabular-nums; }
.summary-unit  { font-size: 11px; color: #475569; }
.summary-bar-track {
  width: 4px; height: 36px;
  border-radius: 9999px;
  background: rgba(255,255,255,0.06);
  overflow: hidden;
}
.summary-bar-fill {
  width: 100%;
  height: 65%;
  border-radius: 9999px;
}

/* ════════════════════════════════════════════════
   中央面板
   ════════════════════════════════════════════════ */
.center-panel {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.top-bar {
  flex-shrink: 0;
  padding: 12px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.top-bar-left  { display: flex; align-items: center; gap: 10px; }
.top-bar-title { font-size: 14px; font-weight: 600; color: #e2e8f0; letter-spacing: 0.05em; }
.top-bar-badges { display: flex; align-items: center; gap: 8px; }
.ping-dot {
  width: 8px; height: 8px;
  border-radius: 50%;
  background: #34d399;
  animation: ping 1.5s cubic-bezier(0,0,0.2,1) infinite;
}
@keyframes ping {
  75%, 100% { transform: scale(2); opacity: 0; }
}

/* 3D 地图容器 */
.map-container {
  flex: 1;
  min-height: 0;
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}
.grid-bg {
  position: absolute;
  inset: 0;
  opacity: 0.3;
  pointer-events: none;
  background-image:
    linear-gradient(rgba(52,211,153,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(52,211,153,0.04) 1px, transparent 1px);
  background-size: 40px 40px;
}
.scan-rings {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
}
.scan-ring {
  position: absolute;
  border-radius: 50%;
  border: 1px solid rgba(52,211,153,0.15);
  animation: scanPulse 4s ease-out infinite;
}
.scan-ring-1 { width: 120px; height: 120px; animation-delay: 0s;   }
.scan-ring-2 { width: 240px; height: 240px; animation-delay: 1.2s; }
.scan-ring-3 { width: 380px; height: 380px; animation-delay: 2.4s; }
@keyframes scanPulse {
  0%   { opacity: 0.6; transform: scale(0.8); }
  70%  { opacity: 0.1; transform: scale(1.05); }
  100% { opacity: 0;   transform: scale(1.1); }
}

.map-placeholder {
  position: relative;
  z-index: 10;
  text-align: center;
  padding: 0 32px;
  pointer-events: none;
  user-select: none;
}
.map-placeholder-icon  { font-size: 48px; margin-bottom: 20px; opacity: 0.5; }
.map-placeholder-main  { font-size: 13px; color: rgba(52,211,153,0.75); letter-spacing: 0.2em; text-transform: uppercase; margin-bottom: 8px; }
.map-placeholder-sub   { font-size: 11px; color: #334155; max-width: 380px; margin: 0 auto; line-height: 1.6; }
.map-placeholder-line  { display: flex; align-items: center; justify-content: center; gap: 12px; margin-top: 24px; }
.map-placeholder-label { font-size: 10px; color: #334155; letter-spacing: 0.15em; }
.h-line { height: 1px; width: 64px; }
.h-line--left  { background: linear-gradient(to right,  transparent, rgba(52,211,153,0.5)); }
.h-line--right { background: linear-gradient(to left, transparent, rgba(52,211,153,0.5)); }

/* 四角装饰 */
.corner {
  position: absolute;
  width: 20px; height: 20px;
}
.corner-tl { top: 14px; left: 14px;
  border-top:    1.5px solid rgba(52,211,153,0.5);
  border-left:   1.5px solid rgba(52,211,153,0.5); }
.corner-tr { top: 14px; right: 14px;
  border-top:    1.5px solid rgba(52,211,153,0.5);
  border-right:  1.5px solid rgba(52,211,153,0.5); }
.corner-bl { bottom: 14px; left: 14px;
  border-bottom: 1.5px solid rgba(52,211,153,0.5);
  border-left:   1.5px solid rgba(52,211,153,0.5); }
.corner-br { bottom: 14px; right: 14px;
  border-bottom: 1.5px solid rgba(52,211,153,0.5);
  border-right:  1.5px solid rgba(52,211,153,0.5); }

/* ════════════════════════════════════════════════
   右侧数据面板
   ════════════════════════════════════════════════ */
.right-panel {
  width: 280px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.donut-card {
  height: 260px;
  display: flex;
  flex-direction: column;
  padding: 16px;
  flex-shrink: 0;
}
.bar-card {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  padding: 16px;
}
.alert-card { flex-shrink: 0; padding: 16px; }
.alert-list { display: flex; flex-direction: column; gap: 10px; }
.alert-item { display: flex; align-items: center; gap: 10px; font-size: 11px; }
.alert-dot  { width: 6px; height: 6px; border-radius: 50%; flex-shrink: 0; }
.alert-text { flex: 1; color: #64748b; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.alert-time { color: #334155; font-variant-numeric: tabular-nums; }

/* ════════════════════════════════════════════════
   全宽子页面布局（非首页时使用）
   ════════════════════════════════════════════════ */
.full-page {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-width: 0;
  overflow: hidden;
}
.page-topbar {
  flex-shrink: 0;
  padding: 14px 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.page-topbar-left  { display: flex; align-items: center; gap: 14px; }
.page-topbar-icon  {
  font-size: 20px;
  width: 40px; height: 40px;
  border-radius: 12px;
  background: rgba(52,211,153,0.1);
  border: 1px solid rgba(52,211,153,0.2);
  display: flex; align-items: center; justify-content: center;
}
.page-breadcrumb   { font-size: 10px; color: #334155; letter-spacing: 0.05em; }
.page-topbar-title { font-size: 16px; font-weight: 700; color: #e2e8f0; margin-top: 2px; }
.page-topbar-right { display: flex; align-items: center; gap: 12px; }
.page-topbar-time  { font-size: 12px; color: #475569; }
.page-content {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding-right: 4px;
}
.page-content::-webkit-scrollbar       { width: 4px; }
.page-content::-webkit-scrollbar-track { background: transparent; }
.page-content::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.1); border-radius: 9999px; }
</style>
