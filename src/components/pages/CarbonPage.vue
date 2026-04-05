<script setup lang="ts">
import { computed } from 'vue'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart, BarChart, PieChart } from 'echarts/charts'
import { GridComponent, TooltipComponent, LegendComponent } from 'echarts/components'

use([CanvasRenderer, LineChart, BarChart, PieChart, GridComponent, TooltipComponent, LegendComponent])

// ─── 月度碳排放趋势折线图 ───
const monthTrendOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: { trigger: 'axis', backgroundColor: 'rgba(15,23,42,0.88)', borderColor: 'rgba(255,255,255,0.08)', textStyle: { color: '#e2e8f0', fontSize: 12 } },
  legend: { top: 0, right: 0, textStyle: { color: '#94a3b8', fontSize: 11 } },
  grid: { top: 36, right: 12, bottom: 28, left: 52 },
  xAxis: { type: 'category', data: ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'], axisLabel: { color: '#475569', fontSize: 10 }, axisLine: { lineStyle: { color: 'rgba(255,255,255,0.08)' } }, axisTick: { show: false } },
  yAxis: { type: 'value', name: 'tCO₂', nameTextStyle: { color: '#475569', fontSize: 10 }, axisLabel: { color: '#475569', fontSize: 10 }, splitLine: { lineStyle: { color: 'rgba(255,255,255,0.05)', type: 'dashed' } } },
  series: [
    { name: '今年', type: 'line', smooth: true, symbol: 'circle', symbolSize: 6, data: [42,38,45,39,43,50,55,52,48,41,38,35], lineStyle: { color: '#34d399', width: 2 }, itemStyle: { color: '#34d399' }, areaStyle: { color: { type:'linear',x:0,y:0,x2:0,y2:1, colorStops:[{offset:0,color:'rgba(52,211,153,0.3)'},{offset:1,color:'rgba(52,211,153,0)'}] } } },
    { name: '去年', type: 'line', smooth: true, symbol: 'circle', symbolSize: 6, data: [48,45,52,46,50,58,62,60,55,48,44,41], lineStyle: { color: '#475569', width: 2, type: 'dashed' }, itemStyle: { color: '#475569' } },
  ],
}))

// ─── 碳排放来源饼图 ───
const sourcePieOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: { trigger: 'item', backgroundColor: 'rgba(15,23,42,0.88)', borderColor: 'rgba(255,255,255,0.08)', textStyle: { color: '#e2e8f0', fontSize: 12 }, formatter: '{b}: {d}%' },
  legend: { orient: 'vertical', right: '5%', top: 'center', textStyle: { color: '#94a3b8', fontSize: 11 } },
  series: [{
    type: 'pie', radius: ['40%', '68%'], center: ['40%', '50%'],
    itemStyle: { borderRadius: 6, borderColor: 'rgba(15,23,42,0.6)', borderWidth: 3 },
    label: { show: false },
    emphasis: { label: { show: true, fontSize: 13, color: '#f1f5f9' } },
    data: [
      { value: 45, name: '教学楼', itemStyle: { color: '#34d399' } },
      { value: 30, name: '宿舍区', itemStyle: { color: '#38bdf8' } },
      { value: 15, name: '食 堂', itemStyle: { color: '#fb923c' } },
      { value: 10, name: '交 通', itemStyle: { color: '#a78bfa' } },
    ],
  }],
}))

// ─── 各类型碳排放对比柱状图 ───
const typeBarOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: { trigger: 'axis', backgroundColor: 'rgba(15,23,42,0.88)', borderColor: 'rgba(255,255,255,0.08)', textStyle: { color: '#e2e8f0', fontSize: 12 } },
  legend: { top: 0, right: 0, textStyle: { color: '#94a3b8', fontSize: 11 } },
  grid: { top: 36, right: 12, bottom: 28, left: 52 },
  xAxis: { type: 'category', data: ['Q1','Q2','Q3','Q4'], axisLabel: { color: '#475569', fontSize: 11 }, axisLine: { lineStyle: { color: 'rgba(255,255,255,0.08)' } }, axisTick: { show: false } },
  yAxis: { type: 'value', axisLabel: { color: '#475569', fontSize: 10 }, splitLine: { lineStyle: { color: 'rgba(255,255,255,0.05)', type: 'dashed' } } },
  series: [
    { name: '直接排放', type: 'bar', stack: 'total', barMaxWidth: 40, data: [28,32,38,25], itemStyle: { color: '#ef4444', borderRadius: [0,0,0,0] } },
    { name: '间接排放', type: 'bar', stack: 'total', barMaxWidth: 40, data: [45,50,55,42], itemStyle: { color: '#fb923c' } },
    { name: '其他',     type: 'bar', stack: 'total', barMaxWidth: 40, data: [12,15,18,10], itemStyle: { color: '#34d399', borderRadius: [4,4,0,0] } },
  ],
}))
</script>

