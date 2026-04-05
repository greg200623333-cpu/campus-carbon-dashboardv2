<script setup lang="ts">
import { computed } from 'vue'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { LineChart, BarChart } from 'echarts/charts'
import { GridComponent, TooltipComponent, LegendComponent } from 'echarts/components'

use([CanvasRenderer, LineChart, BarChart, GridComponent, TooltipComponent, LegendComponent])

interface ECParams { name: string; value: number; dataIndex: number; [key: string]: unknown }

// ─── 7天用电量趋势 ───
const weekTrendOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: { trigger: 'axis', backgroundColor: 'rgba(15,23,42,0.88)', borderColor: 'rgba(255,255,255,0.08)', textStyle: { color: '#e2e8f0', fontSize: 12 } },
  legend: { top: 0, right: 0, textStyle: { color: '#94a3b8', fontSize: 11 } },
  grid: { top: 36, right: 12, bottom: 28, left: 48 },
  xAxis: { type: 'category', data: ['周一','周二','周三','周四','周五','周六','周日'], axisLabel: { color: '#475569', fontSize: 11 }, axisLine: { lineStyle: { color: 'rgba(255,255,255,0.08)' } }, axisTick: { show: false } },
  yAxis: { type: 'value', axisLabel: { color: '#475569', fontSize: 10 }, splitLine: { lineStyle: { color: 'rgba(255,255,255,0.05)', type: 'dashed' } } },
  series: [
    { name: '电力kW', type: 'line', smooth: true, symbol: 'circle', symbolSize: 6, data: [1820,2100,1950,2300,2150,1600,1400], lineStyle: { color: '#34d399', width: 2 }, itemStyle: { color: '#34d399' }, areaStyle: { color: { type:'linear',x:0,y:0,x2:0,y2:1, colorStops:[{offset:0,color:'rgba(52,211,153,0.3)'},{offset:1,color:'rgba(52,211,153,0)'}] } } },
    { name: '水耗m³', type: 'line', smooth: true, symbol: 'circle', symbolSize: 6, data: [320,380,290,410,360,240,200], lineStyle: { color: '#38bdf8', width: 2 }, itemStyle: { color: '#38bdf8' }, areaStyle: { color: { type:'linear',x:0,y:0,x2:0,y2:1, colorStops:[{offset:0,color:'rgba(56,189,248,0.25)'},{offset:1,color:'rgba(56,189,248,0)'}] } } },
  ],
}))

// ─── 各楼宇今日用电柱状图 ───
const buildingBarOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: {
    trigger: 'axis',
    backgroundColor: 'rgba(15,23,42,0.88)',
    borderColor: 'rgba(255,255,255,0.08)',
    textStyle: { color: '#e2e8f0', fontSize: 12 },
    formatter: (p: unknown) => { const l = p as ECParams[]; return `${l[0].name}：${l[0].value} kW` },
  },
  grid: { top: 16, right: 20, bottom: 28, left: 8, containLabel: true },
  xAxis: { type: 'category', data: ['理工A','图书馆','综合B','实验C','体育馆','行政楼','宿舍区'], axisLabel: { color: '#475569', fontSize: 10 }, axisLine: { lineStyle: { color: 'rgba(255,255,255,0.08)' } }, axisTick: { show: false } },
  yAxis: { type: 'value', axisLabel: { color: '#475569', fontSize: 10 }, splitLine: { lineStyle: { color: 'rgba(255,255,255,0.05)', type: 'dashed' } } },
  series: [{
    type: 'bar', barMaxWidth: 28,
    data: [820,740,610,490,380,520,680],
    itemStyle: {
      borderRadius: [4,4,0,0],
      color: (p: unknown) => {
        const colors = ['#ef4444','#f97316','#eab308','#84cc16','#34d399','#38bdf8','#a78bfa']
        const idx = (p as ECParams).dataIndex
        return { type:'linear',x:0,y:0,x2:0,y2:1, colorStops:[{offset:0,color:colors[idx]},{offset:1,color:colors[idx]+'55'}] }
      },
    },
    showBackground: true,
    backgroundStyle: { color: 'rgba(255,255,255,0.03)', borderRadius: [4,4,0,0] },
  }],
}))

