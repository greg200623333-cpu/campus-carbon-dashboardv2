<script setup lang="ts">
import { ref } from 'vue'

// ─── 设置表单数据 ───
const settings = ref({
  schoolName:    '某某大学',
  adminEmail:    'admin@campus.edu.cn',
  refreshRate:   '30',
  alertThreshold: '85',
  autoReport:    true,
  darkMode:      true,
  notifications: true,
  dataRetention: '365',
})

const saved = ref(false)
function saveSettings() {
  saved.value = true
  setTimeout(() => { saved.value = false }, 2000)
}

// ─── 系统信息 ───
const sysInfo = [
  { label: '系统版本',     value: 'v2.4.1' },
  { label: '数据库版本',   value: 'PostgreSQL 15.2' },
  { label: '最后更新',     value: '2025-06-01' },
  { label: '在线传感器',   value: '1,280 / 1,300' },
  { label: '数据存储占用', value: '84.2 GB / 200 GB' },
  { label: '系统运行时长', value: '128 天 14 小时' },
]
</script>

<template>
  <div class="page-layout">
    <div class="two-col">

      <!-- 左列：基础配置 + 通知设置 -->
      <div class="col">
        <!-- 基础配置 -->
        <div class="glass-card settings-card">
          <p class="section-title" style="margin-bottom:20px">⚙️ 基础配置</p>
          <div class="form-group">
            <label class="form-label">学校名称</label>
            <input v-model="settings.schoolName" class="form-input" type="text" />
          </div>
          <div class="form-group">
            <label class="form-label">管理员邮箱</label>
            <input v-model="settings.adminEmail" class="form-input" type="email" />
          </div>
          <div class="form-group">
            <label class="form-label">数据刷新频率（秒）</label>
            <select v-model="settings.refreshRate" class="form-input">
              <option value="10">10 秒</option>
              <option value="30">30 秒</option>
              <option value="60">60 秒</option>
              <option value="300">5 分钟</option>
            </select>
          </div>
          <div class="form-group">
            <label class="form-label">能耗告警阈值（%）</label>
            <input v-model="settings.alertThreshold" class="form-input" type="number" min="50" max="100" />
          </div>
          <div class="form-group">
            <label class="form-label">数据保留天数</label>
            <input v-model="settings.dataRetention" class="form-input" type="number" />
          </div>
        </div>

        <!-- 功能开关 -->
        <div class="glass-card settings-card">
          <p class="section-title" style="margin-bottom:20px">🔔 功能开关</p>
          <div v-for="toggle in [
            { key:'autoReport',    label:'自动生成月报',   desc:'每月1日自动生成能耗报告' },
            { key:'darkMode',      label:'深色模式',       desc:'使用极光黑深色主题' },
            { key:'notifications', label:'实时告警推送',   desc:'超阈值时发送邮件通知' },
          ]" :key="toggle.key" class="toggle-row">
            <div class="toggle-info">
              <p class="toggle-label">{{ toggle.label }}</p>
              <p class="toggle-desc">{{ toggle.desc }}</p>
            </div>
            <div
              class="toggle-switch"
              :class="{ 'toggle-switch--on': (settings as any)[toggle.key] }"
              @click="(settings as any)[toggle.key] = !(settings as any)[toggle.key]"
            >
              <div class="toggle-thumb" />
            </div>
          </div>
        </div>
      </div>

      <!-- 右列：系统信息 + 操作按钮 -->
      <div class="col">
        <!-- 系统状态 -->
        <div class="glass-card settings-card">
          <p class="section-title" style="margin-bottom:20px">🖥️ 系统信息</p>
          <div v-for="info in sysInfo" :key="info.label" class="info-row">
            <span class="info-label">{{ info.label }}</span>
            <span class="info-value">{{ info.value }}</span>
          </div>
          <!-- 存储进度条 -->
          <div style="margin-top:16px;">
            <div style="display:flex;justify-content:space-between;margin-bottom:6px;">
              <span style="font-size:11px;color:#64748b;">存储空间使用率</span>
              <span style="font-size:11px;color:#fbbf24;">42.1%</span>
            </div>
            <div class="progress-track">
              <div class="progress-fill" style="width:42.1%;background:#fbbf24" />
            </div>
          </div>
        </div>

        <!-- 操作区 -->
        <div class="glass-card settings-card">
          <p class="section-title" style="margin-bottom:20px">🛠️ 系统操作</p>
          <div class="btn-grid">
            <button class="action-btn action-btn--primary" @click="saveSettings">
              <span>{{ saved ? '✅ 已保存' : '💾 保存设置' }}</span>
            </button>
            <button class="action-btn action-btn--secondary">
              <span>📤 导出数据</span>
            </button>
            <button class="action-btn action-btn--secondary">
              <span>🔄 同步传感器</span>
            </button>
            <button class="action-btn action-btn--danger">
              <span>🗑️ 清除缓存</span>
            </button>
          </div>
        </div>

        <!-- 操作日志 -->
        <div class="glass-card settings-card log-card">
          <p class="section-title" style="margin-bottom:14px">📜 操作日志</p>
          <ul class="log-list">
            <li v-for="log in [
              { time:'09:12', text:'管理员修改了告警阈值',       level:'info'  },
              { time:'08:45', text:'系统自动同步传感器数据',     level:'info'  },
              { time:'07:30', text:'理工楼 A 触发超载告警',      level:'warn'  },
              { time:'06:00', text:'自动生成昨日能耗报告',       level:'info'  },
              { time:'昨日',  text:'食堂热水管道泄漏传感器报警', level:'error' },
            ]" :key="log.time" class="log-item">
              <span class="log-dot" :style="{ background: log.level==='error'?'#f87171':log.level==='warn'?'#fbbf24':'#34d399' }" />
              <span class="log-time">{{ log.time }}</span>
              <span class="log-text">{{ log.text }}</span>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.page-layout { display:flex; flex-direction:column; height:100%; overflow-y:auto; }