<template>
  <div class="page-layout">
    <!-- KPI 卡片 -->
    <div class="kpi-row">
      <div v-for="kpi in [
        { label:'本年累计排放', value:'486.2', unit:'tCO₂', icon:'🌫', color:'#f87171' },
        { label:'较去年同期',   value:'-12.3', unit:'%',    icon:'📉', color:'#34d399' },
        { label:'碳强度指数',   value:'0.42',  unit:'kg/m²', icon:'🏢', color:'#38bdf8' },
        { label:'碳汇抵消量',   value:'28.6',  unit:'tCO₂', icon:'🌱', color:'#a78bfa' },
      ]" :key="kpi.label" class="glass-card kpi-card">
        <div class="kpi-icon" :style="{ color: kpi.color }">{{ kpi.icon }}</div>
        <div>
          <p class="kpi-label">{{ kpi.label }}</p>
          <div class="kpi-value-row">
            <span class="kpi-value" :style="{ color: kpi.color }">{{ kpi.value }}</span>
            <span class="kpi-unit">{{ kpi.unit }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 月度趋势 + 来源饼图 -->
    <div class="chart-row-3">
      <div class="glass-card chart-block span-2">
        <p class="section-title">📈 月度碳排放趋势（今年 vs 去年）</p>
        <VChart class="chart-fill" :option="monthTrendOption" autoresize />
      </div>
      <div class="glass-card chart-block">
        <p class="section-title">🥧 排放来源构成</p>
        <VChart class="chart-fill" :option="sourcePieOption" autoresize />
      </div>
    </div>

    <!-- 季度对比 + 减排进度 -->
    <div class="chart-row">
      <div class="glass-card chart-block">
        <p class="section-title">📊 季度碳排放分类对比</p>
        <VChart class="chart-fill" :option="typeBarOption" autoresize />
      </div>
      <!-- 减排目标进度卡片 -->
      <div class="glass-card target-card">
        <p class="section-title" style="margin-bottom:20px">🎯 年度减排目标进度</p>
        <div v-for="item in [
          { label:'教学楼减排目标', current:62, target:100, color:'#34d399' },
          { label:'宿舍区减排目标', current:45, target:100, color:'#38bdf8' },
          { label:'食堂减排目标',   current:78, target:100, color:'#fb923c' },
          { label:'交通碳中和目标', current:30, target:100, color:'#a78bfa' },
        ]" :key="item.label" class="progress-item">
          <div class="progress-header">
            <span class="progress-label">{{ item.label }}</span>
            <span class="progress-pct" :style="{ color: item.color }">{{ item.current }}%</span>
          </div>
          <div class="progress-track">
            <div class="progress-fill" :style="{ width: item.current + '%', background: item.color }" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.page-layout { display:flex; flex-direction:column; gap:16px; height:100%; overflow-y:auto; }
.glass-card { background:rgba(255,255,255,0.032); backdrop-filter:blur(12px); border:1px solid rgba(255,255,255,0.07); border-radius:16px; }
.kpi-row { display:grid; grid-template-columns:repeat(4,1fr); gap:12px; flex-shrink:0; }
.kpi-card { padding:16px 20px; display:flex; align-items:center; gap:14px; }
.kpi-icon { font-size:24px; }
.kpi-label { font-size:11px; color:#64748b; }
.kpi-value-row { display:flex; align-items:baseline; gap:4px; margin-top:2px; }
.kpi-value { font-size:22px; font-weight:700; }
.kpi-unit  { font-size:11px; color:#475569; }
.chart-row { display:grid; grid-template-columns:1fr 1fr; gap:16px; flex:1; min-height:220px; }
.chart-row-3 { display:grid; grid-template-columns:1fr 1fr 1fr; gap:16px; flex:1; min-height:220px; }
.chart-block { padding:16px; display:flex; flex-direction:column; }
.chart-fill  { flex:1; min-height:0; }
.span-2 { grid-column: span 2; }
.section-title { font-size:12px; font-weight:600; color:#64748b; letter-spacing:0.08em; text-transform:uppercase; margin-bottom:4px; }
.target-card { padding:20px; }
.progress-item { margin-bottom:16px; }
.progress-header { display:flex; justify-content:space-between; margin-bottom:6px; }
.progress-label { font-size:12px; color:#94a3b8; }
.progress-pct   { font-size:12px; font-weight:700; }
.progress-track { height:6px; background:rgba(255,255,255,0.06); border-radius:9999px; overflow:hidden; }
.progress-fill  { height:100%; border-radius:9999px; transition: width 0.8s ease; }
</style>