// ─── 实时能耗监控表格数据 ───
const tableData = [
  { building: '理工楼 A', power: '820 kW', water: '42 m³', gas: '18 m³', status: '超载', statusColor: '#f87171' },
  { building: '图书馆',   power: '740 kW', water: '38 m³', gas: '12 m³', status: '正常', statusColor: '#34d399' },
  { building: '综合楼 B', power: '610 kW', water: '31 m³', gas: '10 m³', status: '正常', statusColor: '#34d399' },
  { building: '实验楼 C', power: '490 kW', water: '25 m³', gas: '8 m³',  status: '预警', statusColor: '#fbbf24' },
  { building: '体育馆',   power: '380 kW', water: '48 m³', gas: '6 m³',  status: '正常', statusColor: '#34d399' },
  { building: '行政楼',   power: '520 kW', water: '22 m³', gas: '14 m³', status: '正常', statusColor: '#34d399' },
]
</script>

<template>
  <div class="page-layout">
    <!-- 顶部 KPI 卡片行 -->
    <div class="kpi-row">
      <div v-for="kpi in [
        { label:'本月总用电', value:'124,820', unit:'kW·h', icon:'⚡', color:'#34d399' },
        { label:'本月总用水', value:'8,640',   unit:'m³',   icon:'💧', color:'#38bdf8' },
        { label:'本月总用气', value:'2,180',   unit:'m³',   icon:'🔥', color:'#fb923c' },
        { label:'同比上月',   value:'-8.4',    unit:'%',    icon:'📉', color:'#a78bfa' },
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

    <!-- 图表行 -->
    <div class="chart-row">
      <div class="glass-card chart-block">
        <p class="section-title">📈 近7日能耗趋势</p>
        <VChart class="chart-fill" :option="weekTrendOption" autoresize />
      </div>
      <div class="glass-card chart-block">
        <p class="section-title">🏢 各楼宇今日用电</p>
        <VChart class="chart-fill" :option="buildingBarOption" autoresize />
      </div>
    </div>

    <!-- 实时监控表格 -->
    <div class="glass-card table-block">
      <p class="section-title" style="margin-bottom:12px">📋 实时能耗监控</p>
      <table class="data-table">
        <thead>
          <tr>
            <th>楼宇名称</th><th>电力消耗</th><th>水资源消耗</th><th>燃气消耗</th><th>运行状态</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="row in tableData" :key="row.building">
            <td class="td-name">{{ row.building }}</td>
            <td>{{ row.power }}</td>
            <td>{{ row.water }}</td>
            <td>{{ row.gas }}</td>
            <td>
              <span class="status-badge" :style="{ color: row.statusColor, borderColor: row.statusColor + '44', background: row.statusColor + '15' }">
                {{ row.status }}
              </span>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.page-layout { display:flex; flex-direction:column; gap:16px; height:100%; overflow-y:auto; }
.kpi-row { display:grid; grid-template-columns:repeat(4,1fr); gap:12px; flex-shrink:0; }
.glass-card { background:rgba(255,255,255,0.032); backdrop-filter:blur(12px); border:1px solid rgba(255,255,255,0.07); border-radius:16px; }
.kpi-card { padding:16px 20px; display:flex; align-items:center; gap:14px; }
.kpi-icon { font-size:24px; }
.kpi-label { font-size:11px; color:#64748b; }
.kpi-value-row { display:flex; align-items:baseline; gap:4px; margin-top:2px; }
.kpi-value { font-size:22px; font-weight:700; }
.kpi-unit  { font-size:11px; color:#475569; }
.chart-row { display:grid; grid-template-columns:1fr 1fr; gap:16px; flex:1; min-height:240px; }
.chart-block { padding:16px; display:flex; flex-direction:column; }
.chart-fill  { flex:1; min-height:0; }
.section-title { font-size:12px; font-weight:600; color:#64748b; letter-spacing:0.08em; text-transform:uppercase; margin-bottom:4px; }
.table-block { padding:16px; flex-shrink:0; }
.data-table { width:100%; border-collapse:collapse; font-size:12px; }
.data-table th { text-align:left; padding:8px 12px; color:#475569; font-weight:600; font-size:11px; border-bottom:1px solid rgba(255,255,255,0.06); }
.data-table td { padding:10px 12px; color:#94a3b8; border-bottom:1px solid rgba(255,255,255,0.04); }
.data-table tr:hover td { background:rgba(255,255,255,0.02); }
.td-name { color:#e2e8f0; font-weight:500; }
.status-badge { padding:2px 10px; border-radius:9999px; font-size:11px; font-weight:600; border:1px solid; }
</style>
