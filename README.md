# Phone-batle
Mogg phone your friend 
```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Битва Флагманов: Могни их всех! 2.0</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&family=JetBrains+Mono:wght@600;800&display=swap" rel="stylesheet" />
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }
    body {
      font-family: 'Inter', sans-serif;
      background: radial-gradient(circle at top, #151e34 0%, #090d16 65%, #04060b 100%);
      color: #f8fafc;
      margin: 0;
      min-height: 100vh;
      overflow-x: hidden;
    }
    .mono {
      font-family: 'JetBrains Mono', monospace;
    }
    .glass-panel {
      background: rgba(15, 23, 42, 0.88);
      backdrop-filter: blur(14px);
      border: 1px solid rgba(56, 189, 248, 0.24);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.55), inset 0 1px 0 rgba(255, 255, 255, 0.08);
    }
    .btn-pop {
      transition: transform 0.13s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.13s ease, border-color 0.13s ease;
    }
    .btn-pop:hover:not(:disabled) {
      transform: translateY(-2px);
      box-shadow: 0 8px 22px rgba(14, 165, 233, 0.28);
    }
    .btn-pop:active:not(:disabled) {
      transform: translateY(1px) scale(0.98);
    }
    .btn-pop:disabled {
      opacity: 0.42;
      cursor: not-allowed;
    }
    @keyframes pulseGold {
      0%, 100% { box-shadow: 0 0 16px rgba(250, 204, 21, 0.35); }
      50% { box-shadow: 0 0 32px rgba(250, 204, 21, 0.85); }
    }
    .timing-glow {
      animation: pulseGold 0.85s infinite;
    }
    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }
    /* Скроллбар для списков */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: rgba(15, 23, 42, 0.5); }
    ::-webkit-scrollbar-thumb { background: rgba(56, 189, 248, 0.35); border-radius: 999px; }
  </style>
</head>
<body class="flex flex-col items-center justify-between min-h-screen p-2 sm:p-4">

  <!-- ТОП-БАР С РЕСУРСАМИ И НАВИГАЦИЕЙ -->
  <header class="w-full max-w-6xl glass-panel rounded-2xl px-3 py-2.5 mb-2.5 flex flex-wrap items-center justify-between gap-2">
    <div class="flex items-center gap-2.5">
      <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-amber-400 to-orange-600 flex items-center justify-center text-xl shadow-md">
        📱
      </div>
      <div>
        <div class="flex items-center gap-2">
          <h1 class="text-sm sm:text-lg font-black tracking-tight bg-gradient-to-r from-cyan-300 via-sky-200 to-amber-300 bg-clip-text text-transparent">
            БИТВА ФЛАГМАНОВ 2.0
          </h1>
          <span class="px-1.5 py-0.5 rounded bg-amber-500/20 border border-amber-400/40 text-amber-300 text-[10px] font-extrabold">
            MOG EDITION
          </span>
        </div>
        <p id="headerHeroInfo" class="text-[11px] text-slate-400">Выбери бойца, чтобы начать</p>
      </div>
    </div>

    <!-- Ресурсы игрока -->
    <div class="flex items-center gap-2 sm:gap-3">
      <div id="walletBox" class="hidden items-center gap-2 px-3 py-1.5 rounded-xl bg-amber-500/15 border border-amber-400/40">
        <span class="text-base">🪙</span>
        <div>
          <div class="text-[10px] text-amber-200/80 leading-none">Мог-коины</div>
          <div id="coinsText" class="mono text-xs sm:text-sm font-black text-amber-300">0 ₽</div>
        </div>
      </div>

      <div id="antutuHeaderBox" class="hidden sm:flex items-center gap-2 px-3 py-1.5 rounded-xl bg-cyan-500/15 border border-cyan-400/40">
        <span class="text-base">🚀</span>
        <div>
          <div class="text-[10px] text-cyan-200/80 leading-none">AnTuTu</div>
          <div id="headerAntutuText" class="mono text-xs sm:text-sm font-black text-cyan-300">1 420 000</div>
        </div>
      </div>

      <button id="muteBtn" class="px-2.5 py-2 rounded-xl bg-slate-800/90 hover:bg-slate-700 border border-slate-600/60 text-xs font-bold flex items-center gap-1 cursor-pointer">
        <span id="muteIcon">🔊</span>
      </button>
    </div>
  </header>

  <!-- НАВИГАЦИОННОЕ МЕНЮ (появляется после выбора бойца) -->
  <nav id="mainNav" class="hidden w-full max-w-6xl grid-cols-4 gap-1.5 sm:gap-2.5 mb-2.5">
    <button onclick="switchTab('bosses')" id="nav-bosses" class="btn-pop py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm bg-sky-500 text-slate-950 shadow cursor-pointer">
      ⚔️ Боссы (7)
    </button>
    <button onclick="switchTab('shop')" id="nav-shop" class="btn-pop py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm glass-panel text-slate-200 hover:text-white cursor-pointer">
      🛒 Тюнинг & Флагманы
    </button>
    <button onclick="switchTab('antutu')" id="nav-antutu" class="btn-pop py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm glass-panel text-slate-200 hover:text-white cursor-pointer">
      📊 Тест AnTuTu
    </button>
    <button onclick="switchTab('pvp')" id="nav-pvp" class="btn-pop py-2.5 px-2 rounded-xl font-extrabold text-xs sm:text-sm glass-panel text-emerald-300 hover:text-emerald-200 cursor-pointer">
      🌐 Онлайн PvP
    </button>
  </nav>

  <!-- ОСНОВНАЯ ОБЛАСТЬ -->
  <main class="w-full max-w-6xl flex-1 flex flex-col justify-center">

    <!-- ========================================================= -->
    <!-- ЭКРАН 0: ВЫБОР СТАРТОВОГО БОЙЦА                         -->
    <!-- ========================================================= -->
    <section id="selectScreen" class="glass-panel rounded-3xl p-4 sm:p-7">
      <div class="text-center max-w-2xl mx-auto mb-6">
        <span class="inline-block px-3 py-1 rounded-full bg-amber-400/15 border border-amber-400/40 text-amber-300 text-xs font-extrabold mb-2">
          СЕЗОН 2.0 • 7 БОССОВ • АПГРЕЙДЫ • ANTUTU • ОНЛАЙН PVP
        </span>
        <h2 class="text-2xl sm:text-3xl font-black text-white mb-2">Выбери своего бойца команды «Могаторов»</h2>
        <p class="text-xs sm:text-sm text-slate-300">
          Побеждай Поша, Рому, Мотю, Савелия, Захара, Никиту и секретного босса Кирмила! Зарабатывай Мог-коины, ставь RGB-кулер, покупай <span class="text-amber-300 font-bold">Xiaomi 15 Ultra / iPhone 17 Pro Max / S26 Ultra</span> и сражайся с друзьями онлайн!
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 sm:gap-6">
        <!-- Донк -->
        <div class="rounded-2xl p-5 bg-gradient-to-br from-slate-900 via-slate-900 to-amber-950/45 border-2 border-amber-500/45 hover:border-amber-400 transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-amber-500/20 text-amber-300 text-xs font-extrabold">БЕРСЕРК ПРОИЗВОДИТЕЛЬНОСТИ</span>
              <span class="text-2xl">🔥</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-black text-white">Донк — Poco X7 Pro</h3>
            <p class="text-xs sm:text-sm text-slate-300 mt-1.5">
              Топ за свои деньги: разносит соперников в играх и бенчмарках (+25% урона в категории Игры), но быстрее греется.
            </p>
            <div class="mt-4 space-y-1.5 text-xs mono bg-slate-950/60 p-3 rounded-xl border border-slate-800">
              <div class="flex justify-between"><span class="text-slate-400">Базовый AnTuTu:</span><span class="text-amber-300 font-bold">1 650 000 баллов</span></div>
              <div class="flex justify-between"><span class="text-slate-400">Стартовое HP:</span><span class="text-emerald-400 font-bold">120 HP</span></div>
              <div class="flex justify-between"><span class="text-slate-400">Пассивка:</span><span class="text-amber-300 font-bold">+25% урон в Играх</span></div>
            </div>
          </div>
          <button onclick="initProfile('donk')" class="btn-pop mt-5 w-full py-3.5 rounded-xl bg-gradient-to-r from-amber-500 to-orange-500 text-slate-950 font-black text-sm sm:text-base shadow-lg cursor-pointer">
            ИГРАТЬ ЗА ДОНКА (POCO X7 PRO)
          </button>
        </div>

        <!-- Егор -->
        <div class="rounded-2xl p-5 bg-gradient-to-br from-slate-900 via-slate-900 to-cyan-950/45 border-2 border-cyan-500/45 hover:border-cyan-400 transition-all flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-cyan-500/20 text-cyan-300 text-xs font-extrabold">СПРИНТЕР С БЕСКОНЕЧНОЙ БАТАРЕЕЙ</span>
              <span class="text-2xl">⚡</span>
            </div>
            <h3 class="text-xl sm:text-2xl font-black text-white">Егор — OnePlus Ace 6T</h3>
            <p class="text-xs sm:text-sm text-slate-300 mt-1.5">
              Молниеносная зарядка 100W+, сверхплавный экран и отличное охлаждение. Пока остальные ищут розетку, он уже на 100%.
            </p>
            <div class="mt-4 space-y-1.5 text-xs mono bg-slate-950/60 p-3 rounded-xl border border-slate-800">
              <div class="flex justify-between"><span class="text-slate-400">Базовый AnTuTu:</span><span class="text-cyan-300 font-bold">1 720 000 баллов</span></div>
              <div class="flex justify-between"><span class="text-slate-400">Стартовое HP:</span><span class="text-emerald-400 font-bold">130 HP</span></div>
              <div class="flex justify-between"><span class="text-slate-400">Пассивка:</span><span class="text-cyan-300 font-bold">+45% заряда и -25% нагрева</span></div>
            </div>
          </div>
          <button onclick="initProfile('egor')" class="btn-pop mt-5 w-full py-3.5 rounded-xl bg-gradient-to-r from-cyan-400 to-sky-500 text-slate-950 font-black text-sm sm:text-base shadow-lg cursor-pointer">
            ИГРАТЬ ЗА ЕГОРА (ONEPLUS ACE 6T)
          </button>
        </div>
      </div>

      <div id="continueSavedBox" class="hidden mt-5 pt-4 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between gap-3">
        <div class="text-xs sm:text-sm text-slate-300">
          💾 Найдено сохранение: <span id="savedSummaryText" class="font-bold text-amber-300"></span>
        </div>
        <button onclick="loadSavedProfile()" class="btn-pop px-5 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black text-xs sm:text-sm cursor-pointer">
          ПРОДОЛЖИТЬ СОХРАНЁННУЮ ИГРУ ➔
        </button>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- ВКЛАДКА 1: ЛЕСТНИЦА ИЗ 7 БОССОВ                           -->
    <!-- ========================================================= -->
    <section id="tab-bosses" class="hidden glass-panel rounded-3xl p-4 sm:p-6">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
        <div>
          <h2 class="text-lg sm:text-2xl font-black text-white">🏆 Лестница Боссов: Могни их всех!</h2>
          <p class="text-xs text-slate-400">Побеждай соперников, открывай следующих и фарми Мог-коины на топовые смартфоны</p>
        </div>
        <button onclick="resetSavePrompt()" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-rose-950/60 border border-slate-700 text-[11px] text-slate-400 hover:text-rose-300 cursor-pointer">
          Сменить бойца / Сброс
        </button>
      </div>

      <div id="bossListGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3.5">
        <!-- Карточки боссов рендерятся через JS -->
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- ВКЛАДКА 2: МАГАЗИН АПГРЕЙДОВ И ТОПОВЫХ ФЛАГМАНОВ          -->
    <!-- ========================================================= -->
    <section id="tab-shop" class="hidden glass-panel rounded-3xl p-4 sm:p-6 space-y-6">
      <!-- Секция А: Тюнинг и запчасти -->
      <div>
        <div class="flex items-center justify-between mb-3">
          <div>
            <h2 class="text-lg sm:text-xl font-black text-white">🔧 Тюнинг и апгрейд девайса</h2>
            <p class="text-xs text-slate-400">Улучшают характеристики любого твоего смартфона и бустят баллы AnTuTu</p>
          </div>
        </div>
        <div id="upgradesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3"></div>
      </div>

      <!-- Секция Б: Боевые расходники -->
      <div>
        <h3 class="text-base sm:text-lg font-black text-amber-300 mb-2">🎒 Боевые расходники (можно юзать прямо в бою)</h3>
        <div id="consumablesGrid" class="grid grid-cols-1 sm:grid-cols-3 gap-3"></div>
      </div>

      <!-- Секция В: Покупка топовых флагманов -->
      <div>
        <h3 class="text-base sm:text-lg font-black text-cyan-300 mb-1">📱 Магазин Ультра-Флагманов</h3>
        <p class="text-xs text-slate-400 mb-3">Купи новый смартфон — он сразу экипируется, меняет скин на арене и даёт мощные пассивки!</p>
        <div id="phonesShopGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5"></div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- ВКЛАДКА 3: ТЕСТ ANTUTU                                    -->
    <!-- ========================================================= -->
    <section id="tab-antutu" class="hidden glass-panel rounded-3xl p-4 sm:p-6">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
        <!-- Левая и центральная часть: Canvas бенчмарка -->
        <div class="lg:col-span-2 flex flex-col gap-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
              <h2 class="text-lg sm:text-2xl font-black text-white">🚀 Бенчмарк AnTuTu v11 Pro</h2>
              <p id="antutuDeviceLabel" class="text-xs text-cyan-300 font-semibold">Тестируемое устройство: Poco X7 Pro</p>
            </div>
            <button id="runAntutuBtn" onclick="startAntutuBenchmark()" class="btn-pop px-5 py-2.5 rounded-xl bg-gradient-to-r from-amber-400 to-orange-500 text-slate-950 font-black text-xs sm:text-sm shadow-lg cursor-pointer">
              ▶ ЗАПУСТИТЬ ТЕСТ ANTUTU
            </button>
          </div>

          <div class="relative w-full h-[250px] sm:h-[300px] rounded-2xl overflow-hidden border border-slate-700 bg-slate-950">
            <canvas id="antutuCanvas"></canvas>
            <!-- Оверлей сертификата -->
            <div id="antutuResultCard" class="hidden absolute inset-3 sm:inset-6 bg-slate-950/95 border-2 border-amber-400 rounded-2xl p-4 flex flex-col justify-between">
              <div class="flex items-center justify-between">
                <span class="px-2.5 py-1 rounded bg-amber-500/20 text-amber-300 text-xs font-extrabold">СЕРТИФИКАТ ANTUTU</span>
                <span id="antutuRankBadge" class="text-xs font-black text-emerald-400">МЕСТО #1 В ТУСОВКЕ</span>
              </div>
              <div class="text-center my-1">
                <div class="text-xs text-slate-400">Итоговый результат производительности</div>
                <div id="antutuFinalScore" class="mono text-3xl sm:text-5xl font-black bg-gradient-to-r from-amber-300 via-yellow-200 to-cyan-300 bg-clip-text text-transparent">
                  2 450 120
                </div>
              </div>
              <div id="antutuSubScores" class="grid grid-cols-4 gap-2 text-center mono text-xs bg-slate-900 p-2.5 rounded-xl border border-slate-800">
              </div>
              <div class="flex items-center justify-between text-xs text-slate-300 mt-1">
                <span id="antutuRewardText" class="text-emerald-400 font-bold">+150 ₽ за рекорд!</span>
                <button onclick="document.getElementById('antutuResultCard').classList.add('hidden')" class="px-3 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-white font-bold cursor-pointer">
                  Закрыть
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Правая колонка: Таблица лидеров AnTuTu -->
        <div class="rounded-2xl bg-slate-900/90 border border-slate-800 p-4 flex flex-col justify-between">
          <div>
            <h3 class="text-sm sm:text-base font-black text-amber-300 mb-1">🏅 Рейтинг AnTuTu среди всех</h3>
            <p class="text-[11px] text-slate-400 mb-3">Сравни свой телефон со смартфонами соперников</p>
            <div id="antutuLeaderboard" class="space-y-2 text-xs mono"></div>
          </div>
          <div class="mt-4 pt-3 border-t border-slate-800 text-[11px] text-slate-400">
            💡 Совет: ставь RGB-кулер и покупай топовые флагманы в магазине, чтобы обогнать даже Франкенштейна Кирмила!
          </div>
        </div>
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- ВКЛАДКА 4: ОНЛАЙН PVP МУЛЬТИПЛЕЕР ПО КОДУ                 -->
    <!-- ========================================================= -->
    <section id="tab-pvp" class="hidden glass-panel rounded-3xl p-4 sm:p-6">
      <div class="max-w-3xl mx-auto">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
          <div>
            <span class="px-2.5 py-0.5 rounded-full bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 text-[11px] font-extrabold">
              РЕАЛЬНОЕ ВРЕМЯ • P2P / ONLINE ДУЭЛЬ
            </span>
            <h2 class="text-xl sm:text-2xl font-black text-white mt-1">🌐 Онлайн Битва Флагманов 1 на 1</h2>
          </div>
          <div id="pvpConnectionStatus" class="px-3 py-1.5 rounded-xl bg-slate-800 border border-slate-700 text-xs font-bold text-slate-300">
            ● Готов к подключению
          </div>
        </div>

        <p class="text-xs sm:text-sm text-slate-300 mb-5">
          Сразись с другом на ваших прокачанных телефонах! Создай комнату, скопируй 4-значный код и отправь другу в чат.
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Создать комнату -->
          <div class="rounded-2xl p-4 bg-slate-900/90 border border-cyan-500/40 flex flex-col justify-between">
            <div>
              <h3 class="text-base font-black text-cyan-300 mb-1">1. Создать комнату</h3>
              <p class="text-xs text-slate-400 mb-3">Сгенерируй код и жди, пока друг подключится</p>
              <div id="createdRoomBox" class="hidden mb-3 p-3 rounded-xl bg-slate-950 border border-cyan-400/50 text-center">
                <div class="text-[11px] text-slate-400">Код твоей комнаты:</div>
                <div id="myRoomCodeDisplay" class="mono text-2xl font-black text-amber-300 tracking-widest my-1">MOG-0000</div>
                <button onclick="copyRoomCode()" class="px-3 py-1 rounded-lg bg-cyan-500/20 hover:bg-cyan-500/30 text-cyan-300 text-xs font-bold cursor-pointer">
                  📋 Скопировать код
                </button>
                <div id="waitingFriendText" class="text-[11px] text-emerald-400 mt-2 animate-pulse">
                  Ожидание подключения соперника...
                </div>
              </div>
            </div>
            <button onclick="createPvpRoom()" id="createRoomBtn" class="btn-pop w-full py-3 rounded-xl bg-gradient-to-r from-cyan-400 to-sky-500 text-slate-950 font-black text-xs sm:text-sm cursor-pointer">
              СОЗДАТЬ КОМНАТУ И ПОЛУЧИТЬ КОД
            </button>
          </div>

          <!-- Войти по коду -->
          <div class="rounded-2xl p-4 bg-slate-900/90 border border-amber-500/40 flex flex-col justify-between">
            <div>
              <h3 class="text-base font-black text-amber-300 mb-1">2. Войти по коду друга</h3>
              <p class="text-xs text-slate-400 mb-3">Введи 4 цифры или полный код (например, MOG-4821)</p>
              <input id="jo
