<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>皮克敏 Bloom｜當月活動任務檢核進度表</title>
  <!-- 載入 Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- 載入 Google Fonts: Inter 與 Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Noto Sans TC', 'system-ui', 'sans-serif'],
            mono: ['ui-monospace', 'SFMono-Regular', 'Menlo', 'Monaco', 'Consolas', 'monospace']
          }
        }
      }
    };
  </script>
  <style>
    /* 輪次切換向左／向右滑動進場動畫 */
    @keyframes roundSlideInFromRight {
      0% {
        opacity: 0;
        transform: translateX(48px);
      }
      100% {
        opacity: 1;
        transform: translateX(0);
      }
    }

    @keyframes roundSlideInFromLeft {
      0% {
        opacity: 0;
        transform: translateX(-48px);
      }
      100% {
        opacity: 1;
        transform: translateX(0);
      }
    }

    .animate-round-next {
      animation: roundSlideInFromRight 0.36s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    .animate-round-prev {
      animation: roundSlideInFromLeft 0.36s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    /* 蘑菇逐顆打擊勾選微動畫 */
    @keyframes mushroomPop {
      0% { transform: scale(0.88); }
      60% { transform: scale(1.12); }
      100% { transform: scale(1); }
    }

    .mushroom-hit-pop {
      animation: mushroomPop 0.24s cubic-bezier(0.22, 1, 0.36, 1);
    }
  </style>
</head>
<body class="min-h-screen bg-[#f2f9ee] bg-[radial-gradient(#cce7be_1px,transparent_1px)] [background-size:18px_18px] text-slate-800 font-sans antialiased selection:bg-emerald-600 selection:text-white overflow-x-hidden">

  <!-- 頂部多彩花叢裝飾橫幅（呼應皮克敏花朵綻放主題） -->
  <div class="w-full overflow-hidden bg-gradient-to-r from-sky-100/80 via-emerald-100/70 to-amber-100/80 border-b border-emerald-200/70">
    <div class="max-w-3xl mx-auto px-4 pt-2 pb-1 flex items-end justify-between text-lg sm:text-xl select-none tracking-widest opacity-90" aria-hidden="true">
      <span>🪻🌱🌼</span>
      <span>🌷🌿🌺</span>
      <span>🌻🍀🌸</span>
      <span class="hidden sm:inline">🪻🌱🌼</span>
      <span class="hidden sm:inline">🌷🌿🌺</span>
    </div>
  </div>

  <!-- 主容器 -->
  <div class="main-wrapper max-w-3xl mx-auto px-3.5 sm:px-6 py-4 sm:py-6 space-y-4">

    <!-- 1. 皮克敏 Bloom 清新頂部看板 -->
    <header class="bg-white/95 backdrop-blur-xs rounded-3xl shadow-[0_6px_24px_-6px_rgba(16,185,129,0.14)] border-2 border-emerald-200/90 overflow-hidden">
      <div class="h-2 bg-gradient-to-r from-emerald-400 via-lime-400 to-teal-400"></div>
      <div class="p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3.5">
        <div class="flex items-start sm:items-center min-w-0 flex-1">
          <div class="min-w-0 flex-1">
            <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
              <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-[10px] sm:text-[11px] font-black tracking-wider bg-emerald-100 text-emerald-800 border border-emerald-200">
                PIKMIN BLOOM
              </span>
              <span id="headerMonthBadge" class="inline-flex items-center px-2.5 py-0.5 rounded-full text-[11px] font-extrabold bg-amber-100/90 text-amber-800">
                2026年12月 活動挑戰
              </span>
              <span id="headerRoundBadge" class="inline-flex items-center px-2.5 py-0.5 rounded-full text-[11px] font-black bg-teal-600 text-white shadow-2xs">
                第 1 輪
              </span>
            </div>
            <h1 id="headerEventTitle" class="text-lg sm:text-xl font-black tracking-tight text-slate-900 mt-1">
              手搖鈴飾品皮克敏活動
            </h1>
          </div>
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" onclick="openBackupModal()"
            class="px-3 py-2 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold shadow-2xs transition cursor-pointer">
            一鍵備份試算表
          </button>
          <button type="button" onclick="openRestoreModal()"
            class="px-3 py-2 rounded-2xl bg-sky-50 hover:bg-sky-100 text-sky-800 border border-sky-200 text-xs font-extrabold transition cursor-pointer">
            還原
          </button>
        </div>
      </div>
    </header>
    <!-- 4. 可左右滑動轉場的輪次進度視窗（儀表板 + 篩選 + Stage 1~4 大卡片） -->
    <div id="roundViewportWrapper" class="overflow-hidden">
      <div id="roundSlideContainer" class="space-y-4">

        <!-- 檢核進度總覽儀表板 -->
        <section class="bg-white/95 backdrop-blur-xs rounded-3xl shadow-[0_6px_24px_-6px_rgba(16,185,129,0.12)] border border-emerald-200/90 p-4 sm:p-5 space-y-4">
          <div class="flex items-center justify-between gap-2 pb-2 border-b border-emerald-100/80">
            <div class="flex items-center gap-2">
              <span id="dashboardRoundPill" class="px-2.5 py-0.5 rounded-xl bg-emerald-600 text-white text-xs font-black tracking-wide">
                第 1 輪進度
              </span>
              <span id="dashboardRoundHint" class="text-xs font-bold text-slate-500">
                完成本輪全部階段可進入下一輪挑戰
              </span>
            </div>
            <span id="totalRoundsIndicator" class="text-[11px] font-mono font-bold text-emerald-700 bg-emerald-50 px-2 py-0.5 rounded-lg border border-emerald-200">
              目前第 1 / 1 輪
            </span>
          </div>

          <div class="grid grid-cols-3 gap-2.5 sm:gap-3.5 items-stretch">
            <!-- 左：SVG 動態環形進度 -->
            <div class="flex items-center gap-2.5 sm:gap-3 bg-gradient-to-br from-emerald-50 to-lime-50/70 rounded-2xl p-2.5 sm:p-3 border border-emerald-200/70">
              <div class="relative w-12 h-12 sm:w-14 sm:h-14 shrink-0 flex items-center justify-center">
                <svg class="w-full h-full -rotate-90" viewBox="0 0 36 36">
                  <circle cx="18" cy="18" r="15" fill="none" stroke="#d1fae5" stroke-width="3.6"></circle>
                  <circle id="overallRingCircle" cx="18" cy="18" r="15" fill="none" stroke="#10b981" stroke-width="3.6"
                    stroke-linecap="round" stroke-dasharray="94.25" stroke-dashoffset="94.25"
                    class="transition-all duration-500"></circle>
                </svg>
                <span id="overallPctText" class="absolute text-[11px] sm:text-xs font-black text-emerald-800 font-mono">0%</span>
              </div>
              <div class="min-w-0">
                <div class="text-[11px] font-extrabold text-emerald-700">本輪達成率</div>
                <div id="overallStepsRatio" class="text-xs sm:text-sm font-black text-slate-800 font-mono truncate mt-0.5">0 / 31</div>
              </div>
            </div>

            <!-- 中：已完成任務數 -->
            <div class="bg-gradient-to-br from-teal-50/80 to-emerald-50/50 rounded-2xl p-2.5 sm:p-3 border border-teal-200/70 flex flex-col items-center justify-center text-center">
              <div id="completedCountNum" class="text-2xl sm:text-3xl font-black text-emerald-600 font-mono leading-none">0</div>
              <div class="text-[11px] sm:text-xs font-extrabold text-slate-600 mt-1.5">已完成任務</div>
            </div>

            <!-- 右：還剩幾項任務 -->
            <div class="bg-gradient-to-br from-rose-50/90 to-amber-50/60 rounded-2xl p-2.5 sm:p-3 border border-rose-200/80 flex flex-col items-center justify-center text-center">
              <div id="remainingCountNum" class="text-2xl sm:text-3xl font-black text-rose-500 font-mono leading-none">31</div>
              <div class="text-[11px] sm:text-xs font-extrabold text-slate-600 mt-1.5">還剩幾項任務</div>
            </div>
          </div>

          <!-- 細緻漸層進度條 -->
          <div class="w-full h-2.5 bg-emerald-100/90 rounded-full overflow-hidden p-0.5">
            <div id="overallProgressBar" class="h-full bg-gradient-to-r from-emerald-500 via-lime-400 to-teal-400 transition-all duration-300 rounded-full" style="width: 0%"></div>
          </div>

          <!-- 每日 3 次免費打菇扣打 & 預計全破日期提示 -->
          <div class="pt-2.5 border-t border-emerald-100/80 flex flex-col gap-2">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2.5">
              <div class="flex flex-wrap items-center gap-2">
                <span class="text-xs font-extrabold text-slate-700 inline-flex items-center gap-1">
                  <span>🍄</span>
                  <span>今日免費打菇（剩 <span id="remainQuotaSpan" class="text-amber-600 font-mono font-black">3</span>/3）：</span>
                </span>
                <div id="mushroomQuotaButtons" class="inline-flex items-center gap-1.5">
                  <!-- JS 動態渲染 0, 1, 2, 3 -->
                </div>
              </div>

              <div id="forecastBannerBadge" class="text-xs font-extrabold px-3 py-1.5 rounded-xl bg-sky-50 text-sky-800 border border-sky-200">
                <!-- JS 動態渲染預計完成日 -->
              </div>
            </div>

            <p class="text-[11px] text-slate-500 leading-relaxed">
              💡 <strong>操作說明：</strong>請點選「今天已打幾次」（例如今天已打 1 顆就按 <span class="font-mono font-bold text-slate-700">1次</span>，剩餘額度會變為 <span class="font-mono font-bold text-amber-700">2/3</span>），系統會依每天 3 次免費額度自動重算後續日期；跨日會自動歸零恢復 3/3。
            </p>
          </div>
        </section>

        <!-- 階段快速切換 & 篩選列（全部 / 未完成 / 已完成） -->
        <section class="space-y-2.5">
          <!-- Stage 1 ~ 4 階段頁籤 -->
          <div id="stageTabsContainer" class="flex items-center gap-2 overflow-x-auto pb-1">
            <!-- JS 動態渲染全部階段 + Stage 1 ~ 4 -->
          </div>

          <!-- 狀態篩選列 + 活動日期與重設 -->
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div class="inline-flex items-center gap-1 bg-white/95 p-1 rounded-2xl border border-emerald-200/90 shadow-2xs">
              <button type="button" data-status-filter="ALL" onclick="setStatusFilter('ALL')"
                class="status-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-extrabold transition cursor-pointer bg-emerald-500 text-white shadow-2xs">
                全部
              </button>
              <button type="button" data-status-filter="TODO" onclick="setStatusFilter('TODO')"
                class="status-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold transition cursor-pointer text-slate-600 hover:bg-emerald-50">
                未完成
              </button>
              <button type="button" data-status-filter="DONE" onclick="setStatusFilter('DONE')"
                class="status-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold transition cursor-pointer text-slate-600 hover:bg-emerald-50">
                已完成
              </button>
            </div>

            <div class="flex items-center gap-2">
              <button type="button" onclick="toggleSettingsDrawer()"
                class="px-3 py-2 rounded-2xl bg-white/95 hover:bg-emerald-50 text-slate-700 border border-emerald-200/90 text-xs font-bold transition cursor-pointer shadow-2xs">
                ⚙️ 活動日期
              </button>
              <button type="button" onclick="applyClassicTemplateConfirm()"
                class="px-3 py-2 rounded-2xl bg-amber-50 hover:bg-amber-100 text-amber-900 border border-amber-200 text-xs font-bold transition cursor-pointer shadow-2xs">
                重設本輪
              </button>
            </div>
          </div>

          <!-- 可收合的活動日期與名稱設定面板 -->
          <div id="settingsDrawer" class="hidden bg-white rounded-3xl border border-emerald-200 p-4 shadow-sm space-y-3">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label for="eventNameInput" class="block text-xs font-bold text-slate-600 mb-1">活動名稱</label>
                <input id="eventNameInput" type="text"
                  class="w-full px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500" />
              </div>
              <div>
                <label for="startDateInput" class="block text-xs font-bold text-slate-600 mb-1">活動開始日</label>
                <input id="startDateInput" type="date"
                  class="w-full px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500" />
              </div>
              <div>
                <label for="endDateInput" class="block text-xs font-bold text-slate-600 mb-1">活動截止日</label>
                <input id="endDateInput" type="date"
                  class="w-full px-3 py-2 text-xs sm:text-sm rounded-xl border border-slate-300 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500" />
              </div>
            </div>
            <div class="flex items-center justify-between text-xs text-slate-500 pt-1">
              <span>今日基準：<strong id="todayLabel" class="font-mono text-slate-700"></strong></span>
              <span>每日免費打菇額度：<strong>3 次</strong>（已勾選完成會自動重算後續日期）</span>
            </div>
          </div>
        </section>

        <!-- 每個 Stage 一張大卡片（內含多項可勾選任務） -->
        <section id="taskListContainer" class="space-y-4">
          <!-- 由 JS 動態渲染 Stage 1 ~ Stage 4 大卡片 -->
        </section>

      </div>
    </div>

    <!-- 5. 底部輪次切換導覽列（上一輪 / 輪次指示 / 下一輪向左滑動按鈕） -->
    <section class="bg-white/95 backdrop-blur-xs rounded-3xl shadow-[0_6px_24px_-6px_rgba(16,185,129,0.14)] border-2 border-emerald-200/90 p-3.5 sm:p-4">
      <div class="flex items-center justify-between gap-2.5">
        <button type="button" id="prevRoundBtn" onclick="goToPrevRound()"
          class="inline-flex items-center justify-center gap-1.5 px-3.5 sm:px-4 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 disabled:opacity-40 disabled:pointer-events-none text-slate-700 font-extrabold text-xs sm:text-sm transition cursor-pointer shrink-0">
          <span>←</span>
          <span>上一輪</span>
        </button>

        <div id="roundDotsContainer" class="flex items-center justify-center gap-1.5 flex-wrap px-1">
          <!-- JS 動態渲染第 1 輪、第 2 輪...圓點指示器 -->
        </div>

        <button type="button" id="nextRoundBtn" onclick="goToNextRound()"
          class="inline-flex items-center justify-center gap-2 px-4 sm:px-5 py-3 rounded-2xl bg-gradient-to-r from-emerald-500 via-green-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 active:scale-[0.97] text-white font-black text-xs sm:text-sm shadow-md shadow-emerald-500/25 transition cursor-pointer shrink-0">
          <span id="nextRoundBtnLabel">下一輪（第 2 輪）</span>
          <span class="text-base leading-none">→</span>
        </button>
      </div>
    </section>

    <!-- 頁尾說明 -->
    <footer class="text-center text-xs text-slate-500/80 pt-2 pb-6 space-y-1">
      <p>🌱 皮克敏 Bloom 活動任務檢核清單・進度僅存於您目前的裝置瀏覽器，不佔用外部資料庫。</p>
      <p>隨時可按上方「一鍵備份試算表」將完整紀錄帶入 Google 試算表保存。</p>
      <p class="font-mono text-[11px] text-slate-400 pt-1">本網站由AI製作 版本v1.0.0</p>
    </footer>

  </div>

  <!-- ================= 彈窗 1：一鍵備份至 Google 試算表 ================= -->
  <div id="backupModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-3 sm:p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full shadow-2xl border border-emerald-200 overflow-hidden">
      <div class="bg-gradient-to-r from-emerald-500 to-teal-500 text-white px-5 py-4 flex items-center justify-between">
        <h3 class="font-black text-base">📊 一鍵備份至您的 Google 試算表</h3>
        <button type="button" onclick="closeModal('backupModal')" class="text-white/80 hover:text-white p-1 rounded-lg cursor-pointer font-bold">✕</button>
      </div>

      <div class="p-5 space-y-4 text-sm text-slate-700">
        <div class="p-3.5 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-900 space-y-1">
          <p class="font-extrabold">✅ 已自動複製含「欄位標題」的完整表格！</p>
          <p class="text-xs text-emerald-800 leading-relaxed">
            不用自己建欄位！直接開啟新的 Google 試算表，點選 <code class="px-1.5 py-0.5 bg-white rounded font-mono font-bold">A1</code> 貼上（<code class="font-mono font-bold">Ctrl+V</code> 或長按貼上），所有欄位與進度會自動分欄排好。
          </p>
        </div>

        <textarea id="tsvCopyBuffer" class="w-full h-24 text-xs font-mono p-2.5 rounded-2xl border border-slate-300 bg-slate-50 text-slate-600 focus:outline-none" readonly></textarea>

        <div class="flex flex-col sm:flex-row gap-2.5">
          <button type="button" onclick="copyBackupTableAgain()"
            class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-sm shadow-sm transition cursor-pointer">
            <span>📋 再複製一次表格內容</span>
          </button>
          <button type="button" onclick="downloadCsvBackup()"
            class="flex-1 inline-flex items-center justify-center gap-1.5 px-4 py-3 rounded-2xl bg-sky-600 hover:bg-sky-500 text-white font-extrabold text-sm shadow-sm transition cursor-pointer">
            <span>⬇️ 下載 CSV 備份檔</span>
          </button>
        </div>
        <p class="text-[11px] text-slate-500 leading-relaxed">
          💡 <strong>貼心提醒：</strong>手機上若直接開新試算表易受 App 帳號切換影響出現「找不到檔案」，建議直接「下載 CSV 備份檔」保存，或先在自己的試算表建立分頁後貼上複製的表格。
        </p>
      </div>
    </div>
  </div>

  <!-- ================= 彈窗 2：還原備份資料 ================= -->
  <div id="restoreModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-3 sm:p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full shadow-2xl border border-emerald-200 overflow-hidden">
      <div class="bg-gradient-to-r from-sky-500 to-emerald-500 text-white px-5 py-4 flex items-center justify-between">
        <h3 class="font-black text-base">還原試算表 / CSV 備份進度</h3>
        <button type="button" onclick="closeModal('restoreModal')" class="text-white/80 hover:text-white p-1 rounded-lg cursor-pointer font-bold">✕</button>
      </div>

      <div class="p-5 space-y-4 text-sm">
        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
          從先前備份的 Google 試算表全選複製（含標題列）貼到下方，或選擇 CSV 檔案即可還原勾選狀態與進度。
        </p>

        <textarea id="restoreInputArea" rows="6" placeholder="在此貼上從 Google 試算表複製的表格內容..."
          class="w-full p-3 text-xs font-mono rounded-2xl border border-slate-300 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500"></textarea>

        <div class="flex flex-wrap items-center justify-between gap-2">
          <label class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold border border-slate-300 cursor-pointer transition">
            <span>選擇 CSV 檔案</span>
            <input type="file" accept=".csv,.tsv,.txt" onchange="handleCsvFileUpload(event)" class="hidden" />
          </label>

          <div class="flex items-center gap-2">
            <button type="button" onclick="closeModal('restoreModal')"
              class="px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer">
              取消
            </button>
            <button type="button" onclick="executeRestoreFromText()"
              class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-extrabold shadow-sm cursor-pointer">
              確認還原
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ================= 彈窗 3：確認對話框 ================= -->
  <div id="confirmDialogModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-xs p-4">
    <div class="bg-white rounded-3xl max-w-sm w-full shadow-2xl border border-emerald-200 p-5 space-y-4">
      <h3 id="confirmDialogTitle" class="text-base font-black text-slate-900">確認操作</h3>
      <p id="confirmDialogMessage" class="text-xs sm:text-sm text-slate-600 leading-relaxed"></p>
      <div class="flex justify-end gap-2 pt-1">
        <button type="button" onclick="closeModal('confirmDialogModal')"
          class="px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer">
          取消
        </button>
        <button type="button" id="confirmDialogOkBtn"
          class="px-4 py-2 rounded-xl text-xs font-extrabold text-white bg-emerald-600 hover:bg-emerald-500 cursor-pointer">
          確定執行
        </button>
      </div>
    </div>
  </div>

  <!-- 輕量提示條 (Toast) -->
  <div id="toastBanner" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-2 px-4 py-2.5 rounded-2xl bg-slate-900/95 text-white text-xs sm:text-sm font-bold shadow-xl backdrop-blur-xs">
    <span id="toastMessage">已儲存</span>
  </div>

  <!-- =========================================================================
       【系統架構總覽（供後續工程師與 AI 快速閱讀）】
       本檔案為單檔純前端「皮克敏 Bloom 當月活動任務檢核進度表」：
       - 1. 預設任務範本區：定義「手搖鈴飾品皮克敏」第 1～4 階段固定任務（不提供編輯/刪除）。
       - 2. 日期與時間工具區：處理本地日曆日（YYYY-MM-DD）、跨日判斷與日期格式化。
       - 3. 本機儲存與狀態管理區：使用 localStorage 儲存使用者各自進度，支援跨日重置每日 3 次免費打菇。
       - 4. 每日 3 次免費打菇排程引擎：依剩餘免費額度與跨輪次銜接推算各任務／階段／整輪預計完成日。
       - 5. 畫面渲染區：渲染總覽儀表板、篩選列、Stage 1~4 大卡片、蘑菇逐顆勾選與兩段式日期標籤。
       - 6. 互動事件與輪次滑動轉場區：處理勾選、打菇扣打、篩選與左右滑動切換輪次。
       - 7. 免設欄位一鍵備份與還原區：輸出含表頭 TSV/CSV 供貼入 Google 試算表或還原舊紀錄。
       - 8. 彈窗與提示工具區：控制備份、還原、確認對話框與 Toast 提示。
       - 9. 初始化啟動區：綁定事件並執行初次渲染。

       【不可更動或更動時須同步檢查的關鍵項目（請勿隨意破壞）】
       [不可更動] STORAGE_KEY ('pikmin_bloom_event_tracker_v1')：若隨意更改，既有使用者的本機存檔會讀不到。
       [不可更動] FREE_MUSHROOMS_PER_DAY = 3：皮克敏 Bloom 每日免費打菇上限核心規則。
       [不可更動] 任務清單不可新增／編輯／刪除：維持檢核清單一致性與排程推算穩定性。
       [需同步檢查] 跨輪次接續計算（calculateScheduleForecast）與兩段式日期顯示（primaryDateLabel / secondaryDateLabel）。
       [需同步檢查] SHEET_HEADERS 欄位順序與 executeRestoreFromText 的欄位對應邏輯。
       ========================================================================= -->
  <script>
    // =========================================================================
    // 1. 常數與手搖鈴飾品皮克敏活動預設任務範本（第 1 ～ 4 階段）
    //    [不可更動規則] 任務結構由範本固定產生，不開放使用者修改或刪除個別任務。
    // =========================================================================
    const STORAGE_KEY = 'pikmin_bloom_event_tracker_v1'; // [不可更動] 既有使用者本機儲存鍵名
    const FREE_MUSHROOMS_PER_DAY = 3; // [不可更動] 每日免費打菇上限

    // 記憶體備援儲存（當瀏覽器處於封鎖 localStorage 或隱私模式例外時使用）
    let memoryFallbackStorage = null;

    function readStorageSafely(key) {
      try {
        if (typeof window !== 'undefined' && window.localStorage) {
          return window.localStorage.getItem(key);
        }
      } catch (_) {}
      return memoryFallbackStorage;
    }

    function writeStorageSafely(key, valueStr) {
      memoryFallbackStorage = String(valueStr);
      try {
        if (typeof window !== 'undefined' && window.localStorage) {
          window.localStorage.setItem(key, String(valueStr));
          return true;
        }
      } catch (err) {
        console.warn('localStorage 無法寫入，已改用記憶體暫存：', err);
      }
      return false;
    }

    function createClassicTemplateSteps() {
      const rawStages = [
        {
          stage: 1,
          steps: [
            { code: '1.1', title: '走1000步', mushroomsRequired: 0 },
            { code: '2.1', title: '培育2隻皮克敏', mushroomsRequired: 0 },
            { code: '3.1', title: '完成2個探險', mushroomsRequired: 0 },
            { code: '4.1', title: '種1000朵花', mushroomsRequired: 0 },
            { code: '4.2', title: '摧毀2棵蘑菇', mushroomsRequired: 2 }
          ]
        },
        {
          stage: 2,
          steps: [
            { code: '1.1', title: '走2000步', mushroomsRequired: 0 },
            { code: '2.1', title: '種1000朵花', mushroomsRequired: 0 },
            { code: '2.2', title: '摧毀2棵蘑菇', mushroomsRequired: 2 },
            { code: '3.1', title: '培育3隻皮克敏', mushroomsRequired: 0 },
            { code: '3.2', title: '摧毀3棵蘑菇', mushroomsRequired: 3 },
            { code: '4.1', title: '種500朵酢漿草', mushroomsRequired: 0 },
            { code: '4.2', title: '摧毀4棵蘑菇', mushroomsRequired: 4 }
          ]
        },
        {
          stage: 3,
          steps: [
            { code: '1.1', title: '走2000步', mushroomsRequired: 0 },
            { code: '1.2', title: '完成2個探險', mushroomsRequired: 0 },
            { code: '2.1', title: '種1500朵白色櫻草花', mushroomsRequired: 0 },
            { code: '2.2', title: '摧毀3棵蘑菇', mushroomsRequired: 3 },
            { code: '3.1', title: '種1500朵紅色櫻草花', mushroomsRequired: 0 },
            { code: '3.2', title: '摧毀4棵蘑菇', mushroomsRequired: 4 },
            { code: '4.1', title: '種1500朵黃色櫻草花', mushroomsRequired: 0 },
            { code: '4.2', title: '種2000朵紅色酢漿草', mushroomsRequired: 0 },
            { code: '4.3', title: '摧毀5棵蘑菇', mushroomsRequired: 5 }
          ]
        },
        {
          stage: 4,
          steps: [
            { code: '1.1', title: '完成3個探險', mushroomsRequired: 0 },
            { code: '1.2', title: '摧毀3棵蘑菇', mushroomsRequired: 3 },
            { code: '2.1', title: '種2000朵白色酢漿草', mushroomsRequired: 0 },
            { code: '2.2', title: '摧毀4棵蘑菇', mushroomsRequired: 4 },
            { code: '3.1', title: '種2000朵黃色酢漿草', mushroomsRequired: 0 },
            { code: '3.2', title: '種1000朵藍色櫻草花', mushroomsRequired: 0 },
            { code: '3.3', title: '摧毀4棵蘑菇', mushroomsRequired: 4 },
            { code: '4.1', title: '種2000朵藍色酢漿草', mushroomsRequired: 0 },
            { code: '4.2', title: '種2500朵櫻草花', mushroomsRequired: 0 },
            { code: '4.3', title: '摧毀5棵蘑菇', mushroomsRequired: 5 }
          ]
        }
      ];

      const result = [];
      let seq = 1;
      rawStages.forEach((st) => {
        st.steps.forEach((s) => {
          const mushCount = Math.max(0, Number(s.mushroomsRequired) || 0);
          result.push({
            id: `r_s${st.stage}_${s.code.replace(/\./g, '_')}_${seq}`,
            stage: st.stage,
            step: seq,
            code: s.code,
            title: s.title,
            mushroomsRequired: mushCount,
            mushroomsDefeated: 0,
            completed: false
          });
          seq++;
        });
      });
      return result;
    }

    function normalizeStepItem(rawItem, fallbackId, fallbackStage, fallbackStep) {
      const mushCount = Math.max(0, Number(rawItem && rawItem.mushroomsRequired) || 0);
      let completed = Boolean(rawItem && rawItem.completed);
      let defeated = Math.max(0, Number(rawItem && rawItem.mushroomsDefeated) || 0);

      if (mushCount > 0) {
        if (completed && defeated < mushCount) {
          defeated = mushCount;
        } else if (!completed && defeated >= mushCount) {
          defeated = Math.max(0, mushCount - 1);
        }
        defeated = Math.min(mushCount, defeated);
        completed = defeated >= mushCount;
      } else {
        defeated = 0;
      }

      return {
        id: String((rawItem && rawItem.id) || fallbackId),
        stage: Math.max(1, Number(rawItem && rawItem.stage) || fallbackStage || 1),
        step: Math.max(1, Number(rawItem && rawItem.step) || fallbackStep || 1),
        code: String((rawItem && rawItem.code) || fallbackStep || '1'),
        title: String((rawItem && rawItem.title) || '未命名任務'),
        mushroomsRequired: mushCount,
        mushroomsDefeated: defeated,
        completed
      };
    }

    function normalizeRoundsMap(rawRounds) {
      const normalized = {};
      if (!rawRounds || typeof rawRounds !== 'object') {
        normalized[1] = createClassicTemplateSteps();
        return normalized;
      }
      Object.keys(rawRounds).forEach((rKey) => {
        const rNum = Math.max(1, Number(rKey) || 1);
        const list = Array.isArray(rawRounds[rKey]) ? rawRounds[rKey] : createClassicTemplateSteps();
        normalized[rNum] = list.map((item, idx) =>
          normalizeStepItem(item, `r${rNum}_step_${idx + 1}`, item && item.stage, idx + 1)
        );
      });
      if (!Array.isArray(normalized[1])) {
        normalized[1] = createClassicTemplateSteps();
      }
      return normalized;
    }

    // =========================================================================
    // 2. 本地日期與時間輔助函式
    // =========================================================================
    function getTodayIsoString() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      const d = String(now.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function getDefaultMonthRange() {
      const now = new Date();
      const y = now.getFullYear();
      const m = now.getMonth();
      const startIso = `${y}-${String(m + 1).padStart(2, '0')}-01`;
      const lastDay = new Date(y, m + 1, 0).getDate();
      const endIso = `${y}-${String(m + 1).padStart(2, '0')}-${String(lastDay).padStart(2, '0')}`;
      return { startIso, endIso };
    }

    function addDaysToIso(isoStr, days) {
      const parts = String(isoStr || '').split('-').map(Number);
      if (parts.length !== 3 || parts.some(isNaN)) return getTodayIsoString();
      const dt = new Date(parts[0], parts[1] - 1, parts[2] + (Number(days) || 0));
      const y = dt.getFullYear();
      const m = String(dt.getMonth() + 1).padStart(2, '0');
      const d = String(dt.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function diffDaysInclusive(startIso, endIso) {
      const sParts = String(startIso || '').split('-').map(Number);
      const eParts = String(endIso || '').split('-').map(Number);
      if (sParts.length !== 3 || eParts.length !== 3) return 0;
      const sUtc = Date.UTC(sParts[0], sParts[1] - 1, sParts[2]);
      const eUtc = Date.UTC(eParts[0], eParts[1] - 1, eParts[2]);
      return Math.floor((eUtc - sUtc) / 86400000);
    }

    function formatShortDateWithWeekday(isoStr) {
      const parts = String(isoStr || '').split('-').map(Number);
      if (parts.length !== 3 || parts.some(isNaN)) return String(isoStr || '');
      const dt = new Date(parts[0], parts[1] - 1, parts[2]);
      const weekdays = ['日', '一', '二', '三', '四', '五', '六'];
      const w = weekdays[dt.getDay()] || '';
      return `${parts[1]}/${parts[2]} (${w})`;
    }

    // =========================================================================
    // 3. 裝置本機儲存（localStorage）與跨日打菇扣打重置
    // =========================================================================
    let appState = null;
    let stageFilter = 'ALL';
    let statusFilter = 'ALL';
    let toastTimer = null;

    function createDefaultState() {
      const { startIso, endIso } = getDefaultMonthRange();
      return {
        eventName: '手搖鈴飾品皮克敏活動',
        startDate: startIso,
        endDate: endIso,
        currentRound: 1,
        quotaDate: getTodayIsoString(),
        mushroomsUsedToday: 0,
        rounds: {
          1: createClassicTemplateSteps()
        }
      };
    }

    function loadStateFromStorage() {
      const fallback = createDefaultState();
      try {
        const raw = readStorageSafely(STORAGE_KEY);
        if (!raw) return fallback;
        const parsed = JSON.parse(raw);
        if (!parsed || typeof parsed !== 'object') return fallback;

        const merged = {
          ...fallback,
          eventName: typeof parsed.eventName === 'string' && parsed.eventName.trim()
            ? parsed.eventName.trim()
            : fallback.eventName,
          startDate: typeof parsed.startDate === 'string' && parsed.startDate
            ? parsed.startDate
            : fallback.startDate,
          endDate: typeof parsed.endDate === 'string' && parsed.endDate
            ? parsed.endDate
            : fallback.endDate,
          currentRound: Math.max(1, Number(parsed.currentRound) || 1),
          quotaDate: typeof parsed.quotaDate === 'string' && parsed.quotaDate
            ? parsed.quotaDate
            : getTodayIsoString(),
          mushroomsUsedToday: Math.min(3, Math.max(0, Number(parsed.mushroomsUsedToday) || 0)),
          rounds: normalizeRoundsMap(parsed.rounds)
        };

        // 跨日自動重置今日已用免費打菇次數
        const todayIso = getTodayIsoString();
        if (merged.quotaDate !== todayIso) {
          merged.quotaDate = todayIso;
          merged.mushroomsUsedToday = 0;
        }

        if (!Array.isArray(merged.rounds[merged.currentRound])) {
          merged.rounds[merged.currentRound] = createClassicTemplateSteps();
        }

        return merged;
      } catch (err) {
        console.warn('讀取本機進度失敗，改用預設值：', err);
        return fallback;
      }
    }

    function saveStateToStorage() {
      try {
        if (!appState) return;
        writeStorageSafely(STORAGE_KEY, JSON.stringify(appState));
      } catch (err) {
        console.warn('儲存本機進度失敗：', err);
      }
    }

    function getCurrentRoundSteps() {
      if (!appState) appState = createDefaultState();
      const rNum = Math.max(1, Number(appState.currentRound) || 1);
      if (!appState.rounds || typeof appState.rounds !== 'object') {
        appState.rounds = {};
      }
      if (!Array.isArray(appState.rounds[rNum])) {
        appState.rounds[rNum] = createClassicTemplateSteps();
      }
      return appState.rounds[rNum];
    }

    // =========================================================================
    // 4. 每日 3 次免費打菇自動排程推算（支援單日額度跨任務連續扣抵與兩段式時間顯示）
    // =========================================================================
    function calculateScheduleForecast(stepsList = null, targetRoundNum = null) {
      const todayIso = getTodayIsoString();
      const simStartIso = appState.startDate > todayIso ? appState.startDate : todayIso;
      const isStartingToday = simStartIso === todayIso;

      let dayOffset = 0;
      let remainingFreeToday = isStartingToday
        ? Math.max(0, FREE_MUSHROOMS_PER_DAY - (Number(appState.mushroomsUsedToday) || 0))
        : FREE_MUSHROOMS_PER_DAY;

      let currentScheduleDateIso = simStartIso;

      // 若為第 2 輪以上，先依序消耗前面所有輪次未完成任務的蘑菇額度，讓日期與進度接續前一輪
      const activeRound = Math.max(1, Number(targetRoundNum ?? appState.currentRound) || 1);
      if (activeRound > 1 && appState.rounds && typeof appState.rounds === 'object') {
        const priorRounds = Object.keys(appState.rounds)
          .map(Number)
          .filter((r) => r >= 1 && r < activeRound)
          .sort((a, b) => a - b);

        priorRounds.forEach((rNum) => {
          const rList = Array.isArray(appState.rounds[rNum]) ? appState.rounds[rNum] : [];
          rList.forEach((stItem) => {
            if (!stItem.completed) {
              let priorNeeded = Math.max(0, Number(stItem.mushroomsRequired) || 0);
              while (priorNeeded > 0) {
                if (remainingFreeToday <= 0) {
                  dayOffset += 1;
                  remainingFreeToday = FREE_MUSHROOMS_PER_DAY;
                }
                const usePrior = Math.min(priorNeeded, remainingFreeToday);
                priorNeeded -= usePrior;
                remainingFreeToday -= usePrior;
              }
              const priorFinishIso = addDaysToIso(simStartIso, dayOffset);
              if (priorFinishIso > currentScheduleDateIso) {
                currentScheduleDateIso = priorFinishIso;
              }
            }
          });
        });
      }

      const sourceSteps = Array.isArray(stepsList) ? stepsList : getCurrentRoundSteps();
      const sortedSteps = [...sourceSteps].sort((a, b) => {
        if (a.stage !== b.stage) return a.stage - b.stage;
        return a.step - b.step;
      });

      const stepForecastMap = {};
      const stageMap = {};
      let totalRemainingMushrooms = 0;

      sortedSteps.forEach((item) => {
        if (!stageMap[item.stage]) {
          stageMap[item.stage] = {
            stage: item.stage,
            total: 0,
            done: 0,
            estimatedDateIso: null,
            allCompleted: true
          };
        }
        stageMap[item.stage].total += 1;

        if (item.completed) {
          stageMap[item.stage].done += 1;
          stepForecastMap[item.id] = {
            dateIso: null,
            primaryDateLabel: '已完成',
            secondaryDateLabel: '',
            note: ''
          };
          return;
        }

        stageMap[item.stage].allCompleted = false;

        // 需打菇的任務：依「尚未勾選打完的剩餘蘑菇數」推算日期，支援同一天剩餘額度連續扣抵與兩段式時間顯示
        const mushReq = Math.max(0, Number(item.mushroomsRequired) || 0);
        const mushDone = Math.min(mushReq, Math.max(0, Number(item.mushroomsDefeated) || 0));
        let needed = Math.max(0, mushReq - mushDone);
        totalRemainingMushrooms += needed;

        if (needed <= 0) {
          const estIso = addDaysToIso(simStartIso, dayOffset);
          if (estIso > currentScheduleDateIso) {
            currentScheduleDateIso = estIso;
          }
          stageMap[item.stage].estimatedDateIso = currentScheduleDateIso;
          stepForecastMap[item.id] = {
            dateIso: currentScheduleDateIso,
            primaryDateLabel: formatShortDateWithWeekday(currentScheduleDateIso),
            secondaryDateLabel: '',
            note: ''
          };
          return;
        }

        const startDayOffset = dayOffset;
        const startDayIso = addDaysToIso(simStartIso, startDayOffset);
        const startDayCap = remainingFreeToday;
        const firstDayUsed = Math.min(needed, Math.max(0, startDayCap));

        const segments = [];
        let firstSegEndIso = startDayIso;

        while (needed > 0) {
          if (remainingFreeToday <= 0) {
            dayOffset += 1;
            remainingFreeToday = FREE_MUSHROOMS_PER_DAY;
          }
          const segDayIso = addDaysToIso(simStartIso, dayOffset);
          const useNow = Math.min(needed, remainingFreeToday);
          needed -= useNow;
          remainingFreeToday -= useNow;

          const lastSeg = segments[segments.length - 1];
          if (lastSeg && lastSeg.dateIso === segDayIso) {
            lastSeg.count += useNow;
          } else {
            segments.push({ dateIso: segDayIso, count: useNow });
          }
        }

        const finishIso = addDaysToIso(simStartIso, dayOffset);
        if (finishIso > currentScheduleDateIso) {
          currentScheduleDateIso = finishIso;
        }
        stageMap[item.stage].estimatedDateIso = currentScheduleDateIso;

        // 若某項打菇任務跨到隔天（segments.length >= 2），同一欄位拆成上下兩段顯示
        let primaryLabel = formatShortDateWithWeekday(finishIso);
        let secondaryLabel = '';

        if (segments.length >= 2) {
          const firstSeg = segments[0];
          const nextSeg = segments[1];
          const remainingAfterFirstDay = Math.max(0, (Number(item.mushroomsRequired) || 0) - mushDone - firstSeg.count);
          primaryLabel = `${formatShortDateWithWeekday(firstSeg.dateIso)} 先打 ${firstSeg.count} 菇`;
          secondaryLabel = `${formatShortDateWithWeekday(nextSeg.dateIso)} 續打剩餘 ${remainingAfterFirstDay} 菇`;
          firstSegEndIso = firstSeg.dateIso;
        } else if (firstDayUsed > 0 && startDayCap > firstDayUsed && startDayIso === finishIso) {
          primaryLabel = formatShortDateWithWeekday(finishIso);
          secondaryLabel = `當日尚餘 ${startDayCap - firstDayUsed} 次免費額度可接續`;
          firstSegEndIso = finishIso;
        }

        stepForecastMap[item.id] = {
          dateIso: finishIso,
          firstDayIso: firstSegEndIso,
          primaryDateLabel: primaryLabel,
          secondaryDateLabel: secondaryLabel,
          note: ''
        };
      });

      const stages = Object.values(stageMap).sort((a, b) => a.stage - b.stage);
      let finalCompletionIso = simStartIso;
      let hasIncomplete = false;

      stages.forEach((st) => {
        if (!st.allCompleted && st.estimatedDateIso) {
          hasIncomplete = true;
          if (st.estimatedDateIso > finalCompletionIso) {
            finalCompletionIso = st.estimatedDateIso;
          }
        }
      });

      const daysUntilEnd = diffDaysInclusive(simStartIso, appState.endDate);
      let availableFree = 0;
      if (daysUntilEnd >= 0) {
        const firstDayCap = isStartingToday
          ? Math.max(0, FREE_MUSHROOMS_PER_DAY - (Number(appState.mushroomsUsedToday) || 0))
          : FREE_MUSHROOMS_PER_DAY;
        availableFree = firstDayCap + daysUntilEnd * FREE_MUSHROOMS_PER_DAY;
      }

      const shortageTickets = Math.max(0, totalRemainingMushrooms - availableFree);
      const isOverDeadline = hasIncomplete && finalCompletionIso > appState.endDate;

      return {
        sortedSteps,
        stepForecastMap,
        stages,
        hasIncomplete,
        finalCompletionIso,
        totalRemainingMushrooms,
        shortageTickets,
        isOverDeadline
      };
    }

    // =========================================================================
    // 5. 畫面渲染（每個 Stage 一張大卡片，內含可勾選任務列）
    // =========================================================================
    function getTaskCategoryBadge(item) {
      if (Number(item.mushroomsRequired) > 0) {
        return {
          icon: '🍄',
          label: '打菇',
          bg: 'bg-rose-100 text-rose-700 border-rose-200',
          rowTint: 'bg-rose-50/35 hover:bg-rose-50/75',
          codeBadge: 'bg-rose-100 text-rose-900 border-rose-300'
        };
      }
      if (item.title.includes('步')) {
        return {
          icon: '👟',
          label: '步數',
          bg: 'bg-emerald-100 text-emerald-700 border-emerald-200',
          rowTint: 'bg-white hover:bg-emerald-50/50',
          codeBadge: 'bg-emerald-100/90 text-emerald-900 border-emerald-300'
        };
      }
      if (item.title.includes('培育')) {
        return {
          icon: '🌱',
          label: '培育',
          bg: 'bg-lime-100 text-lime-800 border-lime-200',
          rowTint: 'bg-amber-50/35 hover:bg-amber-50/75',
          codeBadge: 'bg-amber-100/90 text-amber-900 border-amber-300'
        };
      }
      if (item.title.includes('探險')) {
        return {
          icon: '🎒',
          label: '探險',
          bg: 'bg-sky-100 text-sky-700 border-sky-200',
          rowTint: 'bg-white hover:bg-sky-50/50',
          codeBadge: 'bg-sky-100/90 text-sky-900 border-sky-300'
        };
      }
      return {
        icon: '🌸',
        label: '種花',
        bg: 'bg-pink-100 text-pink-700 border-pink-200',
        rowTint: 'bg-amber-50/30 hover:bg-pink-50/50',
        codeBadge: 'bg-pink-100/90 text-pink-900 border-pink-300'
      };
    }

    function renderMushroomCheckboxesHtml(item) {
      const totalMush = Math.max(0, Number(item.mushroomsRequired) || 0);
      if (totalMush <= 0) return '';
      const defeatedMush = Math.min(totalMush, Math.max(0, Number(item.mushroomsDefeated) || 0));

      const boxes = [];
      for (let i = 1; i <= totalMush; i++) {
        const checked = i <= defeatedMush;
        boxes.push(`
          <label title="勾選第 ${i} 顆蘑菇已摧毀"
            class="mushroom-unit-label inline-flex items-center gap-1 px-2 py-1 rounded-xl border text-xs font-black cursor-pointer select-none transition active:scale-95 ${
              checked
                ? 'bg-rose-500 border-rose-600 text-white shadow-2xs mushroom-hit-pop'
                : 'bg-white hover:bg-rose-50 border-rose-300 text-rose-700'
            }">
            <input type="checkbox" ${checked ? 'checked' : ''}
              onchange="toggleMushroomUnit('${item.id}', ${i})"
              class="w-3.5 h-3.5 rounded accent-rose-600 cursor-pointer" />
            <span class="font-mono text-[11px]">🍄${i}</span>
          </label>
        `);
      }

      return `
        <div class="flex flex-col items-end gap-1 shrink-0">
          <div class="flex flex-col items-end gap-1">
            ${boxes.join('')}
          </div>
          <span class="text-[10px] font-mono font-extrabold ${
            defeatedMush >= totalMush ? 'text-emerald-600' : 'text-rose-600'
          }">
            已打 ${defeatedMush} / ${totalMush} 顆
          </span>
        </div>
      `;
    }

    function renderAll() {
      if (!appState) appState = createDefaultState();
      const todayIso = getTodayIsoString();
      if (appState.quotaDate !== todayIso) {
        appState.quotaDate = todayIso;
        appState.mushroomsUsedToday = 0;
        saveStateToStorage();
      }

      const currentRoundNum = Math.max(1, Number(appState.currentRound) || 1);
      const roundSteps = getCurrentRoundSteps();
      const forecast = calculateScheduleForecast(roundSteps, currentRoundNum);

      // 取得 Stage 大卡片容器並同步頂部活動資訊與輪次指示器
      const container = document.getElementById('taskListContainer');
      if (!container) return;

      const headerEventTitle = document.getElementById('headerEventTitle');
      const headerMonthBadge = document.getElementById('headerMonthBadge');
      const headerRoundBadge = document.getElementById('headerRoundBadge');
      const dashboardRoundPill = document.getElementById('dashboardRoundPill');
      const totalRoundsIndicator = document.getElementById('totalRoundsIndicator');
      const eventNameInput = document.getElementById('eventNameInput');
      const startDateInput = document.getElementById('startDateInput');
      const endDateInput = document.getElementById('endDateInput');
      const todayLabel = document.getElementById('todayLabel');

      if (headerEventTitle) {
        headerEventTitle.textContent = appState.eventName || '手搖鈴飾品皮克敏活動';
      }
      if (headerMonthBadge) {
        const startParts = String(appState.startDate || '').split('-');
        headerMonthBadge.textContent = startParts.length >= 2
          ? `${Number(startParts[0])}年${Number(startParts[1])}月 活動挑戰`
          : '當月 活動挑戰';
      }
      if (headerRoundBadge) headerRoundBadge.textContent = `第 ${currentRoundNum} 輪`;
      if (dashboardRoundPill) dashboardRoundPill.textContent = `第 ${currentRoundNum} 輪進度`;

      const roundNums = Object.keys(appState.rounds || {})
        .map(Number)
        .filter((n) => n >= 1)
        .sort((a, b) => a - b);
      const maxRoundNum = roundNums.length > 0 ? Math.max(...roundNums, currentRoundNum) : currentRoundNum;

      if (totalRoundsIndicator) {
        totalRoundsIndicator.textContent = `目前第 ${currentRoundNum} / ${maxRoundNum} 輪`;
      }
      if (eventNameInput && document.activeElement !== eventNameInput) {
        eventNameInput.value = appState.eventName || '';
      }
      if (startDateInput && document.activeElement !== startDateInput) {
        startDateInput.value = appState.startDate || '';
      }
      if (endDateInput && document.activeElement !== endDateInput) {
        endDateInput.value = appState.endDate || '';
      }
      if (todayLabel) todayLabel.textContent = todayIso;

      // 同步本輪達成率、已完成與剩餘任務統計
      const totalStepsCount = forecast.sortedSteps.length;
      const completedStepsCount = forecast.sortedSteps.filter((s) => s.completed).length;
      const remainingStepsCount = Math.max(0, totalStepsCount - completedStepsCount);
      const pct = totalStepsCount > 0 ? Math.round((completedStepsCount / totalStepsCount) * 100) : 0;

      const ringCircle = document.getElementById('overallRingCircle');
      const overallPctText = document.getElementById('overallPctText');
      const overallStepsRatio = document.getElementById('overallStepsRatio');
      const completedCountNum = document.getElementById('completedCountNum');
      const remainingCountNum = document.getElementById('remainingCountNum');
      const overallProgressBar = document.getElementById('overallProgressBar');

      if (ringCircle) {
        const circumference = 2 * Math.PI * 15;
        const offset = circumference * (1 - pct / 100);
        ringCircle.setAttribute('stroke-dasharray', circumference.toFixed(2));
        ringCircle.setAttribute('stroke-dashoffset', offset.toFixed(2));
      }
      if (overallPctText) overallPctText.textContent = `${pct}%`;
      if (overallStepsRatio) overallStepsRatio.textContent = `${completedStepsCount} / ${totalStepsCount}`;
      if (completedCountNum) completedCountNum.textContent = String(completedStepsCount);
      if (remainingCountNum) remainingCountNum.textContent = String(remainingStepsCount);
      if (overallProgressBar) overallProgressBar.style.width = `${pct}%`;

      // 同步今日免費打菇額度按鈕（0 ~ 3 次）
      const usedToday = Math.min(FREE_MUSHROOMS_PER_DAY, Math.max(0, Number(appState.mushroomsUsedToday) || 0));
      const remainQuota = Math.max(0, FREE_MUSHROOMS_PER_DAY - usedToday);
      const remainQuotaSpan = document.getElementById('remainQuotaSpan');
      const quotaButtonsEl = document.getElementById('mushroomQuotaButtons');
      if (remainQuotaSpan) remainQuotaSpan.textContent = String(remainQuota);
      if (quotaButtonsEl) {
        quotaButtonsEl.innerHTML = [0, 1, 2, 3].map((cnt) => {
          const active = usedToday === cnt;
          const leftAfterSelect = FREE_MUSHROOMS_PER_DAY - cnt;
          return `
            <button type="button" onclick="setMushroomsUsedToday(${cnt})"
              title="設定今天已打 ${cnt} 次（剩 ${leftAfterSelect}/3 次）"
              class="px-2.5 py-1 rounded-xl text-xs font-mono font-black border transition cursor-pointer ${
                active
                  ? 'bg-amber-500 text-white border-amber-600 shadow-2xs'
                  : 'bg-white text-slate-600 border-slate-200 hover:bg-amber-50'
              }">
              已打${cnt}次
            </button>
          `;
        }).join('');
      }

      // 同步預計完成日橫幅
      const forecastBanner = document.getElementById('forecastBannerBadge');
      if (forecastBanner) {
        if (!forecast.hasIncomplete) {
          forecastBanner.className = 'text-xs font-extrabold px-3 py-1.5 rounded-xl bg-emerald-100 text-emerald-900 border border-emerald-200';
          forecastBanner.textContent = `🎉 第 ${currentRoundNum} 輪任務已全部完成！`;
        } else if (forecast.isOverDeadline) {
          forecastBanner.className = 'text-xs font-extrabold px-3 py-1.5 rounded-xl bg-rose-100 text-rose-800 border border-rose-200';
          forecastBanner.textContent = `⚠️ 預計 ${formatShortDateWithWeekday(forecast.finalCompletionIso)} 完賽（逾截止日，估缺 ${forecast.shortageTickets} 菇券）`;
        } else {
          forecastBanner.className = 'text-xs font-extrabold px-3 py-1.5 rounded-xl bg-sky-50 text-sky-800 border border-sky-200';
          forecastBanner.textContent = `📅 預計 ${formatShortDateWithWeekday(forecast.finalCompletionIso)} 完成本輪`;
        }
      }

      // 同步 Stage 1 ~ 4 頁籤
      const stageTabsEl = document.getElementById('stageTabsContainer');
      if (stageTabsEl) {
        const allTabClass = stageFilter === 'ALL'
          ? 'bg-emerald-600 text-white border-emerald-600 shadow-2xs'
          : 'bg-white/95 text-slate-700 border-emerald-200 hover:bg-emerald-50';
        const tabsHtml = [
          `<button type="button" onclick="setStageFilter('ALL')" class="px-3.5 py-1.5 rounded-2xl text-xs font-extrabold border shrink-0 transition cursor-pointer ${allTabClass}">全部階段</button>`,
          ...forecast.stages.map((st) => {
            const active = String(stageFilter) === String(st.stage);
            const cls = active
              ? 'bg-emerald-600 text-white border-emerald-600 shadow-2xs'
              : 'bg-white/95 text-slate-700 border-emerald-200 hover:bg-emerald-50';
            return `
              <button type="button" onclick="setStageFilter('${st.stage}')"
                class="px-3 py-1.5 rounded-2xl text-xs font-extrabold border shrink-0 transition cursor-pointer ${cls}">
                Stage ${st.stage}（${st.done}/${st.total}）
              </button>
            `;
          })
        ];
        stageTabsEl.innerHTML = tabsHtml.join('');
      }

      // 同步底部輪次導覽按鈕與圓點指示器
      const prevBtn = document.getElementById('prevRoundBtn');
      const nextBtnLabel = document.getElementById('nextRoundBtnLabel');
      const roundDotsEl = document.getElementById('roundDotsContainer');
      if (prevBtn) prevBtn.disabled = currentRoundNum <= 1;
      if (nextBtnLabel) nextBtnLabel.textContent = `下一輪（第 ${currentRoundNum + 1} 輪）`;
      if (roundDotsEl) {
        roundDotsEl.innerHTML = roundNums.map((rNum) => {
          const rList = Array.isArray(appState.rounds[rNum]) ? appState.rounds[rNum] : [];
          const isRoundDone = rList.length > 0 && rList.every((item) => item.completed);
          const isCurrent = rNum === currentRoundNum;
          return `
            <button type="button" onclick="switchToRound(${rNum})"
              class="px-2.5 py-1 rounded-xl text-xs font-mono font-black border transition cursor-pointer ${
                isCurrent
                  ? 'bg-emerald-600 text-white border-emerald-600 shadow-2xs'
                  : (isRoundDone
                      ? 'bg-emerald-100 text-emerald-800 border-emerald-300 hover:bg-emerald-200'
                      : 'bg-slate-100 text-slate-600 border-slate-200 hover:bg-slate-200')
              }">
              R${rNum}${isRoundDone ? '✓' : ''}
            </button>
          `;
        }).join('');
      }

      // 若目前有篩選條件導致無符合項目，顯示清楚的提示卡片與一鍵還原全部篩選
      const hasActiveFilter = stageFilter !== 'ALL' || statusFilter !== 'ALL';
      const filteredStepsCount = forecast.sortedSteps.filter((item) => {
        if (stageFilter !== 'ALL' && String(item.stage) !== String(stageFilter)) return false;
        if (statusFilter === 'TODO' && item.completed) return false;
        if (statusFilter === 'DONE' && !item.completed) return false;
        return true;
      }).length;

      if (hasActiveFilter && filteredStepsCount === 0) {
        container.innerHTML = `
          <div class="bg-white/95 rounded-3xl border-2 border-dashed border-emerald-200 p-6 text-center space-y-3 shadow-2xs">
            <div class="text-2xl">🍃</div>
            <div class="text-sm font-black text-slate-700">目前篩選條件下沒有符合的任務</div>
            <p class="text-xs text-slate-500">可切換其他階段或狀態，或點選下方按鈕恢復顯示全部任務。</p>
            <button type="button" onclick="resetAllFilters()"
              class="inline-flex items-center justify-center px-4 py-2 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-extrabold transition cursor-pointer">
              顯示全部任務
            </button>
          </div>
        `;
        return;
      }

      // 依目前篩選條件整理各 Stage 的任務分組
      const groupedByStage = new Map();
      forecast.sortedSteps.forEach((item) => {
        if (stageFilter !== 'ALL' && String(item.stage) !== String(stageFilter)) {
          return;
        }
        if (statusFilter === 'TODO' && item.completed) {
          return;
        }
        if (statusFilter === 'DONE' && !item.completed) {
          return;
        }
        if (!groupedByStage.has(item.stage)) {
          groupedByStage.set(item.stage, []);
        }
        groupedByStage.get(item.stage).push(item);
      });

      const stageThemes = [
        { bar: 'from-lime-500 to-emerald-500', border: 'border-lime-300', subBg: 'bg-lime-50/25', pill: 'bg-lime-950/20 text-white' },
        { bar: 'from-emerald-500 to-teal-500', border: 'border-emerald-300', subBg: 'bg-emerald-50/25', pill: 'bg-teal-950/20 text-white' },
        { bar: 'from-teal-500 to-cyan-600', border: 'border-teal-300', subBg: 'bg-teal-50/25', pill: 'bg-cyan-950/20 text-white' },
        { bar: 'from-green-600 to-emerald-700', border: 'border-green-300', subBg: 'bg-green-50/25', pill: 'bg-emerald-950/25 text-white' }
      ];

      let html = '';
      Array.from(groupedByStage.entries())
        .sort((a, b) => a[0] - b[0])
        .forEach(([stageNum, steps], idx) => {
          const stageSummary = forecast.stages.find((s) => s.stage === stageNum);
          const theme = stageThemes[idx % stageThemes.length];
          const stageDone = stageSummary ? stageSummary.done : 0;
          const stageTotal = stageSummary ? stageSummary.total : steps.length;
          const stageRem = Math.max(0, stageTotal - stageDone);
          const stageDateText = stageSummary && stageSummary.allCompleted
            ? '✓ 本階段已完成'
            : (stageSummary && stageSummary.estimatedDateIso
                ? `預計 ${formatShortDateWithWeekday(stageSummary.estimatedDateIso)} 完成`
                : '');

          const rowsHtml = steps.map((item, rowIdx) => {
            const fc = forecast.stepForecastMap[item.id];
            const isOver = !item.completed && fc.dateIso && fc.dateIso > appState.endDate;
            const badgeCode = item.code || String(item.step);
            const cat = getTaskCategoryBadge(item);
            const isMushroomTask = Number(item.mushroomsRequired) > 0;
            const stripeBg = item.completed
              ? 'bg-emerald-50/80 border-l-4 border-l-emerald-500'
              : `${cat.rowTint} border-l-4 ${isMushroomTask ? 'border-l-rose-400' : 'border-l-emerald-200/80'}`;

            const actionControlHtml = isMushroomTask
              ? renderMushroomCheckboxesHtml(item)
              : `
                <div class="flex flex-col items-end shrink-0">
                  <label class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-2xl border cursor-pointer select-none shrink-0 transition active:scale-95 ${
                    item.completed
                      ? 'bg-emerald-500 border-emerald-500 text-white shadow-2xs'
                      : 'bg-white hover:bg-emerald-50 border-emerald-300 text-slate-700 shadow-2xs'
                  }">
                    <input type="checkbox" ${item.completed ? 'checked' : ''}
                      onchange="toggleStepCompleted('${item.id}')"
                      class="w-4 h-4 rounded accent-emerald-600 cursor-pointer" />
                    <span class="text-xs font-extrabold">${item.completed ? '已完成' : '勾選'}</span>
                  </label>
                </div>
              `;

            return `
              <div class="stage-row-item flex items-center justify-between gap-3 px-3.5 sm:px-4 py-3 transition ${stripeBg}">
                <div class="flex items-center gap-2.5 sm:gap-3 min-w-0 flex-1">
                  <!-- 步驟編號膠囊 (1.1, 4.2...) -->
                  <span class="min-w-[2.5rem] px-1.5 h-6 rounded-full flex items-center justify-center text-[11px] font-black font-mono shrink-0 border ${
                    item.completed
                      ? 'bg-emerald-500 text-white border-emerald-500'
                      : cat.codeBadge
                  }">
                    ${escapeHtml(badgeCode)}
                  </span>

                  <!-- 任務類型圓形圖示 -->
                  <span class="w-8 h-8 rounded-full border flex items-center justify-center text-sm shrink-0 shadow-2xs ${
                    item.completed ? 'bg-emerald-100 border-emerald-300 text-emerald-700' : cat.bg
                  }">
                    ${item.completed ? '✓' : cat.icon}
                  </span>

                  <!-- 任務名稱與上下堆疊的預計日期 -->
                  <div class="min-w-0 flex-1">
                    <div class="flex items-center gap-1.5 flex-wrap">
                      <span class="stage-row-title text-xs sm:text-sm font-extrabold break-words ${
                        item.completed ? 'line-through text-slate-400' : 'text-slate-800'
                      }">
                        ${escapeHtml(item.title)}
                      </span>
                      <span class="text-[10px] font-extrabold px-1.5 py-0.5 rounded-md border ${
                        item.completed
                          ? 'bg-emerald-100/80 text-emerald-700 border-emerald-200'
                          : cat.bg
                      }">
                        ${cat.label}
                      </span>
                    </div>
                    <div class="stage-date-stack flex flex-col items-start gap-1 mt-1">
                      ${
                        item.completed
                          ? `<span class="text-[11px] font-extrabold text-emerald-600">已完成</span>`
                          : `
                            <span class="inline-flex items-center w-fit text-[11px] font-bold px-2 py-0.5 rounded-md ${
                              isOver ? 'bg-rose-100 text-rose-700' : 'bg-sky-100/85 text-sky-800'
                            }">
                              預計 ${fc.primaryDateLabel}
                            </span>
                            ${
                              fc.secondaryDateLabel
                                ? `<span class="inline-flex items-center w-fit text-[11px] font-bold px-2 py-0.5 rounded-md ${
                                    isOver ? 'bg-rose-50 text-rose-700 border border-rose-200/80' : 'bg-amber-100/85 text-amber-900 border border-amber-200/80'
                                  }">
                                    ${escapeHtml(fc.secondaryDateLabel)}
                                  </span>`
                                : ''
                            }
                          `
                      }
                    </div>
                  </div>
                </div>

                <!-- 依任務類型呈現上下堆疊的蘑菇勾選或單項完成勾選 -->
                ${actionControlHtml}
              </div>
            `;
          }).join('');

          html += `
            <article class="bg-white rounded-3xl shadow-[0_8px_24px_-8px_rgba(16,185,129,0.18)] border-2 ${theme.border} overflow-hidden">
              <!-- Stage 卡片頂部橫幅 -->
              <div class="bg-gradient-to-r ${theme.bar} text-white px-4 py-3 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2 flex-wrap">
                  <span class="px-2.5 py-0.5 rounded-xl bg-white/25 text-xs font-black tracking-wider">
                    STAGE ${stageNum}
                  </span>
                  <span class="text-sm sm:text-base font-black">第 ${stageNum} 階段</span>
                  <span class="text-[11px] font-mono font-bold px-2 py-0.5 rounded-full ${theme.pill}">
                    ${stageDone}/${stageTotal} 完成・剩 ${stageRem}
                  </span>
                </div>
                <div class="text-xs font-extrabold bg-black/15 px-2.5 py-1 rounded-xl backdrop-blur-2xs shrink-0">
                  ${stageDateText}
                </div>
              </div>

              <!-- 該 Stage 內的所有任務列 -->
              <div class="divide-y divide-slate-200/80 ${theme.subBg}">
                ${rowsHtml}
              </div>
            </article>
          `;
        });

      container.innerHTML = html;
    }

    // =========================================================================
    // 6. 互動事件處理與輪次向左滑動轉場
    // =========================================================================
    function triggerRoundSlideAnimation(direction) {
      const container = document.getElementById('roundSlideContainer');
      if (!container) return;
      container.classList.remove('animate-round-next', 'animate-round-prev');
      // 透過雙層 requestAnimationFrame 重新觸發 CSS 滑動轉場動畫
      requestAnimationFrame(() => {
        requestAnimationFrame(() => {
          container.classList.add(direction === 'prev' ? 'animate-round-prev' : 'animate-round-next');
        });
      });
    }

    function switchToRound(targetRound) {
      const nextNum = Math.max(1, Number(targetRound) || 1);
      const prevNum = Number(appState.currentRound) || 1;
      if (nextNum === prevNum) return;

      const isNewRound = !Array.isArray(appState.rounds[nextNum]);
      if (isNewRound) {
        appState.rounds[nextNum] = createClassicTemplateSteps();
      }
      appState.currentRound = nextNum;
      stageFilter = 'ALL';
      saveStateToStorage();
      renderAll();

      const direction = nextNum > prevNum ? 'next' : 'prev';
      triggerRoundSlideAnimation(direction);

      showToast(isNewRound ? `🌱 已開啟第 ${nextNum} 輪挑戰！` : `已切換至第 ${nextNum} 輪`);
    }

    function goToNextRound() {
      const curRound = Number(appState.currentRound) || 1;
      switchToRound(curRound + 1);
    }

    function goToPrevRound() {
      const curRound = Number(appState.currentRound) || 1;
      if (curRound <= 1) return;
      switchToRound(curRound - 1);
    }

    function setMushroomsUsedToday(count) {
      appState.mushroomsUsedToday = Math.min(3, Math.max(0, Number(count) || 0));
      saveStateToStorage();
      renderAll();
      showToast(`今日已打 ${appState.mushroomsUsedToday} 次，後續日期已重新推算`);
    }

    function toggleStepCompleted(stepId) {
      const steps = getCurrentRoundSteps();
      const target = steps.find((s) => s.id === stepId);
      if (!target) return;
      target.completed = !target.completed;
      const mushReq = Math.max(0, Number(target.mushroomsRequired) || 0);
      if (mushReq > 0) {
        target.mushroomsDefeated = target.completed ? mushReq : 0;
      }
      saveStateToStorage();
      renderAll();
      showToast(target.completed ? `🌸 已完成「${target.title}」，後續日期已自動更新` : `已取消完成「${target.title}」，後續日期已重新推算`);
    }

    function toggleMushroomUnit(stepId, unitIndex) {
      const steps = getCurrentRoundSteps();
      const target = steps.find((s) => s.id === stepId);
      if (!target) return;

      const totalMush = Math.max(0, Number(target.mushroomsRequired) || 0);
      if (totalMush <= 0) return;

      const idx = Math.min(totalMush, Math.max(1, Number(unitIndex) || 1));
      const currentDefeated = Math.min(totalMush, Math.max(0, Number(target.mushroomsDefeated) || 0));

      // 若勾選第 idx 顆，將 1..idx 視為已打；若取消勾選 idx，則將已打數量退回 idx - 1
      let nextDefeated = currentDefeated;
      if (idx > currentDefeated) {
        nextDefeated = idx;
      } else {
        nextDefeated = idx - 1;
      }

      target.mushroomsDefeated = Math.min(totalMush, Math.max(0, nextDefeated));
      target.completed = target.mushroomsDefeated >= totalMush;

      saveStateToStorage();
      renderAll();

      if (target.completed) {
        showToast(`🍄 已完成「${target.title}」（${totalMush}/${totalMush} 顆），後續日期已更新`);
      } else {
        showToast(`🍄 已更新「${target.title}」進度：${target.mushroomsDefeated}/${totalMush} 顆，後續日期已重算`);
      }
    }

    function setStatusFilter(key) {
      statusFilter = key;
      document.querySelectorAll('.status-filter-btn').forEach((btn) => {
        const isAct = btn.getAttribute('data-status-filter') === key;
        btn.className = isAct
          ? 'status-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-extrabold transition cursor-pointer bg-emerald-500 text-white shadow-2xs'
          : 'status-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold transition cursor-pointer text-slate-600 hover:bg-emerald-50';
      });
      renderAll();
    }

    function setStageFilter(stageKey) {
      stageFilter = stageKey;
      renderAll();
    }

    function resetAllFilters() {
      stageFilter = 'ALL';
      statusFilter = 'ALL';
      document.querySelectorAll('.status-filter-btn').forEach((btn) => {
        const isAct = btn.getAttribute('data-status-filter') === 'ALL';
        btn.className = isAct
          ? 'status-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-extrabold transition cursor-pointer bg-emerald-500 text-white shadow-2xs'
          : 'status-filter-btn px-3.5 py-1.5 rounded-xl text-xs font-bold transition cursor-pointer text-slate-600 hover:bg-emerald-50';
      });
      renderAll();
    }

    function toggleSettingsDrawer() {
      document.getElementById('settingsDrawer').classList.toggle('hidden');
    }

    function applyClassicTemplateConfirm() {
      const curRound = Number(appState.currentRound) || 1;
      openConfirmDialog(`重設第 ${curRound} 輪進度`, `將第 ${curRound} 輪的所有勾選狀態重設為未完成，確定執行嗎？`, () => {
        appState.rounds[curRound] = createClassicTemplateSteps();
        stageFilter = 'ALL';
        saveStateToStorage();
        renderAll();
        showToast(`已重設第 ${curRound} 輪進度`);
      });
    }

    // =========================================================================
    // 7. 一鍵備份至 Google 試算表（免設欄位・包含輪次欄位）與還原
    // =========================================================================
    const SHEET_HEADERS = [
      '備份時間',
      '活動名稱',
      '輪次',
      '階段',
      '步驟',
      '任務內容',
      '所需打菇數',
      '完成狀態',
      '預計完成日期'
    ];

    function buildBackupRows() {
      const nowStr = new Date().toLocaleString('zh-TW', { hour12: false });
      const roundKeys = Object.keys(appState.rounds).map(Number).sort((a, b) => a - b);
      const allRows = [];

      roundKeys.forEach((rNum) => {
        const forecast = calculateScheduleForecast(appState.rounds[rNum], rNum);
        forecast.sortedSteps.forEach((item) => {
          const fc = forecast.stepForecastMap[item.id];
          allRows.push([
            nowStr,
            appState.eventName,
            `第 ${rNum} 輪`,
            `Stage ${item.stage}`,
            item.code || `步驟 ${item.step}`,
            item.title,
            Number(item.mushroomsRequired) || 0,
            item.completed ? '已完成' : '未完成',
            item.completed ? '已完成' : (fc.dateIso || '')
          ]);
        });
      });

      return allRows;
    }

    function openBackupModal() {
      const rows = buildBackupRows();
      const tsv = [
        SHEET_HEADERS.join('\t'),
        ...rows.map((r) => r.map((c) => String(c).replace(/[\t\r\n]+/g, ' ')).join('\t'))
      ].join('\n');

      const ta = document.getElementById('tsvCopyBuffer');
      ta.value = tsv;
      openModal('backupModal');

      copyBackupTableAgain();
    }

    function copyBackupTableAgain() {
      const ta = document.getElementById('tsvCopyBuffer');
      if (!ta) return;
      if (!ta.value) {
        const rows = buildBackupRows();
        ta.value = [
          SHEET_HEADERS.join('\t'),
          ...rows.map((r) => r.map((c) => String(c).replace(/[\t\r\n]+/g, ' ')).join('\t'))
        ].join('\n');
      }
      setTimeout(() => {
        ta.focus();
        ta.select();
        try {
          if (document.execCommand('copy')) {
            showToast('✅ 已複製含欄位標題的表格內容！');
          } else {
            showToast('請長按上方文字框全選複製');
          }
        } catch (_) {
          showToast('請長按上方文字框全選複製');
        }
      }, 50);
    }

    function downloadCsvBackup() {
      const rows = buildBackupRows();
      const csv = [
        SHEET_HEADERS.map(escapeCsvCell).join(','),
        ...rows.map((r) => r.map(escapeCsvCell).join(','))
      ].join('\n');
      const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `皮克敏活動進度_${getTodayIsoString()}.csv`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('已下載 CSV 備份檔');
    }

    function escapeCsvCell(val) {
      const s = String(val ?? '');
      return /[",\r\n]/.test(s) ? `"${s.replace(/"/g, '""')}"` : s;
    }

    function openRestoreModal() {
      document.getElementById('restoreInputArea').value = '';
      openModal('restoreModal');
    }

    function handleCsvFileUpload(event) {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        document.getElementById('restoreInputArea').value = e.target.result || '';
        showToast('已載入檔案，請按「確認還原」');
      };
      reader.readAsText(file, 'UTF-8');
    }

    function executeRestoreFromText() {
      const raw = document.getElementById('restoreInputArea').value.trim();
      if (!raw) {
        showToast('⚠️ 請先貼上備份內容');
        return;
      }

      try {
        const lines = raw.split(/\r?\n/).filter((l) => l.trim());
        if (lines.length < 2) {
          showToast('⚠️ 資料列不足');
          return;
        }
        const delim = lines[0].includes('\t') ? '\t' : ',';
        const parsed = lines.map((l) => parseDelimitedLine(l, delim));
        const headers = parsed[0].map((h) => h.trim());

        const idxEvent = headers.findIndex((h) => h.includes('活動名稱'));
        const idxRound = headers.findIndex((h) => h.includes('輪次'));
        const idxStage = headers.findIndex((h) => h.includes('階段'));
        const idxStep = headers.findIndex((h) => h.includes('步驟'));
        const idxTitle = headers.findIndex((h) => h.includes('任務內容'));
        const idxMush = headers.findIndex((h) => h.includes('打菇數') || h.includes('蘑菇'));
        const idxStatus = headers.findIndex((h) => h.includes('完成狀態'));

        if (idxTitle === -1) {
          showToast('⚠️ 找不到「任務內容」欄位');
          return;
        }

        const restoredRounds = {};
        let restoredEventName = '';
        let totalRestoredCount = 0;

        for (let i = 1; i < parsed.length; i++) {
          const cols = parsed[i];
          const title = (cols[idxTitle] || '').trim();
          if (!title) continue;
          if (!restoredEventName && idxEvent !== -1 && cols[idxEvent]) {
            restoredEventName = cols[idxEvent].trim();
          }
          const roundNum = idxRound !== -1 ? (Number(String(cols[idxRound] || '1').replace(/\D+/g, '')) || 1) : 1;
          const stageNum = idxStage !== -1 ? (Number(String(cols[idxStage] || '1').replace(/\D+/g, '')) || 1) : 1;
          const rawStepStr = idxStep !== -1 ? String(cols[idxStep] || i).trim() : String(i);
          if (!restoredRounds[roundNum]) restoredRounds[roundNum] = [];
          const stepNum = restoredRounds[roundNum].length + 1;
          const mushroomsRequired = idxMush !== -1 ? (Math.max(0, Number(cols[idxMush]) || 0)) : 0;
          const st = idxStatus !== -1 ? String(cols[idxStatus] || '').trim() : '';
          const completed = st === '已完成' || st === 'TRUE' || st === '1';

          restoredRounds[roundNum].push(normalizeStepItem({
            id: `s${stageNum}-${rawStepStr.replace(/^步驟\s*/, '') || stepNum}`,
            stage: stageNum,
            step: stepNum,
            code: rawStepStr.replace(/^步驟\s*/, '') || String(stepNum),
            title,
            mushroomsRequired,
            mushroomsDefeated: completed ? mushroomsRequired : 0,
            completed
          }, `s${stageNum}_${stepNum}`, stageNum, stepNum));
          totalRestoredCount++;
        }

        if (!totalRestoredCount) {
          showToast('⚠️ 沒有可還原的任務資料');
          return;
        }

        if (restoredEventName) appState.eventName = restoredEventName;
        appState.rounds = restoredRounds;
        appState.currentRound = Math.max(...Object.keys(restoredRounds).map(Number));
        saveStateToStorage();
        closeModal('restoreModal');
        renderAll();
        showToast(`✅ 已還原共 ${totalRestoredCount} 項任務進度！`);
      } catch (e) {
        showToast('⚠️ 還原格式有誤');
      }
    }

    function parseDelimitedLine(line, delimiter) {
      if (delimiter === '\t') return line.split('\t');
      const res = [];
      let cur = '';
      let inQuotes = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (ch === '"') {
          if (inQuotes && line[i + 1] === '"') {
            cur += '"';
            i++;
          } else {
            inQuotes = !inQuotes;
          }
        } else if (ch === ',' && !inQuotes) {
          res.push(cur);
          cur = '';
        } else {
          cur += ch;
        }
      }
      res.push(cur);
      return res;
    }

    // =========================================================================
    // 8. 彈窗與提示工具
    // =========================================================================
    function openModal(id) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.remove('hidden');
      el.classList.add('flex');
    }

    function closeModal(id) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.add('hidden');
      el.classList.remove('flex');
    }

    function openConfirmDialog(title, message, onConfirm) {
      document.getElementById('confirmDialogTitle').textContent = title;
      document.getElementById('confirmDialogMessage').textContent = message;
      document.getElementById('confirmDialogOkBtn').onclick = () => {
        closeModal('confirmDialogModal');
        if (typeof onConfirm === 'function') onConfirm();
      };
      openModal('confirmDialogModal');
    }

    function showToast(msg) {
      const banner = document.getElementById('toastBanner');
      document.getElementById('toastMessage').textContent = msg;
      banner.classList.remove('hidden');
      banner.classList.add('flex');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        banner.classList.add('hidden');
        banner.classList.remove('flex');
      }, 2800);
    }

    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // =========================================================================
    // 9. 啟動初始化
    // =========================================================================
    window.addEventListener('DOMContentLoaded', () => {
      try {
        appState = loadStateFromStorage();

        const startDateEl = document.getElementById('startDateInput');
        const endDateEl = document.getElementById('endDateInput');
        const eventNameEl = document.getElementById('eventNameInput');

        if (startDateEl) {
          startDateEl.addEventListener('change', (e) => {
            const val = String((e && e.target && e.target.value) || '').trim();
            if (!val) return;
            appState.startDate = val;
            if (appState.endDate && appState.endDate < val) {
              appState.endDate = val;
            }
            saveStateToStorage();
            renderAll();
          });
        }

        if (endDateEl) {
          endDateEl.addEventListener('change', (e) => {
            const val = String((e && e.target && e.target.value) || '').trim();
            if (!val) return;
            appState.endDate = val;
            if (appState.startDate && appState.startDate > val) {
              appState.startDate = val;
            }
            saveStateToStorage();
            renderAll();
          });
        }

        if (eventNameEl) {
          eventNameEl.addEventListener('input', (e) => {
            const rawVal = String((e && e.target && e.target.value) || '').trim();
            appState.eventName = rawVal || '手搖鈴飾品皮克敏活動';
            saveStateToStorage();
            const headerEventTitle = document.getElementById('headerEventTitle');
            if (headerEventTitle) {
              headerEventTitle.textContent = appState.eventName;
            }
          });
        }

        // 當瀏覽器從背景分頁切回前景時，檢查是否跨日並自動刷新日期與額度
        document.addEventListener('visibilitychange', () => {
          if (!document.hidden && appState) {
            renderAll();
          }
        });

        renderAll();
      } catch (initErr) {
        console.error('初始化進度表發生例外：', initErr);
        appState = createDefaultState();
        try {
          renderAll();
        } catch (_) {}
      }
    });
  </script>
</body>
</html>