.glass-card { background:rgba(255,255,255,0.032); backdrop-filter:blur(12px); border:1px solid rgba(255,255,255,0.07); border-radius:16px; }
.two-col { display:grid; grid-template-columns:1fr 1fr; gap:16px; }
.col { display:flex; flex-direction:column; gap:16px; }
.settings-card { padding:20px; }
.section-title { font-size:12px; font-weight:600; color:#64748b; letter-spacing:0.08em; text-transform:uppercase; }
.form-group { margin-bottom:14px; }
.form-label { display:block; font-size:11px; color:#64748b; margin-bottom:6px; }
.form-input {
  width:100%; padding:8px 12px;
  background:rgba(255,255,255,0.05);
  border:1px solid rgba(255,255,255,0.08);
  border-radius:8px; color:#e2e8f0; font-size:13px;
  outline:none; transition:border-color 0.2s;
}
.form-input:focus { border-color:rgba(52,211,153,0.4); }
option { background:#1e293b; }
.toggle-row { display:flex; align-items:center; justify-content:space-between; padding:10px 0; border-bottom:1px solid rgba(255,255,255,0.04); }
.toggle-row:last-child { border-bottom:none; }
.toggle-label { font-size:13px; color:#e2e8f0; font-weight:500; }
.toggle-desc  { font-size:11px; color:#475569; margin-top:2px; }
.toggle-switch {
  width:40px; height:22px; border-radius:11px;
  background:rgba(255,255,255,0.1);
  position:relative; cursor:pointer; transition:background 0.2s; flex-shrink:0;
}
.toggle-switch--on { background:rgba(52,211,153,0.5); }
.toggle-thumb {
  position:absolute; top:3px; left:3px;
  width:16px; height:16px; border-radius:50%;
  background:#fff; transition:transform 0.2s;
}
.toggle-switch--on .toggle-thumb { transform: translateX(18px); }
.info-row { display:flex; justify-content:space-between; align-items:center; padding:8px 0; border-bottom:1px solid rgba(255,255,255,0.04); }
.info-row:last-child { border-bottom:none; }
.info-label { font-size:12px; color:#64748b; }
.info-value { font-size:12px; color:#94a3b8; font-weight:500; }
.progress-track { height:6px; background:rgba(255,255,255,0.06); border-radius:9999px; overflow:hidden; }
.progress-fill  { height:100%; border-radius:9999px; }
.btn-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
.action-btn {
  padding:10px; border-radius:10px; font-size:12px; font-weight:600;
  border:1px solid; cursor:pointer; transition:all 0.2s; text-align:center;
}
.action-btn--primary   { background:rgba(52,211,153,0.15); color:#34d399; border-color:rgba(52,211,153,0.3); }
.action-btn--primary:hover { background:rgba(52,211,153,0.25); }
.action-btn--secondary { background:rgba(255,255,255,0.04); color:#94a3b8; border-color:rgba(255,255,255,0.08); }
.action-btn--secondary:hover { background:rgba(255,255,255,0.08); color:#e2e8f0; }
.action-btn--danger    { background:rgba(248,113,113,0.1); color:#f87171; border-color:rgba(248,113,113,0.25); }
.action-btn--danger:hover { background:rgba(248,113,113,0.2); }
.log-card { flex:1; }
.log-list { display:flex; flex-direction:column; gap:8px; }
.log-item { display:flex; align-items:center; gap:8px; font-size:11px; }
.log-dot  { width:6px; height:6px; border-radius:50%; flex-shrink:0; }
.log-time { color:#334155; width:36px; flex-shrink:0; }
.log-text { color:#64748b; }
</style>
