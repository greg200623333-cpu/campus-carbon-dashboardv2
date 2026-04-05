<script setup lang="ts">
import { ref, computed } from 'vue'
import VChart from 'vue-echarts'
import { use } from 'echarts/core'
import { CanvasRenderer } from 'echarts/renderers'
import { RadarChart, BarChart } from 'echarts/charts'
import { RadarComponent, GridComponent, TooltipComponent, LegendComponent } from 'echarts/components'

use([CanvasRenderer, RadarChart, BarChart, RadarComponent, GridComponent, TooltipComponent, LegendComponent])

// ─── 节能建议列表 ───
const suggestions = ref([
  { id:1, title:'理工楼 A 空调系统升级', saving:'预计节省 120 kW/日', priority:'高优先级', color:'#f87171', done: false },
  { id:2, title:'图书馆照明改为 LED',     saving:'预计节省 45 kW/日',  priority:'中优先级', color:'#fbbf24', done: false },
  { id:3, title:'食堂热水管道保温改造',    saving:'预计节省 30 kW/日',  priority:'中优先级', color:'#fbbf24', done: true  },
  { id:4, title:'宿舍区智能电表部署',      saving:'预计节省 80 kW/日',  priority:'低优先级', color:'#34d399', done: false },
  { id:5, title:'校园光伏板扩容方案',      saving:'预计节省 200 kW/日', priority:'高优先级', color:'#f87171', done: false },
  { id:6, title:'行政楼设备待机管理',      saving:'预计节省 25 kW/日',  priority:'低优先级', color:'#34d399', done: true  },
])

// ─── 楼宇能效雷达图 ───
const radarOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: { backgroundColor: 'rgba(15,23,42,0.88)', borderColor: 'rgba(255,255,255,0.08)', textStyle: { color: '#e2e8f0', fontSize: 12 } },
  legend: { bottom: 0, textStyle: { color: '#94a3b8', fontSize: 11 } },
  radar: {
    indicator: [
      { name: '用电效率', max: 100 },
      { name: '用水效率', max: 100 },
      { name: '通风效率', max: 100 },
      { name: '照明效率', max: 100 },
      { name: '设备利用', max: 100 },
    ],
    shape: 'polygon',
    splitNumber: 4,
    axisName: { color: '#64748b', fontSize: 11 },
    splitLine: { lineStyle: { color: 'rgba(255,255,255,0.06)' } },
    splitArea: { areaStyle: { color: ['rgba(255,255,255,0.02)', 'rgba(255,255,255,0.01)'] } },
    axisLine:  { lineStyle: { color: 'rgba(255,255,255,0.08)' } },
  },
  series: [{
    type: 'radar',
    data: [
      { name: '理工楼 A', value: [62, 75, 55, 80, 68], lineStyle: { color: '#34d399' }, areaStyle: { color: 'rgba(52,211,153,0.15)' }, itemStyle: { color: '#34d399' } },
      { name: '图书馆',   value: [85, 88, 90, 92, 80], lineStyle: { color: '#38bdf8' }, areaStyle: { color: 'rgba(56,189,248,0.15)' }, itemStyle: { color: '#38bdf8' } },
    ],
  }],
}))

// ─── 节能措施效果对比柱状图 ───
const effectBarOption = computed(() => ({
  backgroundColor: 'transparent',
  tooltip: { trigger: 'axis', backgroundColor: 'rgba(15,23,42,0.88)', borderColor: 'rgba(255,255,255,0.08)', textStyle: { color: '#e2e8f0', fontSize: 12 } },
  legend: { top: 0, right: 0, textStyle: { color: '#94a3b8', fontSize: 11 } },
  grid: { top: 36, right: 12, bottom: 32, left: 8, containLabel: true },
  xAxis: { type: 'category', data: ['1月','2月','3月','4月','5月','6月'], axisLabel: { color: '#475569', fontSize: 10 }, axisLine: { lineStyle: { color: 'rgba(255,255,255,0.08)' } }, axisTick: { show: false } },
  yAxis: { type: 'value', axisLabel: { color: '#475569', fontSize: 10 }, splitLine: { lineStyle: { color: 'rgba(255,255,255,0.05)', type: 'dashed' } } },
  series: [
    { name: '节省电量kW', type: 'bar', barMaxWidth: 20, data: [180, 220, 195, 260, 310, 280], itemStyle: { color: { type:'linear',x:0,y:0,x2:0,y2:1, colorStops:[{offset:0,color:'#34d399'},{offset:1,color:'#34d39944'}] }, borderRadius: [4,4,0,0] } },
    { name: '节省费用¥', type: 'bar', barMaxWidth: 20, data: [1260,1540,1365,1820,2170,1960], itemStyle: { color: { type:'linear',x:0,y:0,x2:0,y2:1, colorStops:[{offset:0,color:'#fbbf24'},{offset:1,color:'#fbbf2444'}] }, borderRadius: [4,4,0,0] } },
  ],
}))

const totalSaved = computed(() => suggestions.value.filter(s => s.done).length)
</script>

<template>
  <div class="page-layout">
    <!-- KPI 卡片 -->
    <div class="kpi-row">
      <div v-for="kpi in [
        { label:'已节省电量', value:'1,240',  unit:'kW',  icon:'⚡', color:'#34d399' },
        { label:'节省费用',   value:'¥8,680', unit:'元',  icon:'💰', color:'#fbbf24' },
        { label:'优化方案数', value:'6',      unit:'项',  icon:'📋', color:'#38bdf8' },
        { label:'已完成方案', value: String(totalSaved), unit:'项', icon:'✅', color:'#a78bfa' },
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
        <p class="section-title">🕸 楼宇能效雷达对比</p>
        <VChart class="chart-fill" :option="radarOption" autoresize />
      </div>
      <div class="glass-card chart-block">
        <p class="section-title">📊 节能措施成效（近6月）</p>
        <VChart class="chart-fill" :option="effectBarOption" autoresize />
      </div>
    </div>

    <!-- 节能建议任务列表 -->
    <div class="glass-card suggestion-card">
      <p class="section-title" style="margin-bottom:14px">💡 节能优化建议清单</p>
      <div class="suggestion-list">
        <div
          v-for="item in suggestions"
          :key="item.id"
          class="suggestion-item"
          :class="{ 'suggestion-item--done': item.done }"
          @click="item.done = !item.done"
        >
          <!-- 完成状态圆圈 -->
          <div class="check-circle" :style="item.done ? { background: '#34d399', borderColor: '#34d399' } : { borderColor: 'rgba(255,255,255,0.15)' }">
            <span v-if="item.done" style="color:#0f172a;font-size:10px;font-weight:bold;">✓</span>
          </div>
          <div class="suggestion-body">
            <p class="suggestion-title" :class="{ 'line-through': item.done }">{{ item.title }}</p>
            <p class="suggestion-saving">{{ item.saving }}</p>
          </div>
          <span class="priority-badge" :style="{ color: item.color, borderColor: item.color + '44', background: item.color + '15' }">
            {{ item.priority }}
          </span>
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
.chart-block { padding:16px; display:flex; flex-direction:column; }
.chart-fill  { flex:1; min-height:0; }
.section-title { font-size:12px; font-weight:600; color:#64748b; letter-spacing:0.08em; text-transform:uppercase; }
.suggestion-card { padding:16px; flex-shrink:0; }
.suggestion-list { display:flex; flex-direction:column; gap:8px; }
.suggestion-item {
  display:flex; align-items:center; gap:14px;
  padding:12px 16px; border-radius:12px;
  border:1px solid rgba(255,255,255,0.05);
  background:rgba(255,255,255,0.02);
  cursor:pointer; transition:all 0.2s;
}
.suggestion-item:hover { background:rgba(255,255,255,0.05); border-color:rgba(255,255,255,0.1); }
.suggestion-item--done { opacity: 0.5; }
.check-circle { width:20px; height:20px; border-radius:50%; border:2px solid; display:flex; align-items:center; justify-content:center; flex-shrink:0; transition:all 0.2s; }
.suggestion-body { flex:1; min-width:0; }
.suggestion-title  { font-size:13px; color:#e2e8f0; font-weight:500; }
.suggestion-saving { font-size:11px; color:#475569; margin-top:2px; }
.line-through { text-decoration: line-through; color:#475569; }
.priority-badge { padding:2px 10px; border-radius:9999px; font-size:11px; font-weight:600; border:1px solid; flex-shrink:0; }
</style>
