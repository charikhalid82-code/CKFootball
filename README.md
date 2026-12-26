<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Scout Vision UEFA A — Analyse vidéo avec Gemini</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-app: #0b1117;
      --bg-card: #121b24;
      --bg-card-alt: #16222d;
      --border: #223240;
      --accent: #10b981;
      --accent-hover: #059669;
      --text-main: #eef3f7;
      --text-muted: #93a4b3;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-app);
      background-image:
        radial-gradient(circle at 12% 0%, rgba(16, 185, 129, 0.08), transparent 40%),
        radial-gradient(circle at 88% 10%, rgba(56, 189, 248, 0.06), transparent 36%);
      color: var(--text-main);
      min-height: 100vh;
    }

    .card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 16px;
    }

    .input-field {
      width: 100%;
      background: #0d151c;
      border: 1px solid var(--border);
      border-radius: 10px;
      color: var(--text-main);
      padding: 0.65rem 0.85rem;
      font-size: 0.9rem;
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .input-field:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.18);
    }

    .btn-primary {
      background: var(--accent);
      color: #042117;
      font-weight: 700;
      border-radius: 10px;
      padding: 0.78rem 1.25rem;
      transition: background 0.15s ease, transform 0.1s ease, opacity 0.15s ease;
    }

    .btn-primary:hover:not(:disabled) { background: var(--accent-hover); color: #fff; }
    .btn-primary:active:not(:disabled) { transform: translateY(1px); }
    .btn-primary:disabled { opacity: 0.45; cursor: not-allowed; }

    .btn-secondary {
      background: var(--bg-card-alt);
      border: 1px solid var(--border);
      color: var(--text-main);
      font-weight: 500;
      border-radius: 10px;
      padding: 0.52rem 0.9rem;
      font-size: 0.85rem;
      transition: border-color 0.15s ease, background 0.15s ease;
    }

    .btn-secondary:hover:not(:disabled) {
      border-color: #3a5266;
      background: #1b2a37;
    }

    .btn-secondary:disabled { opacity: 0.45; cursor: not-allowed; }

    .drop-zone {
      border: 2px dashed #2a4052;
      background: #0d151c;
      border-radius: 14px;
      transition: border-color 0.15s ease, background 0.15s ease;
    }

    .drop-zone.dragover {
      border-color: var(--accent);
      background: rgba(16, 185, 129, 0.08);
    }

    /* Rendered Markdown Report */
    .report-body h1,
    .report-body h2,
    .report-body h3 {
      color: #e6f4ef;
      font-weight: 700;
      margin-top: 1.4rem;
      margin-bottom: 0.65rem;
      padding-bottom: 0.4rem;
      border-bottom: 1px solid var(--border);
      font-size: 1.05rem;
      letter-spacing: 0.01em;
    }

    .report-body h2:first-child,
    .report-body h1:first-child,
    .report-body h3:first-child {
      margin-top: 0;
    }

    .report-body p {
      color: #d6e1ea;
      line-height: 1.68;
      margin: 0.55rem 0;
      font-size: 0.94rem;
    }

    .report-body ul {
      list-style: none;
      padding-left: 0;
      margin: 0.6rem 0;
      display: flex;
      flex-direction: column;
      gap: 0.55rem;
    }

    .report-body li {
      position: relative;
      padding: 0.65rem 2.75rem 0.65rem 1.75rem;
      background: #0e171f;
      border: 1px solid #1d2c39;
      border-radius: 10px;
      line-height: 1.58;
      color: #d6e1ea;
      font-size: 0.92rem;
      transition: border-color 0.2s ease, background 0.2s ease;
    }

    .report-body li.speaking {
      border-color: rgba(16, 185, 129, 0.75);
      background: rgba(16, 185, 129, 0.08);
    }

    .action-audio-btn {
      position: absolute;
      right: 0.55rem;
      top: 0.6rem;
      width: 1.8rem;
      height: 1.8rem;
      border-radius: 8px;
      border: 1px solid #263949;
      background: #14202b;
      color: #93a4b3;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .action-audio-btn:hover {
      border-color: rgba(16, 185, 129, 0.6);
      color: #6ee7b7;
      background: rgba(16, 185, 129, 0.12);
    }

    .action-audio-btn.active {
      border-color: #10b981;
      color: #042117;
      background: #10b981;
    }

    .ts-badge.clickable-ts {
      cursor: pointer;
      transition: background 0.15s ease, transform 0.1s ease;
    }

    .ts-badge.clickable-ts:hover {
      background: rgba(16, 185, 129, 0.28);
    }

    .report-body li::before {
      content: "";
      position: absolute;
      left: 0.85rem;
      top: 1.08rem;
      width: 6px;
      height: 6px;
      border-radius: 999px;
      background: var(--accent);
    }

    .report-body strong { color: #ffffff; font-weight: 600; }
    .report-body em { color: #b6cbd9; font-style: italic; }

    .report-body .ts-badge {
      display: inline-block;
      padding: 0.05rem 0.42rem;
      border-radius: 6px;
      background: rgba(16, 185, 129, 0.14);
      border: 1px solid rgba(16, 185, 129, 0.35);
      color: #6ee7b7;
      font-variant-numeric: tabular-nums;
      font-size: 0.82em;
      font-weight: 600;
    }

    .report-body .score-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      padding: 0.15rem 0.65rem;
      border-radius: 999px;
      background: rgba(16, 185, 129, 0.18);
      border: 1px solid rgba(16, 185, 129, 0.5);
      color: #6ee7b7;
      font-weight: 700;
    }

    @keyframes pulse-ring {
      0% { transform: scale(0.9); opacity: 0.9; }
      100% { transform: scale(1.6); opacity: 0; }
    }

    .spinner {
      width: 18px;
      height: 18px;
      border: 2px solid rgba(255, 255, 255, 0.25);
      border-top-color: currentColor;
      border-radius: 50%;
      animation: spin 0.75s linear infinite;
    }

    @keyframes spin { to { transform: rotate(360deg); } }

    .toast {
      position: fixed;
      bottom: 1.25rem;
      right: 1.25rem;
      z-index: 60;
      padding: 0.75rem 1.1rem;
      border-radius: 10px;
      background: #172430;
      border: 1px solid var(--border);
      color: #eef3f7;
      font-size: 0.88rem;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
      transform: translateY(12px);
      opacity: 0;
      pointer-events: none;
      transition: all 0.2s ease;
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    @media print {
      body { background: #ffffff !important; color: #111827 !important; }
      .no-print { display: none !important; }
      .card { border: 1px solid #d1d5db !important; background: #ffffff !important; }
      .report-body h2, .report-body h3, .report-body strong { color: #111827 !important; border-color: #d1d5db !important; }
      .report-body p, .report-body li { color: #1f2937 !important; background: #f9fafb !important; border-color: #e5e7eb !important; }
      .report-body .ts-badge, .report-body .score-badge { color: #065f46 !important; background: #ecfdf5 !important; border-color: #a7f3d0 !important; }
      main { display: block !important; max-width: 100% !important; padding: 0 !important; }
    }
  </style>
</head>
<body class="antialiased">

  <!-- Header -->
  <header class="no-print border-b border-[#1d2c39] bg-[#0b1117]/90 backdrop-blur sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-emerald-500/15 border border-emerald-500/40 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="12" cy="12" r="9"></circle>
            <path d="M12 7l3 2-1.1 3.5h-3.8L9 9z"></path>
            <path d="M12 3v4"></path>
            <path d="M4.2 9.5L9 9"></path>
            <path d="M19.8 9.5L15 9"></path>
            <path d="M6.5 19.2L10.1 12.5"></path>
            <path d="M17.5 19.2L13.9 12.5"></path>
          </svg>
        </div>
        <div class="min-w-0">
          <h1 class="text-base sm:text-lg font-bold tracking-tight text-white truncate">Scout Vision — Analyse vidéo Gemini</h1>
          <p class="text-xs text-[#93a4b3] truncate">Rapport de scout structuré en 4 parties (profil UEFA A)</p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <button id="toggleApiPanel" type="button" class="btn-secondary flex items-center gap-2">
          <span id="apiStatusDot" class="w-2 h-2 rounded-full bg-amber-400"></span>
          <span class="hidden sm:inline">Configuration API</span>
          <span class="sm:hidden">API</span>
        </button>
      </div>
    </div>

    <!-- Collapsible API Config Drawer -->
    <div id="apiPanel" class="border-t border-[#1d2c39] bg-[#0e161d] hidden">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4 grid grid-cols-1 md:grid-cols-12 gap-4 items-end">
        <div class="md:col-span-6">
          <label for="apiKeyInput" class="block text-xs font-semibold text-[#b8c7d4] mb-1.5">
            Clé API Google Gemini
          </label>
          <div class="relative flex items-center">
            <input id="apiKeyInput" type="password" class="input-field pr-24" placeholder="Collez votre clé API Gemini..." autocomplete="off" />
            <button id="toggleKeyVisibility" type="button" class="absolute right-2 px-2.5 py-1 text-xs rounded-md bg-[#1a2834] text-[#b8c7d4] hover:text-white border border-[#2a3f51]">
              Afficher
            </button>
          </div>
          <p class="text-[11px] text-[#7c90a1] mt-1">
            Conservée uniquement dans votre navigateur et envoyée directement vers l'API officielle Google Gemini.
          </p>
        </div>

        <div class="md:col-span-4">
          <label for="modelSelect" class="block text-xs font-semibold text-[#b8c7d4] mb-1.5">
            Modèle Gemini
          </label>
          <select id="modelSelect" class="input-field">
            <option value="gemini-3.5-flash-lite" selected>gemini-3.5-flash-lite (recommandé)</option>
            <option value="gemini-3.5-flash">gemini-3.5-flash</option>
            <option value="gemini-2.5-flash">gemini-2.5-flash (ancien)</option>
            <option value="gemini-2.5-pro">gemini-2.5-pro (ancien)</option>
            <option value="custom">Autre modèle (saisie libre)</option>
          </select>
          <input id="customModelInput" type="text" class="input-field mt-2 hidden" placeholder="Ex : gemini-3.5-flash-lite" />
        </div>

        <div class="md:col-span-2 flex items-center gap-2">
          <label class="flex items-center gap-2 text-xs text-[#b8c7d4] cursor-pointer select-none pb-2.5">
            <input id="rememberKey" type="checkbox" class="rounded accent-emerald-500 w-4 h-4" />
            <span>Mémoriser</span>
          </label>
        </div>

        <div class="md:col-span-6">
          <label for="ttsModelInput" class="block text-xs font-semibold text-[#b8c7d4] mb-1.5">
            Modèle voix off Gemini (TTS)
          </label>
          <input id="ttsModelInput" type="text" class="input-field" value="gemini-2.5-flash-preview-tts" placeholder="Ex : gemini-2.5-flash-preview-tts" />
        </div>

        <div class="md:col-span-4">
          <label for="ttsVoiceSelect" class="block text-xs font-semibold text-[#b8c7d4] mb-1.5">
            Voix analyste (export vidéo)
          </label>
          <select id="ttsVoiceSelect" class="input-field">
            <option value="Charon" selected>Charon (grave, informative)</option>
            <option value="Orus">Orus (posée, ferme)</option>
            <option value="Puck">Puck (dynamique)</option>
            <option value="Kore">Kore (claire, ferme)</option>
            <option value="Aoede">Aoede (naturelle)</option>
          </select>
        </div>

        <div class="md:col-span-2 flex items-center">
          <label class="flex items-center gap-2 text-xs text-[#b8c7d4] cursor-pointer select-none pb-2.5">
            <input id="includeTtsInExport" type="checkbox" class="rounded accent-emerald-500 w-4 h-4" checked />
            <span>Voix dans l'export</span>
          </label>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 py-6 grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

    <!-- Left Column: Inputs (Video + Player + Prompt) -->
    <section class="no-print lg:col-span-5 flex flex-col gap-5">

      <!-- 1. Video Upload Card -->
      <div class="card p-5">
        <div class="flex items-center justify-between mb-3">
          <h2 class="text-sm font-bold uppercase tracking-wider text-emerald-400">1. Vidéo de la séquence</h2>
          <button id="clearVideoBtn" type="button" class="text-xs text-[#93a4b3] hover:text-rose-400 hidden">
            Retirer la vidéo
          </button>
        </div>

        <!-- Drop Zone -->
        <label id="dropZone" for="videoInput" class="drop-zone flex flex-col items-center justify-center text-center p-6 cursor-pointer">
          <div class="w-12 h-12 rounded-full bg-emerald-500/10 border border-emerald-500/30 flex items-center justify-center mb-3">
            <svg class="w-6 h-6 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
              <polyline points="17 8 12 3 7 8"></polyline>
              <line x1="12" y1="3" x2="12" y2="15"></line>
            </svg>
          </div>
          <p class="text-sm font-semibold text-white">Téléchargez ou déposez une vidéo ici</p>
          <p class="text-xs text-[#8ea1b0] mt-1">MP4, MOV, WebM • Transfert direct ≤ 15 Mo, Files API au-delà</p>
          <span class="mt-3 inline-flex items-center px-3 py-1.5 rounded-lg bg-[#16222d] border border-[#283c4d] text-xs font-medium text-[#d6e1ea]">
            Parcourir un fichier vidéo
          </span>
        </label>
        <input id="videoInput" type="file" accept="video/*" class="hidden" />

        <!-- Preview Player -->
        <div id="videoPreviewWrap" class="hidden mt-1">
          <div class="relative rounded-xl overflow-hidden bg-black border border-[#223240]">
            <video id="videoPreview" controls playsinline class="w-full max-h-64 block mx-auto"></video>
            <div id="liveCaptionOverlay" class="hidden pointer-events-none absolute left-3 right-3 bottom-11 px-3 py-2 rounded-lg bg-[#090f14]/88 border-l-4 border-emerald-400 text-white text-xs sm:text-[13px] leading-snug font-medium shadow-lg"></div>
          </div>
          <div class="mt-3 flex flex-wrap items-center justify-between gap-2 text-xs text-[#93a4b3] bg-[#0e171f] border border-[#1d2c39] rounded-lg px-3 py-2">
            <span id="videoFileName" class="font-medium text-white truncate max-w-[60%]"></span>
            <span id="videoMeta" class="tabular-nums"></span>
          </div>
          <div id="transferModeBadge" class="mt-2 text-[11px] text-emerald-300/90 flex items-center gap-1.5">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
            <span id="transferModeText"></span>
          </div>
        </div>
      </div>

      <!-- 2. Player Context Card -->
      <div class="card p-5">
        <h2 class="text-sm font-bold uppercase tracking-wider text-emerald-400 mb-3">2. Contexte joueur</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label for="playerName" class="block text-xs font-medium text-[#b8c7d4] mb-1">Nom du joueur</label>
            <input id="playerName" type="text" class="input-field" value="Nasser lah" placeholder="Ex : Pedri, Bouaadi..." />
          </div>
          <div>
            <label for="playerPosition" class="block text-xs font-medium text-[#b8c7d4] mb-1">Poste</label>
            <select id="playerPositionSelect" class="input-field">
              <option value="défenseur">Défenseur</option>
              <option value="latéral gauche">Latéral gauche</option>
              <option value="latéral droit">Latéral droit</option>
              <option value="défenseur central">Défenseur central</option>
              <option value="milieu de terrain">Milieu de terrain</option>
              <option value="milieu défensif">Milieu défensif</option>
              <option value="milieu relayeur">Milieu relayeur</option>
              <option value="milieu offensif">Milieu offensif</option>
              <option value="ailier">Ailier</option>
              <option value="attaquant">Attaquant</option>
              <option value="gardien de but">Gardien de but</option>
              <option value="autre">Autre (personnaliser)</option>
            </select>
          </div>
        </div>
        <div id="customPositionWrap" class="hidden mt-3">
          <label for="customPosition" class="block text-xs font-medium text-[#b8c7d4] mb-1">Préciser le poste</label>
          <input id="customPosition" type="text" class="input-field" placeholder="Ex : piston gauche, meneur reculé..." />
        </div>
        <div class="mt-3.5">
          <label for="languageSelect" class="block text-xs font-medium text-[#b8c7d4] mb-1">Langue du rapport et de la voix</label>
          <select id="languageSelect" class="input-field">
            <option value="fr" selected>Français (FR)</option>
            <option value="es">Español (ES)</option>
            <option value="en">English (EN)</option>
            <option value="ar">العربية (AR)</option>
          </select>
        </div>
      </div>

      <!-- 3. Prompt Editor Card -->
      <div class="card p-5">
        <div class="flex items-center justify-between gap-2">
          <button id="togglePromptBtn" type="button" class="flex items-center gap-2 text-left text-sm font-bold uppercase tracking-wider text-emerald-400">
            <span>3. Prompt UEFA A intégré</span>
            <svg id="promptChevron" class="w-4 h-4 transition-transform" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="6 9 12 15 18 9"></polyline>
            </svg>
          </button>
          <div class="flex items-center gap-2">
            <button id="copyPromptBtn" type="button" class="text-xs text-[#93a4b3] hover:text-white">Copier</button>
            <button id="resetPromptBtn" type="button" class="text-xs text-[#93a4b3] hover:text-emerald-400">Réinitialiser</button>
          </div>
        </div>
        <p class="text-xs text-[#8ea1b0] mt-1.5">
          Les variables <code class="text-emerald-300">{JOUEUR}</code> et <code class="text-emerald-300">{POSTE}</code> sont remplacées automatiquement lors de l'envoi.
        </p>

        <div id="promptEditorWrap" class="hidden mt-3">
          <textarea id="promptTextarea" rows="16" class="input-field font-mono text-xs leading-relaxed resize-y"></textarea>
        </div>
      </div>

      <!-- Action Button & Progress -->
      <div class="flex flex-col gap-2.5">
        <button id="analyzeBtn" type="button" class="btn-primary w-full flex items-center justify-center gap-2.5 text-sm shadow-lg shadow-emerald-950/50">
          <svg id="analyzeIcon" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="5 3 19 12 5 21 5 3"></polygon>
          </svg>
          <span id="analyzeSpinner" class="spinner hidden"></span>
          <span id="analyzeBtnText">Analyser la vidéo avec Gemini</span>
        </button>

        <button id="demoReportBtn" type="button" class="btn-secondary w-full text-center">
          Voir un aperçu de rapport (exemple sans API)
        </button>

        <div id="statusBox" class="hidden rounded-xl px-4 py-3 text-xs border"></div>
      </div>
    </section>

    <!-- Right Column: Scouting Report Output -->
    <section class="lg:col-span-7 flex flex-col gap-5">

      <div class="card p-5 sm:p-6 min-h-[540px] flex flex-col">
        <!-- Report Header -->
        <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-[#1d2c39]">
          <div>
            <h2 id="reportTitle" class="text-base sm:text-lg font-bold text-white">Rapport d'observation</h2>
            <p id="reportSubtitle" class="text-xs text-[#93a4b3] mt-0.5">Importez une vidéo et lancez l'analyse pour générer la fiche.</p>
          </div>

          <div class="no-print flex flex-wrap items-center gap-2">
            <div id="viewSwitch" class="hidden bg-[#0d151c] border border-[#223240] rounded-lg p-0.5 flex">
              <button id="tabRendered" type="button" class="px-2.5 py-1 rounded-md text-xs font-medium bg-[#1a2834] text-white">Aperçu</button>
              <button id="tabMarkdown" type="button" class="px-2.5 py-1 rounded-md text-xs font-medium text-[#93a4b3] hover:text-white">Markdown</button>
            </div>
            <button id="copyReportBtn" type="button" class="btn-secondary text-xs" disabled>Copier</button>
            <button id="downloadMdBtn" type="button" class="btn-secondary text-xs" disabled>Exporter .md</button>
            <button id="printBtn" type="button" class="btn-secondary text-xs" disabled>PDF / Imprimer</button>
          </div>
        </div>

        <!-- Empty State -->
        <div id="emptyState" class="flex-1 flex flex-col items-center justify-center text-center py-14 px-4">
          <div class="w-16 h-16 rounded-2xl bg-[#16222d] border border-[#263847] flex items-center justify-center mb-4">
            <svg class="w-8 h-8 text-[#5c768b]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
              <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
              <polyline points="14 2 14 8 20 8"></polyline>
              <line x1="16" y1="13" x2="8" y2="13"></line>
              <line x1="16" y1="17" x2="8" y2="17"></line>
              <line x1="10" y1="9" x2="8" y2="9"></line>
            </svg>
          </div>
          <p class="text-sm font-semibold text-[#d6e1ea]">Aucun rapport généré pour le moment</p>
          <p class="text-xs text-[#8ea1b0] max-w-md mt-1.5 leading-relaxed">
            1. Renseignez votre clé API Gemini dans <strong>Configuration API</strong>.<br />
            2. Téléchargez la vidéo de votre joueur et précisez son poste.<br />
            3. Cliquez sur <strong>Analyser la vidéo avec Gemini</strong>.
          </p>
        </div>

        <!-- Audio Commentary Toolbar -->
        <div id="audioBar" class="no-print hidden mt-3 px-3.5 py-2.5 rounded-xl bg-[#0e171f] border border-[#1d2c39] flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-2">
            <button id="openDescVideoBtn" type="button" class="btn-secondary text-xs flex items-center gap-1.5 border-emerald-500/60 bg-emerald-500/15 text-emerald-200 hover:bg-emerald-500/25 hover:text-white font-semibold">
              <span>▶</span>
              <span>Description</span>
            </button>
            <button id="playAllAudioBtn" type="button" class="btn-secondary text-xs flex items-center gap-1.5 border-[#2b4052] text-[#d6e1ea] hover:text-white">
              <span id="playAllAudioIcon">🔊</span>
              <span id="playAllAudioText">Lire rapport</span>
            </button>
            <button id="stopAudioBtn" type="button" class="btn-secondary text-xs hidden text-rose-300 border-rose-500/30">
              Arrêter
            </button>
            <label class="flex items-center gap-1.5 text-xs text-[#b8c7d4] cursor-pointer select-none pl-1">
              <input id="syncVideoAudio" type="checkbox" class="rounded accent-emerald-500 w-3.5 h-3.5" checked />
              <span>Synchro vidéo</span>
            </label>
            <label class="flex items-center gap-1.5 text-xs text-emerald-200 cursor-pointer select-none pl-1" title="Coupe automatiquement le son d'origine de la vidéo pendant la lecture du commentaire pour éviter tout mélange audio">
              <input id="muteVideoDuringSpeech" type="checkbox" class="rounded accent-emerald-500 w-3.5 h-3.5" checked />
              <span>Couper son vidéo</span>
            </label>
            <label class="flex items-center gap-1.5 text-xs text-[#b8c7d4] cursor-pointer select-none pl-1" title="Affiche la description synchronisée directement sur le lecteur vidéo">
              <input id="showLiveCaptions" type="checkbox" class="rounded accent-emerald-500 w-3.5 h-3.5" checked />
              <span>Bandeau direct</span>
            </label>
            <button id="exportSrtBtn" type="button" class="btn-secondary text-xs" title="Télécharger les sous-titres horodatés (.srt)">
              Sous-titres .srt
            </button>
            <button id="exportVideoBtn" type="button" class="btn-secondary text-xs border-sky-500/35 text-sky-300 hover:text-white" title="Générer une vidéo indépendante avec voix off Gemini et bandeaux">
              Exporter vidéo (voix + texte)
            </button>
          </div>

          <div class="flex flex-wrap items-center gap-2.5">
            <div class="flex items-center gap-1.5">
              <select id="voiceSelect" class="bg-[#0b1117] border border-[#223240] rounded-lg text-[11px] text-[#d6e1ea] px-2 py-1 max-w-[170px] outline-none"></select>
              <span id="voiceEngineBadge" class="hidden text-[10px] px-2 py-0.5 rounded-full bg-amber-500/15 border border-amber-500/35 text-amber-200 whitespace-nowrap"></span>
            </div>
            <label class="flex items-center gap-1.5 text-[11px] text-[#93a4b3]" title="Avance ou retarde légèrement le déclenchement des descriptions">
              <span>Décalage</span>
              <input id="syncOffsetSlider" type="range" min="-2" max="2" step="0.25" value="0" class="w-16 accent-sky-400" />
              <span id="syncOffsetValue" class="tabular-nums text-[#d6e1ea] w-9">0.0s</span>
            </label>
            <label class="flex items-center gap-1.5 text-[11px] text-[#93a4b3]">
              <span>Vitesse</span>
              <input id="rateSlider" type="range" min="0.8" max="1.4" step="0.05" value="1.0" class="w-16 accent-emerald-500" />
              <span id="rateValue" class="tabular-nums text-[#d6e1ea] w-7">1.0x</span>
            </label>
          </div>
        </div>

        <!-- Standalone Video Export Progress -->
        <div id="exportProgressWrap" class="no-print hidden mt-2.5 px-3.5 py-2.5 rounded-xl bg-sky-500/10 border border-sky-500/30">
          <div class="flex items-center justify-between gap-2 text-xs text-sky-200 mb-1.5">
            <span id="exportProgressText">Préparation de l'export vidéo...</span>
            <button id="cancelExportBtn" type="button" class="text-[11px] text-rose-300 hover:underline">Annuler</button>
          </div>
          <div class="w-full h-1.5 rounded-full bg-[#0b1117] overflow-hidden">
            <div id="exportProgressBar" class="h-full bg-sky-400 transition-all duration-150" style="width:0%"></div>
          </div>
          <p class="text-[11px] text-sky-200/75 mt-1.5">
            Génère la voix off française via Gemini TTS, atténue le son d'origine, incruste les bandeaux d'analyse et mixe tout dans la vidéo téléchargée (.webm).
          </p>
        </div>

        <!-- Rendered Output -->
        <div id="renderedReportWrap" class="hidden pt-4 report-body flex-1"></div>

        <!-- Raw Markdown Output -->
        <div id="rawMarkdownWrap" class="hidden pt-4 flex-1">
          <textarea id="rawMarkdownTextarea" readonly rows="20" class="input-field font-mono text-xs leading-relaxed h-full min-h-[380px] resize-y"></textarea>
        </div>
      </div>

      <!-- Session History -->
      <div id="historyCard" class="no-print card p-5 hidden">
        <div class="flex items-center justify-between mb-3">
          <h3 class="text-xs font-bold uppercase tracking-wider text-[#93a4b3]">Historique de la session</h3>
          <button id="clearHistoryBtn" type="button" class="text-xs text-[#8ea1b0] hover:text-rose-400">Vider</button>
        </div>
        <div id="historyList" class="flex flex-col gap-2"></div>
      </div>
    </section>
  </main>

  <!-- Dedicated Second Video View: Description par action (Zero audio overlap) -->
  <div id="descVideoModal" class="no-print hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6">
    <div class="w-full max-w-4xl bg-[#0e161d] border border-[#243646] rounded-2xl shadow-2xl overflow-hidden flex flex-col max-h-[92vh]">
      <div class="px-5 py-3.5 border-b border-[#1d2c39] flex items-center justify-between gap-3 bg-[#111b24]">
        <div class="min-w-0">
          <h3 id="descModalTitle" class="text-sm sm:text-base font-bold text-white truncate">Vidéo commentée — Description par action</h3>
          <p class="text-[11px] text-emerald-300/90">Audio séparé du rapport : aucune superposition sonore.</p>
        </div>
        <button id="closeDescModalBtn" type="button" class="btn-secondary text-xs shrink-0">Fermer</button>
      </div>

      <div class="p-4 sm:p-5 overflow-y-auto flex flex-col gap-4">
        <div class="relative rounded-xl overflow-hidden bg-black border border-[#223240]">
          <video id="descVideoPlayer" controls playsinline class="w-full max-h-[50vh] block mx-auto"></video>
          <div id="descModalBadge" class="pointer-events-none absolute left-3 top-3 px-2.5 py-1 rounded bg-[#0b1117]/80 border-l-4 border-emerald-400 text-[11px] font-bold text-white uppercase tracking-wide"></div>
          <div id="descModalCaption" class="hidden pointer-events-none absolute left-3 right-3 bottom-12 px-3.5 py-2.5 rounded-lg bg-[#090f14]/90 border-l-4 border-emerald-400 text-white text-xs sm:text-sm leading-snug font-medium shadow-lg"></div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-3">
          <div class="flex flex-wrap items-center gap-2">
            <button id="descPlaySequenceBtn" type="button" class="btn-primary text-xs py-2 px-3.5">
              Lancer la lecture commentée
            </button>
            <button id="descStopBtn" type="button" class="btn-secondary text-xs text-rose-300 border-rose-500/30 hidden">
              Arrêter
            </button>
            <label class="flex items-center gap-1.5 text-xs text-[#b8c7d4] cursor-pointer select-none pl-1">
              <input id="descMuteOriginal" type="checkbox" class="rounded accent-emerald-500 w-3.5 h-3.5" checked />
              <span>Vidéo muette (voix seule)</span>
            </label>
            <label class="flex items-center gap-1.5 text-[11px] text-[#93a4b3] pl-1">
              <span>Décalage</span>
              <span id="descOffsetBadge" class="tabular-nums text-sky-300 font-semibold">0.0s</span>
            </label>
          </div>

          <button id="descExportBtn" type="button" class="btn-secondary text-xs border-sky-500/35 text-sky-300 hover:text-white">
            Exporter cette vidéo (.webm)
          </button>
        </div>

        <div>
          <p class="text-[11px] font-bold uppercase tracking-wider text-[#93a4b3] mb-2">Actions détectées (cliquez pour lire l'action isolée)</p>
          <div id="descActionChips" class="flex flex-wrap gap-2"></div>
        </div>
      </div>
    </div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    const DEFAULT_PROMPT = `Tu es un analyste footballistique professionnel (licence UEFA A).
Tu agis comme un scout qui observe une séquence vidéo pour évaluer un joueur.

CONTEXTE :
- Joueur : {JOUEUR}
- Poste : {POSTE}


MISSION :
Analyse la séquence et produis un rapport structuré en 4 parties.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. POINTS FORTS (3 à 5 bullets)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Chaque point doit s'appuyer sur une observation VISIBLE dans la vidéo
- Cite le timestamp (ex: "à 0:04") entre parenthèses
- Utilise un vocabulaire technique (pressing, transition, appel, etc.)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2. POINTS FAIBLES (2 à 4 bullets)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Même règle : observation visuelle + timestamp
- Distingue "faiblesse observée" et "non observable"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3. CONTRIBUTION AU JEU (1 paragraphe, 5-7 lignes)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Rôle tactique apparent
- Type de joueur (ex: "meneur créatif", "attaquant de profondeur")
- Niveau d'implication collectif

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
4. ÉVALUATION GLOBALE (note sur 10 + 1 phrase)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- Note justifiée uniquement sur ce qui est observable
- Précise "sur cette séquence uniquement"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CONTRAINTES STRICTES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ N'invente AUCUNE statistique chiffrée (distance, vitesse, km/h, %)
❌ Ne prétends pas identifier le joueur si tu ne le reconnais pas
❌ Pas de comparaison avec des joueurs célèbres
✅ Si une info n'est pas visible : écris "non observable sur cette vidéo"
✅ Reste factuel et prudent dans tes jugements
✅ Ton professionnel, comme un vrai rapport de scout

FORMAT : Markdown propre, prêt à être lu par un entraîneur.`;

    const LANG_CONFIG = {
      fr: {
        name: 'Français',
        speechLang: 'fr-FR',
        dir: 'ltr',
        actionLabel: 'Action',
        reportTitleLabel: "Rapport d'observation",
        promptRule: "\n\nLANGUE DE SORTIE : Rédige l'intégralité du rapport en français professionnel (analyse UEFA A)."
      },
      es: {
        name: 'Español',
        speechLang: 'es-ES',
        dir: 'ltr',
        actionLabel: 'Acción',
        reportTitleLabel: "Informe de scouting",
        promptRule: "\n\nIDIOMA DE SALIDA OBLIGATORIO: Redacta todo el informe en español profesional (análisis UEFA A). Utiliza los mismos 4 apartados numerados y mantén los timestamps en formato (ej: 'en 0:04'). Si algo no es visible, escribe 'no observable en este vídeo'."
      },
      en: {
        name: 'English',
        speechLang: 'en-US',
        dir: 'ltr',
        actionLabel: 'Action',
        reportTitleLabel: "Scouting report",
        promptRule: "\n\nREQUIRED OUTPUT LANGUAGE: Write the entire scouting report in professional English (UEFA A analysis). Keep the exact 4 numbered sections and timestamps (e.g. 'at 0:04'). If something is not visible, write 'not observable in this video'."
      },
      ar: {
        name: 'العربية',
        speechLang: 'ar-SA',
        dir: 'rtl',
        actionLabel: 'اللقطة',
        reportTitleLabel: "تقرير الكشافة",
        promptRule: "\n\nلغة التقرير المطلوبة: اكتب التقرير الكامل باللغة العربية الاحترافية (تحليل مدرب حاصل على رخصة UEFA A). حافظ على الأقسام الأربعة المرقّمة واذكر التوقيت لكل ملاحظة (مثال: 'في 0:04'). إذا لم تكن المعلومة ظاهرة، اكتب 'غير قابل للملاحظة في هذا الفيديو'."
      }
    };

    const SAMPLE_REPORTS = {
      fr: `## 1. Points forts

- **Prise de balle orientée et sortie de pressing** : à la réception dans son camp (à 0:05–0:08), le joueur ajuste son orientation corporelle pour effacer le premier rideau adverse et progresser dans l'espace libre.
- **Conduite de balle en transition** : une fois la pression initiale éliminée (à 0:09–0:13), il accélère balle au pied pour faire remonter le bloc équipe vers la ligne médiane.
- **Disponibilité et lecture du jeu** : il se démarque en soutien intérieur (à 0:15–0:18) puis déclenche une passe diagonale vers l'avant en direction d'un partenaire démarqué.

## 2. Points faibles

- **Faiblesse observée — Prise de risque en zone basse** (à 0:07) : conserver le ballon dans l'axe proche de sa propre surface expose à une récupération adverse dangereuse face à un pressing plus dense.
- **Non observable sur cette vidéo — Solidité défensive sur attaque placée et jeu aérien** : le positionnement sans ballon en bloc bas et les duels aériens sont **non observables sur cette vidéo**.

## 3. Contribution au jeu

*Ceci est un rapport d'exemple affiché sans appel API.* Le joueur présente un profil dynamique et entreprenant dans la première relance et la transition, avec une volonté claire d'apporter de la verticalité balle au pied.

## 4. Évaluation globale

**Note : 6,5 / 10** — **Sur cette séquence uniquement**, le joueur montre des bases techniques et de prise d'initiative intéressantes.`,
      es: `## 1. Puntos fuertes

- **Control orientado y salida ante presión** : al recibir en campo propio (en 0:05–0:08), orienta su cuerpo para superar la primera línea rival y avanzar hacia el espacio libre.
- **Conducción en transición** : superada la presión inicial (en 0:09–0:13), acelera con el balón controlado para hacer progresar al equipo hasta la línea media.
- **Disponibilidad y lectura de juego** : ofrece apoyo interior sin balón (en 0:15–0:18) y filtra un pase diagonal hacia un compañero desmarcado.

## 2. Puntos débiles

- **Debilidad observada — Riesgo en zona baja** (en 0:07) : conservar el balón cerca del área propia expone a una pérdida peligrosa ante una presión rival más coordinada.
- **No observable en este vídeo — Solidez defensiva en bloque bajo y juego aéreo** : el posicionamiento sin balón y los duelos aéreos son **no observables en este vídeo**.

## 3. Contribución al juego

*Este es un informe de ejemplo sin llamada a la API.* El jugador muestra un perfil dinámico en la primera salida y la transición, aportando verticalidad con el balón controlado.

## 4. Evaluación global

**Nota: 6,5 / 10** — **Solo en esta secuencia**, muestra buenas bases técnicas e iniciativa.`,
      en: `## 1. Strengths

- **Body orientation and press resistance** : when receiving in his own half (at 0:05–0:08), he opens his body to evade the first pressing defender and drive into open space.
- **Ball carrying in transition** : once past the initial pressure (at 0:09–0:13), he accelerates with the ball to advance the team toward the halfway line.
- **Availability and reading of the game** : he offers interior support off the ball (at 0:15–0:18) before releasing a diagonal forward pass to an open teammate.

## 2. Weaknesses

- **Observed weakness — Risk in deep areas** (at 0:07) : keeping possession centrally near his own box risks a dangerous turnover against tighter coordinated pressing.
- **Not observable in this video — Low-block defending and aerial duels** : defensive positioning without the ball and aerial play are **not observable in this video**.

## 3. Contribution to play

*This is a sample report displayed without an API call.* The player shows an active, progressive profile in first buildup and transition, bringing verticality on the ball.

## 4. Overall evaluation

**Rating: 6.5 / 10** — **Based on this sequence only**, he displays encouraging technical composure and initiative.`,
      ar: `## 1. نقاط القوة

- **استلام موجّه وخروج من الضغط** : عند استلام الكرة في منطقته (في 0:05–0:08)، يوجّه جسده بشكل سليم لتجاوز الخط الأول من الضغط والتقدّم نحو المساحة الفارغة.
- **قيادة الكرة في التحول الهجومي** : بعد تجاوز الضغط الأول (في 0:09–0:13)، يتسرع بالكرة لإخراج فريقه نحو خط المنتصف.
- **قراءة اللعب وإيجاد الحلول** : يتحرك للدعم الداخلي بدون كرة (في 0:15–0:18) ثم يمرّر كرة قطرية نحو زميل متاح.

## 2. نقاط الضعف

- **نقطة ضعف ملاحظة — مخاطرة قرب منطقة الجزاء** (في 0:07) : الاحتفاظ بالكرة في العمق قرب منطقته يعرّض الفريق لفقدان خطير أمام ضغط منظم.
- **غير قابل للملاحظة في هذا الفيديو — الصلابة الدفاعية والكرات الهوائية** : التمركز في الكتلة الدفاعية المنخفضة والصراعات الهوائية **غير قابلة للملاحظة في هذا الفيديو**.

## 3. المساهمة في اللعب

*هذا مثال تجريبي معروض بدون استدعاء واجهة API.* يُظهر اللاعب شخصية هجومية ديناميكية في بناء اللعب الأول والتحول الهجومي مع رغبة واضحة في التقدّم العمودي.

## 4. التقييم العام

**التقييم: 6.5 / 10** — **بناءً على هذه اللقطة فقط**، يقدّم اللاعب أساسيات فنية ومبادرة إيجابية.`
    };

    const SAMPLE_REPORT = `## 1. Points forts

- **Prise de balle orientée et sortie de pressing** : à la réception dans son camp (à 0:05–0:08), le joueur ajuste son orientation corporelle pour effacer le premier rideau adverse et progresser dans l'espace libre.
- **Conduite de balle en transition** : une fois la pression initiale éliminée (à 0:09–0:13), il accélère balle au pied pour faire remonter le bloc équipe vers la ligne médiane.
- **Disponibilité et lecture du jeu** : il se démarque en soutien intérieur (à 0:15–0:18) puis déclenche une passe diagonale vers l'avant en direction d'un partenaire démarqué.

## 2. Points faibles

- **Faiblesse observée — Prise de risque en zone basse** (à 0:07) : conserver le ballon dans l'axe proche de sa propre surface expose à une récupération adverse dangereuse face à un pressing plus dense.
- **Non observable sur cette vidéo — Solidité défensive sur attaque placée et jeu aérien** : le positionnement sans ballon en bloc bas et les duels aériens sont **non observables sur cette vidéo**.
- **Non observable sur cette vidéo — Continuité athlétique** : la répétition des efforts et la régularité de concentration sur l'ensemble d'un match restent **non observables sur cette vidéo**.

## 3. Contribution au jeu

*Ceci est un rapport d'exemple affiché sans appel API.* Le joueur présente un profil dynamique et entreprenant dans la première relance et la transition, avec une volonté claire d'apporter de la verticalité balle au pied. Son implication collective apparaît positive sur les phases illustrées, mais l'échantillon vidéo court impose de confirmer sa discipline tactique et son rendement défensif sur un match complet.

## 4. Évaluation globale

**Note : 6,5 / 10** — **Sur cette séquence uniquement**, le joueur montre des bases techniques et de prise d'initiative intéressantes, mais la note demeure prudente en raison de l'absence de phases défensives complètes à observer.`;

    const INLINE_MAX_BYTES = 15 * 1024 * 1024; // 15 MB

    const state = {
      videoFile: null,
      videoUrl: null,
      currentMarkdown: '',
      currentPlayer: '',
      currentPosition: '',
      activeTab: 'rendered',
      isAnalyzing: false,
      history: [],
      actions: [],
      lastSpokenActionIdx: -1,
      isReadingAll: false,
      prevVideoMuted: false,
      audioMode: 'none', // 'none' | 'report' | 'action' | 'desc_video'
      descLastActionIdx: -1,
      descIsSpeaking: false,
      descPendingActionIdx: -1,
      descSpokenSet: new Set(),
      mainSpokenSet: new Set(),
      isSampleReport: false,
      isTranslating: false,
      liveAudioCtx: null,
      liveAudioSource: null,
      ttsCache: {},
      isExportingVideo: false,
      exportCancelRequested: false
    };

    const el = {
      toggleApiPanel: document.getElementById('toggleApiPanel'),
      apiPanel: document.getElementById('apiPanel'),
      apiStatusDot: document.getElementById('apiStatusDot'),
      apiKeyInput: document.getElementById('apiKeyInput'),
      toggleKeyVisibility: document.getElementById('toggleKeyVisibility'),
      modelSelect: document.getElementById('modelSelect'),
      customModelInput: document.getElementById('customModelInput'),
      ttsModelInput: document.getElementById('ttsModelInput'),
      ttsVoiceSelect: document.getElementById('ttsVoiceSelect'),
      includeTtsInExport: document.getElementById('includeTtsInExport'),
      rememberKey: document.getElementById('rememberKey'),
      dropZone: document.getElementById('dropZone'),
      videoInput: document.getElementById('videoInput'),
      clearVideoBtn: document.getElementById('clearVideoBtn'),
      videoPreviewWrap: document.getElementById('videoPreviewWrap'),
      videoPreview: document.getElementById('videoPreview'),
      videoFileName: document.getElementById('videoFileName'),
      videoMeta: document.getElementById('videoMeta'),
      transferModeText: document.getElementById('transferModeText'),
      playerName: document.getElementById('playerName'),
      languageSelect: document.getElementById('languageSelect'),
      syncOffsetSlider: document.getElementById('syncOffsetSlider'),
      syncOffsetValue: document.getElementById('syncOffsetValue'),
      descOffsetBadge: document.getElementById('descOffsetBadge'),
      playerPositionSelect: document.getElementById('playerPositionSelect'),
      customPositionWrap: document.getElementById('customPositionWrap'),
      customPosition: document.getElementById('customPosition'),
      togglePromptBtn: document.getElementById('togglePromptBtn'),
      promptChevron: document.getElementById('promptChevron'),
      promptEditorWrap: document.getElementById('promptEditorWrap'),
      promptTextarea: document.getElementById('promptTextarea'),
      copyPromptBtn: document.getElementById('copyPromptBtn'),
      resetPromptBtn: document.getElementById('resetPromptBtn'),
      analyzeBtn: document.getElementById('analyzeBtn'),
      analyzeIcon: document.getElementById('analyzeIcon'),
      analyzeSpinner: document.getElementById('analyzeSpinner'),
      analyzeBtnText: document.getElementById('analyzeBtnText'),
      demoReportBtn: document.getElementById('demoReportBtn'),
      statusBox: document.getElementById('statusBox'),
      reportTitle: document.getElementById('reportTitle'),
      reportSubtitle: document.getElementById('reportSubtitle'),
      viewSwitch: document.getElementById('viewSwitch'),
      tabRendered: document.getElementById('tabRendered'),
      tabMarkdown: document.getElementById('tabMarkdown'),
      copyReportBtn: document.getElementById('copyReportBtn'),
      downloadMdBtn: document.getElementById('downloadMdBtn'),
      printBtn: document.getElementById('printBtn'),
      emptyState: document.getElementById('emptyState'),
      renderedReportWrap: document.getElementById('renderedReportWrap'),
      rawMarkdownWrap: document.getElementById('rawMarkdownWrap'),
      rawMarkdownTextarea: document.getElementById('rawMarkdownTextarea'),
      historyCard: document.getElementById('historyCard'),
      historyList: document.getElementById('historyList'),
      clearHistoryBtn: document.getElementById('clearHistoryBtn'),
      audioBar: document.getElementById('audioBar'),
      openDescVideoBtn: document.getElementById('openDescVideoBtn'),
      descVideoModal: document.getElementById('descVideoModal'),
      descModalTitle: document.getElementById('descModalTitle'),
      closeDescModalBtn: document.getElementById('closeDescModalBtn'),
      descVideoPlayer: document.getElementById('descVideoPlayer'),
      descModalBadge: document.getElementById('descModalBadge'),
      descModalCaption: document.getElementById('descModalCaption'),
      descPlaySequenceBtn: document.getElementById('descPlaySequenceBtn'),
      descStopBtn: document.getElementById('descStopBtn'),
      descMuteOriginal: document.getElementById('descMuteOriginal'),
      descExportBtn: document.getElementById('descExportBtn'),
      descActionChips: document.getElementById('descActionChips'),
      playAllAudioBtn: document.getElementById('playAllAudioBtn'),
      playAllAudioIcon: document.getElementById('playAllAudioIcon'),
      playAllAudioText: document.getElementById('playAllAudioText'),
      stopAudioBtn: document.getElementById('stopAudioBtn'),
      syncVideoAudio: document.getElementById('syncVideoAudio'),
      muteVideoDuringSpeech: document.getElementById('muteVideoDuringSpeech'),
      showLiveCaptions: document.getElementById('showLiveCaptions'),
      liveCaptionOverlay: document.getElementById('liveCaptionOverlay'),
      voiceSelect: document.getElementById('voiceSelect'),
      voiceEngineBadge: document.getElementById('voiceEngineBadge'),
      rateSlider: document.getElementById('rateSlider'),
      rateValue: document.getElementById('rateValue'),
      exportSrtBtn: document.getElementById('exportSrtBtn'),
      exportVideoBtn: document.getElementById('exportVideoBtn'),
      exportProgressWrap: document.getElementById('exportProgressWrap'),
      exportProgressText: document.getElementById('exportProgressText'),
      exportProgressBar: document.getElementById('exportProgressBar'),
      cancelExportBtn: document.getElementById('cancelExportBtn'),
      toast: document.getElementById('toast')
    };

    let toastTimer = null;
    function showToast(message) {
      el.toast.textContent = message;
      el.toast.classList.add('show');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.toast.classList.remove('show'), 2600);
    }

    function safeStorageGet(key) {
      try { return localStorage.getItem(key) || ''; } catch { return ''; }
    }

    function safeStorageSet(key, val) {
      try { localStorage.setItem(key, val); } catch { /* ignore */ }
    }

    function safeStorageRemove(key) {
      try { localStorage.removeItem(key); } catch { /* ignore */ }
    }

    function copyText(text, successMsg) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => {
          showToast(successMsg);
        }).catch(() => fallbackCopy(text, successMsg));
      } else {
        fallbackCopy(text, successMsg);
      }
    }

    function fallbackCopy(text, successMsg) {
      const ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        showToast(successMsg);
      } catch {
        showToast('Impossible de copier automatiquement.');
      }
      document.body.removeChild(ta);
    }

    function updateApiDot() {
      const hasKey = el.apiKeyInput.value.trim().length > 10;
      el.apiStatusDot.className = hasKey
        ? 'w-2 h-2 rounded-full bg-emerald-400'
        : 'w-2 h-2 rounded-full bg-amber-400';
    }

    function getSelectedPosition() {
      const val = el.playerPositionSelect.value;
      if (val === 'autre') {
        return el.customPosition.value.trim() || 'poste non précisé';
      }
      return val;
    }

    function getLangMeta() {
      return LANG_CONFIG[el.languageSelect.value] || LANG_CONFIG.fr;
    }

    function applyDirectionForLang() {
      const dir = getLangMeta().dir;
      el.renderedReportWrap.setAttribute('dir', dir);
      el.rawMarkdownTextarea.setAttribute('dir', dir);
      el.liveCaptionOverlay.setAttribute('dir', dir);
      el.descModalCaption.setAttribute('dir', dir);
    }

    function buildPrompt() {
      const joueur = el.playerName.value.trim() || 'Joueur non précisé';
      const poste = getSelectedPosition();
      const langMeta = getLangMeta();
      const base = el.promptTextarea.value
        .replace(/\{JOUEUR\}/g, joueur)
        .replace(/\{POSTE\}/g, poste);
      return base + langMeta.promptRule;
    }

    function formatBytes(bytes) {
      if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} Ko`;
      return `${(bytes / (1024 * 1024)).toFixed(1)} Mo`;
    }

    function formatDuration(sec) {
      if (!isFinite(sec)) return '';
      const m = Math.floor(sec / 60);
      const s = Math.floor(sec % 60).toString().padStart(2, '0');
      return `${m}:${s}`;
    }

    function setStatus(type, message) {
      if (!message) {
        el.statusBox.classList.add('hidden');
        return;
      }
      const styles = {
        info: 'bg-sky-500/10 border-sky-500/30 text-sky-200',
        success: 'bg-emerald-500/10 border-emerald-500/30 text-emerald-200',
        error: 'bg-rose-500/10 border-rose-500/35 text-rose-200'
      };
      el.statusBox.className = `rounded-xl px-4 py-3 text-xs border ${styles[type] || styles.info}`;
      el.statusBox.textContent = message;
    }

    function setAnalyzing(flag, label) {
      state.isAnalyzing = flag;
      el.analyzeBtn.disabled = flag;
      el.analyzeIcon.classList.toggle('hidden', flag);
      el.analyzeSpinner.classList.toggle('hidden', !flag);
      el.analyzeBtnText.textContent = label || (flag ? 'Analyse en cours...' : 'Analyser la vidéo avec Gemini');
    }

    function handleVideoFile(file) {
      if (!file) return;
      if (!file.type.startsWith('video/')) {
        setStatus('error', 'Veuillez sélectionner un fichier vidéo valide (MP4, MOV, WebM, etc.).');
        return;
      }
      if (state.videoUrl) {
        URL.revokeObjectURL(state.videoUrl);
      }
      state.videoFile = file;
      state.videoUrl = URL.createObjectURL(file);

      el.videoPreview.src = state.videoUrl;
      el.videoFileName.textContent = file.name;
      el.videoMeta.textContent = `${formatBytes(file.size)}`;
      el.videoPreview.onloadedmetadata = () => {
        const d = formatDuration(el.videoPreview.duration);
        el.videoMeta.textContent = d ? `${formatBytes(file.size)} • ${d}` : formatBytes(file.size);
      };

      el.transferModeText.textContent = file.size <= INLINE_MAX_BYTES
        ? 'Mode : envoi direct (inline base64)'
        : 'Mode : envoi via Gemini Files API (vidéo > 15 Mo)';

      el.dropZone.classList.add('hidden');
      el.videoPreviewWrap.classList.remove('hidden');
      el.clearVideoBtn.classList.remove('hidden');
      setStatus('', '');
    }

    function clearVideo() {
      if (state.videoUrl) URL.revokeObjectURL(state.videoUrl);
      state.videoFile = null;
      state.videoUrl = null;
      el.videoInput.value = '';
      el.videoPreview.removeAttribute('src');
      el.videoPreview.load();
      el.dropZone.classList.remove('hidden');
      el.videoPreviewWrap.classList.add('hidden');
      el.clearVideoBtn.classList.add('hidden');
    }

    function escapeHtml(str) {
      return str
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function inlineFormat(text) {
      let out = escapeHtml(text);
      // Score badge e.g. 6,5 / 10 or 7/10
      out = out.replace(/(\b(?:[0-9]|10)(?:[.,]\d+)?\s*\/\s*10\b)/g, '<span class="score-badge">$1</span>');
      // Timestamps like 0:04 or 0:05–0:08
      out = out.replace(/([0-9٠-٩]{1,2}:[0-9٠-٩]{2}(?:\s*[–-]\s*[0-9٠-٩]{1,2}:[0-9٠-٩]{2})?)/g, '<span class="ts-badge clickable-ts" data-ts="$1" title="Aller à ce moment dans la vidéo">$1</span>');
      // Bold
      out = out.replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>');
      // Italic
      out = out.replace(/\*(.+?)\*/g, '<em>$1</em>');
      return out;
    }

    function renderMarkdown(md) {
      const lines = (md || '').replace(/\r\n/g, '\n').split('\n');
      let html = '';
      let inList = false;

      const closeList = () => {
        if (inList) { html += '</ul>'; inList = false; }
      };

      for (const raw of lines) {
        const line = raw.trim();
        if (!line) {
          closeList();
          continue;
        }
        if (/^[-*_]{3,}$/.test(line)) {
          closeList();
          continue;
        }
        const hMatch = line.match(/^(#{1,3})\s+(.+)$/);
        if (hMatch) {
          closeList();
          const lvl = hMatch[1].length;
          html += `<h${lvl === 1 ? 2 : lvl}>${inlineFormat(hMatch[2])}</h${lvl === 1 ? 2 : lvl}>`;
          continue;
        }
        const liMatch = line.match(/^[-*•]\s+(.+)$/);
        if (liMatch) {
          if (!inList) { html += '<ul>'; inList = true; }
          html += `<li>${inlineFormat(liMatch[1])}</li>`;
          continue;
        }
        closeList();
        html += `<p>${inlineFormat(line)}</p>`;
      }
      closeList();
      return html;
    }

    function normalizeDigits(str) {
      const arDigits = '٠١٢٣٤٥٦٧٨٩';
      return String(str || '').replace(/[٠-٩]/g, (d) => String(arDigits.indexOf(d)));
    }

    function parseTimestampSeconds(ts) {
      const norm = normalizeDigits(ts);
      const m = norm.match(/(\d{1,2}):(\d{2})/);
      if (!m) return null;
      return parseInt(m[1], 10) * 60 + parseInt(m[2], 10);
    }

    function stripMarkdownForSpeech(text) {
      return String(text || '')
        .replace(/\*\*/g, '')
        .replace(/\*/g, '')
        .replace(/#/g, '')
        .replace(/🔊|■|▶/g, '')
        .replace(/\s+/g, ' ')
        .trim();
    }

    function cleanTextForAudioOnly(text) {
      return stripMarkdownForSpeech(text)
        // Remove parenthesized timestamps like (à 0:04), (à 0:05–0:08), (en 0:04), (at 0:04), (في ٠:٠٤–٠:٠٨)
        .replace(/\(\s*(?:à|a|en|at|de|du|vers|entre|في|من|عند)?\s*[0-9٠-٩]{1,2}:[0-9٠-٩]{2}(?:\s*(?:[–-]|à|to|إلى|و)\s*[0-9٠-٩]{1,2}:[0-9٠-٩]{2})?\s*\)/gi, '')
        // Remove standalone timestamps like "à 0:04" or "0:05–0:08" or "0:04"
        .replace(/(?:\b(?:à|en|at|vers|في|عند)\s+)?[0-9٠-٩]{1,2}:[0-9٠-٩]{2}(?:\s*(?:[–-]|à|to|إلى)\s*[0-9٠-٩]{1,2}:[0-9٠-٩]{2})?/gi, '')
        // Clean leftover empty parentheses or awkward punctuation spacing
        .replace(/\(\s*\)/g, '')
        .replace(/\s+([,.;:!?،])/g, '$1')
        .replace(/\s{2,}/g, ' ')
        .trim();
    }

    function hasNativeVoiceForLang(code) {
      if (!('speechSynthesis' in window)) return false;
      const voices = window.speechSynthesis.getVoices();
      return voices.some((v) => {
        const l = (v.lang || '').toLowerCase();
        const n = (v.name || '').toLowerCase();
        return l.startsWith(code) || (code === 'ar' && /arab|hamed|zariyah|salma|shakir|tarik|laila|majed/.test(n));
      });
    }

    function updateVoiceEngineBadge() {
      const code = el.languageSelect.value || 'fr';
      if (code === 'ar') {
        const hasAr = hasNativeVoiceForLang('ar');
        const hasKey = el.apiKeyInput.value.trim().length > 10;
        el.voiceEngineBadge.classList.remove('hidden');
        if (hasAr) {
          el.voiceEngineBadge.className = 'text-[10px] px-2 py-0.5 rounded-full bg-emerald-500/15 border border-emerald-500/35 text-emerald-200 whitespace-nowrap';
          el.voiceEngineBadge.textContent = 'Voix AR native';
        } else if (hasKey) {
          el.voiceEngineBadge.className = 'text-[10px] px-2 py-0.5 rounded-full bg-sky-500/15 border border-sky-500/35 text-sky-200 whitespace-nowrap';
          el.voiceEngineBadge.textContent = 'AR via Gemini TTS';
        } else {
          el.voiceEngineBadge.className = 'text-[10px] px-2 py-0.5 rounded-full bg-amber-500/15 border border-amber-500/35 text-amber-200 whitespace-nowrap';
          el.voiceEngineBadge.textContent = 'AR : clé API requise';
        }
      } else {
        el.voiceEngineBadge.classList.add('hidden');
      }
    }

    function populateVoices() {
      if (!('speechSynthesis' in window)) {
        el.voiceSelect.innerHTML = '<option value="">Audio non supporté</option>';
        updateVoiceEngineBadge();
        return;
      }
      const voices = window.speechSynthesis.getVoices();
      const code = el.languageSelect.value || 'fr';
      const matchedVoices = voices.filter((v) => (v.lang || '').toLowerCase().startsWith(code));
      el.voiceSelect.innerHTML = '';

      if (code === 'ar' && !matchedVoices.length) {
        const opt = document.createElement('option');
        opt.value = '__gemini_tts__';
        opt.textContent = 'Gemini TTS (العربية)';
        el.voiceSelect.appendChild(opt);
      } else {
        const list = matchedVoices.length ? matchedVoices : voices;
        if (!list.length) {
          el.voiceSelect.innerHTML = '<option value="">Voix par défaut</option>';
        } else {
          list.forEach((v) => {
            const opt = document.createElement('option');
            opt.value = v.name;
            opt.textContent = `${v.name} (${v.lang})`;
            el.voiceSelect.appendChild(opt);
          });
        }
        if (code === 'ar' && el.apiKeyInput.value.trim().length > 10) {
          const opt = document.createElement('option');
          opt.value = '__gemini_tts__';
          opt.textContent = 'Gemini TTS (العربية - naturel)';
          el.voiceSelect.appendChild(opt);
        }
      }
      updateVoiceEngineBadge();
    }

    function stopLiveTtsBuffer() {
      if (state.liveAudioSource) {
        try { state.liveAudioSource.stop(); } catch { /* ignore */ }
        state.liveAudioSource = null;
      }
    }

    function tryBrowserSpeechFallback(text, langCode, { onStart, onEnd } = {}) {
      if (!('speechSynthesis' in window)) {
        if (onEnd) onEnd();
        return;
      }
      window.speechSynthesis.cancel();
      const voices = window.speechSynthesis.getVoices();
      const prefix = langCode.slice(0, 2).toLowerCase();
      const match = voices.find((v) => (v.lang || '').toLowerCase().startsWith(prefix))
        || (prefix === 'ar' ? voices.find((v) => /arab|hamed|zariyah|salma|shakir|tarik|laila|majed/i.test(v.name || '')) : null);

      // CRITICAL: Never send Arabic text to a French/English voice (it skips Arabic letters and only pronounces "1", "2"!)
      if (prefix === 'ar' && !match) {
        if (onEnd) onEnd();
        return;
      }

      setTimeout(() => {
        const utter = new SpeechSynthesisUtterance(cleanTextForAudioOnly(text));
        utter.lang = match ? match.lang : langCode;
        if (match) utter.voice = match;
        utter.rate = parseFloat(el.rateSlider.value) || 1.0;
        utter.onstart = () => { if (onStart) onStart(); };
        utter.onend = () => { if (onEnd) onEnd(); };
        utter.onerror = () => { if (onEnd) onEnd(); };
        window.speechSynthesis.speak(utter);
      }, 60);
    }

    async function speakViaGeminiTtsFallback(text, { onStart, onEnd } = {}) {
      const apiKey = el.apiKeyInput.value.trim();
      const langMeta = getLangMeta();
      const clean = cleanTextForAudioOnly(text);
      if (!apiKey) {
        if (hasNativeVoiceForLang('ar')) {
          tryBrowserSpeechFallback(clean, langMeta.speechLang, { onStart, onEnd });
        } else {
          setStatus('error', 'Voix arabe : aucune voix arabe installée sur votre navigateur. Ajoutez votre clé API Gemini (dans Configuration API) pour entendre la vraie voix arabe au lieu de la voix française.');
          if (onEnd) onEnd();
        }
        return false;
      }
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) throw new Error('AudioContext indisponible');
        if (!state.liveAudioCtx) state.liveAudioCtx = new AudioCtx();
        if (state.liveAudioCtx.state === 'suspended') await state.liveAudioCtx.resume();

        const userTtsModel = el.ttsModelInput.value.trim() || 'gemini-2.5-flash-preview-tts';
        const candidateModels = [...new Set([userTtsModel, 'gemini-2.5-flash-preview-tts', 'gemini-3.5-flash-lite'])];
        const voiceName = el.ttsVoiceSelect.value || 'Charon';
        const cacheKey = `${el.languageSelect.value}|${userTtsModel}|${voiceName}|${clean}`;

        let buffer = state.ttsCache[cacheKey];
        if (!buffer) {
          let lastErr = null;
          for (const modelTry of candidateModels) {
            try {
              const ttsPrompt = clean;
              buffer = await fetchGeminiTtsAudioBuffer(state.liveAudioCtx, ttsPrompt, apiKey, modelTry, voiceName);
              state.ttsCache[cacheKey] = buffer;
              break;
            } catch (e) {
              lastErr = e;
            }
          }
          if (!buffer) throw (lastErr || new Error('Modèle TTS indisponible'));
        }

        stopLiveTtsBuffer();
        const node = state.liveAudioCtx.createBufferSource();
        node.buffer = buffer;
        node.playbackRate.value = parseFloat(el.rateSlider.value) || 1.0;
        node.connect(state.liveAudioCtx.destination);
        state.liveAudioSource = node;

        if (onStart) onStart();
        node.onended = () => {
          state.liveAudioSource = null;
          if (onEnd) onEnd();
        };
        node.start(0);
        return true;
      } catch (err) {
        if (el.languageSelect.value === 'ar' && !hasNativeVoiceForLang('ar')) {
          setStatus('error', `Voix arabe : aucune voix locale installée et Gemini TTS a échoué (${err.message}). Vérifiez le nom du modèle TTS dans Configuration API.`);
        } else {
          showToast(`Gemini TTS indisponible (${err.message}) — bascule sur la voix du navigateur.`);
        }
        tryBrowserSpeechFallback(clean, langMeta.speechLang, { onStart, onEnd });
        return false;
      }
    }

    function showLiveCaption(text) {
      if (!el.showLiveCaptions.checked || !text) {
        el.liveCaptionOverlay.classList.add('hidden');
        return;
      }
      el.liveCaptionOverlay.textContent = stripMarkdownForSpeech(text);
      el.liveCaptionOverlay.classList.remove('hidden');
    }

    function hideLiveCaption() {
      el.liveCaptionOverlay.classList.add('hidden');
    }

    function restoreVideoMuteAfterSpeech() {
      if (el.muteVideoDuringSpeech.checked) {
        el.videoPreview.muted = state.prevVideoMuted;
      }
    }

    function stopSpeech() {
      state.isReadingAll = false;
      state.audioMode = 'none';
      if ('speechSynthesis' in window) {
        window.speechSynthesis.cancel();
      }
      stopLiveTtsBuffer();
      hideLiveCaption();
      restoreVideoMuteAfterSpeech();
      el.stopAudioBtn.classList.add('hidden');
      el.playAllAudioText.textContent = 'Lire rapport';
      el.renderedReportWrap.querySelectorAll('li.speaking').forEach((li) => li.classList.remove('speaking'));
      el.renderedReportWrap.querySelectorAll('.action-audio-btn.active').forEach((b) => {
        b.classList.remove('active');
        b.textContent = '🔊';
      });
    }

    function speakText(text, { onStart, onEnd } = {}) {
      const langMeta = getLangMeta();
      const code = el.languageSelect.value || 'fr';
      const selectedName = el.voiceSelect.value;
      const useGeminiFallback = selectedName === '__gemini_tts__' || (code === 'ar' && !hasNativeVoiceForLang('ar'));

      if (useGeminiFallback) {
        stopLiveTtsBuffer();
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();
        speakViaGeminiTtsFallback(text, {
          onStart: () => {
            if (el.muteVideoDuringSpeech.checked) {
              state.prevVideoMuted = el.videoPreview.muted;
              el.videoPreview.muted = true;
            }
            showLiveCaption(text);
            if (onStart) onStart();
          },
          onEnd: () => {
            if (!state.isReadingAll) {
              hideLiveCaption();
              restoreVideoMuteAfterSpeech();
            }
            if (onEnd) onEnd();
          }
        });
        return;
      }

      if (!('speechSynthesis' in window)) {
        showToast('La synthèse vocale n’est pas supportée par ce navigateur.');
        return;
      }
      stopLiveTtsBuffer();
      window.speechSynthesis.cancel();
      setTimeout(() => {
        const utter = new SpeechSynthesisUtterance(cleanTextForAudioOnly(text));
        utter.lang = langMeta.speechLang;
        utter.rate = parseFloat(el.rateSlider.value) || 1.0;
        const match = window.speechSynthesis.getVoices().find((v) => v.name === selectedName);
        if (match) utter.voice = match;
        utter.onstart = () => {
          if (el.muteVideoDuringSpeech.checked) {
            state.prevVideoMuted = el.videoPreview.muted;
            el.videoPreview.muted = true;
          }
          showLiveCaption(text);
          if (onStart) onStart();
        };
        utter.onend = () => {
          if (!state.isReadingAll) {
            hideLiveCaption();
            restoreVideoMuteAfterSpeech();
          }
          if (onEnd) onEnd();
        };
        utter.onerror = () => {
          if (!state.isReadingAll) {
            hideLiveCaption();
            restoreVideoMuteAfterSpeech();
          }
          if (onEnd) onEnd();
        };
        window.speechSynthesis.speak(utter);
      }, 60);
    }

    function seekVideoTo(seconds, autoPlay = false) {
      if (seconds === null || !state.videoUrl) return;
      try {
        el.videoPreview.currentTime = Math.max(0, seconds);
        if (autoPlay) el.videoPreview.play().catch(() => {});
      } catch { /* ignore */ }
    }

    function enhanceReportWithAudio() {
      state.actions = [];
      state.lastSpokenActionIdx = -1;
      state.mainSpokenSet.clear();

      const items = el.renderedReportWrap.querySelectorAll('li');
      items.forEach((li, idx) => {
        const rawText = li.textContent.trim();
        const tsEl = li.querySelector('.ts-badge');
        const rawMatch = normalizeDigits(rawText).match(/(\d{1,2}:\d{2})/);
        const tsText = tsEl ? tsEl.getAttribute('data-ts') : (rawMatch ? rawMatch[1] : null);
        const startSec = tsText ? parseTimestampSeconds(tsText) : null;

        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'action-audio-btn no-print';
        btn.title = startSec !== null ? `Écouter cette action (${tsText})` : 'Écouter ce point';
        btn.textContent = '🔊';

        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          if (btn.classList.contains('active')) {
            stopSpeech();
            return;
          }
          stopSpeech();
          if (startSec !== null) seekVideoTo(startSec, true);
          el.stopAudioBtn.classList.remove('hidden');
          const actionPrefix = startSec !== null
            ? `${getLangMeta().actionLabel} ${getTimedActions().findIndex((x) => x.text === stripMarkdownForSpeech(rawText)) + 1 || 1}. `
            : '';
          speakText(actionPrefix + cleanTextForAudioOnly(rawText), {
            onStart: () => {
              li.classList.add('speaking');
              btn.classList.add('active');
              btn.textContent = '■';
            },
            onEnd: () => {
              li.classList.remove('speaking');
              btn.classList.remove('active');
              btn.textContent = '🔊';
              if (!state.isReadingAll) el.stopAudioBtn.classList.add('hidden');
            }
          });
        });

        li.appendChild(btn);
        state.actions.push({ li, btn, text: rawText, startSec });
      });

      el.renderedReportWrap.querySelectorAll('.clickable-ts').forEach((badge) => {
        badge.addEventListener('click', () => {
          const sec = parseTimestampSeconds(badge.getAttribute('data-ts'));
          if (sec !== null) {
            if (state.videoUrl) {
              seekVideoTo(sec, true);
            } else {
              showToast('Importez la vidéo pour sauter directement à ' + badge.getAttribute('data-ts'));
            }
          }
        });
      });

      el.audioBar.classList.toggle('hidden', state.actions.length === 0);
    }

    function readAllActionsSequentially(index = 0) {
      if (!state.isReadingAll || index >= state.actions.length) {
        stopSpeech();
        return;
      }
      const action = state.actions[index];
      el.renderedReportWrap.querySelectorAll('li.speaking').forEach((li) => li.classList.remove('speaking'));
      el.renderedReportWrap.querySelectorAll('.action-audio-btn.active').forEach((b) => {
        b.classList.remove('active');
        b.textContent = '🔊';
      });

      action.li.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      if (el.syncVideoAudio.checked && action.startSec !== null) {
        seekVideoTo(action.startSec, false);
      }
      speakText(action.text, {
        onStart: () => {
          action.li.classList.add('speaking');
          action.btn.classList.add('active');
          action.btn.textContent = '■';
        },
        onEnd: () => {
          action.li.classList.remove('speaking');
          action.btn.classList.remove('active');
          action.btn.textContent = '🔊';
          if (state.isReadingAll) readAllActionsSequentially(index + 1);
        }
      });
    }

    function formatSrtTime(sec) {
      const s = Math.max(0, sec);
      const hrs = Math.floor(s / 3600).toString().padStart(2, '0');
      const mins = Math.floor((s % 3600) / 60).toString().padStart(2, '0');
      const secs = Math.floor(s % 60).toString().padStart(2, '0');
      const ms = Math.floor((s - Math.floor(s)) * 1000).toString().padStart(3, '0');
      return `${hrs}:${mins}:${secs},${ms}`;
    }

    function getTimedActions() {
      const offset = parseFloat(el.syncOffsetSlider.value) || 0;
      return state.actions
        .filter((a) => a.startSec !== null)
        .sort((a, b) => a.startSec - b.startSec)
        .map((a, idx, arr) => {
          const startSec = Math.max(0, a.startSec + offset);
          const nextStart = arr[idx + 1] ? Math.max(0, arr[idx + 1].startSec + offset) : null;
          const endSec = nextStart !== null
            ? Math.min(startSec + 7.0, Math.max(startSec + 1.8, nextStart - 0.18))
            : startSec + 7.0;
          return {
            index: idx + 1,
            startSec,
            endSec,
            text: stripMarkdownForSpeech(a.text)
          };
        });
    }

    function downloadSrt() {
      const timed = getTimedActions();
      if (!timed.length) {
        showToast('Aucune action horodatée trouvée dans ce rapport.');
        return;
      }
      const srt = timed.map((item) =>
        `${item.index}\n${formatSrtTime(item.startSec)} --> ${formatSrtTime(item.endSec)}\n${item.text}\n`
      ).join('\n');
      const slug = (state.currentPlayer || 'joueur').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/(^-|-$)/g, '');
      const blob = new Blob([srt], { type: 'text/plain;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `commentaires-${slug || 'joueur'}.srt`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Sous-titres .srt téléchargés !');
    }

    function wrapCanvasText(ctx, text, maxWidth) {
      const words = text.split(/\s+/);
      const lines = [];
      let current = '';
      for (const word of words) {
        const test = current ? `${current} ${word}` : word;
        if (ctx.measureText(test).width > maxWidth && current) {
          lines.push(current);
          current = word;
        } else {
          current = test;
        }
      }
      if (current) lines.push(current);
      return lines;
    }

    function base64ToUint8Array(base64) {
      const bin = atob(base64);
      const bytes = new Uint8Array(bin.length);
      for (let i = 0; i < bin.length; i += 1) {
        bytes[i] = bin.charCodeAt(i);
      }
      return bytes;
    }

    function pcm16ToAudioBuffer(audioCtx, pcmBytes, sampleRate = 24000) {
      const sampleCount = Math.floor(pcmBytes.byteLength / 2);
      const view = new DataView(pcmBytes.buffer, pcmBytes.byteOffset, sampleCount * 2);
      const buffer = audioCtx.createBuffer(1, sampleCount, sampleRate);
      const channel = buffer.getChannelData(0);
      for (let i = 0; i < sampleCount; i += 1) {
        channel[i] = view.getInt16(i * 2, true) / 32768;
      }
      return buffer;
    }

    async function fetchGeminiTtsAudioBuffer(audioCtx, text, apiKey, ttsModel, voiceName) {
      const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(ttsModel)}:generateContent?key=${encodeURIComponent(apiKey)}`;
      const res = await fetch(endpoint, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          contents: [{ parts: [{ text }] }],
          generationConfig: {
            responseModalities: ['AUDIO'],
            speechConfig: {
              voiceConfig: {
                prebuiltVoiceConfig: { voiceName }
              }
            }
          }
        })
      });
      const json = await res.json();
      if (!res.ok) {
        throw new Error(json?.error?.message || `Erreur TTS (${res.status})`);
      }
      const part = (json?.candidates?.[0]?.content?.parts || []).find((p) => p.inlineData && p.inlineData.data);
      if (!part) {
        throw new Error('Réponse TTS vide : aucun flux audio retourné.');
      }
      const mime = part.inlineData.mimeType || 'audio/L16;rate=24000';
      const rateMatch = mime.match(/rate=(\d+)/i);
      const sampleRate = rateMatch ? parseInt(rateMatch[1], 10) : 24000;
      const rawBytes = base64ToUint8Array(part.inlineData.data);

      if (mime.toLowerCase().includes('pcm') || mime.toLowerCase().includes('l16')) {
        return pcm16ToAudioBuffer(audioCtx, rawBytes, sampleRate);
      }
      return audioCtx.decodeAudioData(rawBytes.buffer.slice(rawBytes.byteOffset, rawBytes.byteOffset + rawBytes.byteLength));
    }

    async function exportStandaloneVideo() {
      if (state.isExportingVideo) return;
      if (!state.videoUrl) {
        setStatus('error', 'Importez d’abord une vidéo pour exporter la séquence commentée.');
        return;
      }
      const timed = getTimedActions();
      if (!timed.length) {
        showToast('Aucune action horodatée détectée dans le rapport.');
        return;
      }
      if (typeof MediaRecorder === 'undefined') {
        setStatus('error', 'Votre navigateur ne supporte pas MediaRecorder pour exporter la vidéo.');
        return;
      }

      stopSpeech();
      state.isExportingVideo = true;
      state.exportCancelRequested = false;
      el.exportVideoBtn.disabled = true;
      el.exportProgressWrap.classList.remove('hidden');
      el.exportProgressBar.style.width = '0%';
      el.exportProgressText.textContent = 'Chargement de la vidéo pour export...';

      const srcVideo = document.createElement('video');
      srcVideo.src = state.videoUrl;
      srcVideo.muted = false;
      srcVideo.playsInline = true;
      srcVideo.preload = 'auto';

      let audioCtx = null;
      try {
        await new Promise((resolve, reject) => {
          srcVideo.onloadedmetadata = resolve;
          srcVideo.onerror = () => reject(new Error('Impossible de lire la vidéo pour export.'));
        });

        const width = srcVideo.videoWidth || 1280;
        const height = srcVideo.videoHeight || 720;
        const duration = srcVideo.duration || 10;

        const canvas = document.createElement('canvas');
        canvas.width = width;
        canvas.height = height;
        const ctx = canvas.getContext('2d');

        const canvasStream = canvas.captureStream(30);
        const AudioCtx = window.AudioContext || window.webkitAudioContext;

        let scheduledTts = [];
        let origGain = null;

        if (AudioCtx) {
          audioCtx = new AudioCtx();
          if (audioCtx.state === 'suspended') {
            await audioCtx.resume();
          }
          const dest = audioCtx.createMediaStreamDestination();

          // Optional Gemini TTS voice-over generated directly for every timed action
          const apiKey = el.apiKeyInput.value.trim();
          const wantTts = el.includeTtsInExport.checked && apiKey.length > 0;
          if (wantTts) {
            const ttsModel = el.ttsModelInput.value.trim() || 'gemini-2.5-flash-preview-tts';
            const voiceName = el.ttsVoiceSelect.value || 'Charon';
            for (let i = 0; i < timed.length; i += 1) {
              if (state.exportCancelRequested) break;
              const act = timed[i];
              el.exportProgressText.textContent = `Génération de la voix off Gemini (${i + 1}/${timed.length})...`;
              el.exportProgressBar.style.width = `${Math.round(((i + 0.5) / timed.length) * 28)}%`;
              try {
                const spokenText = `${getLangMeta().actionLabel} ${act.index}. ${cleanTextForAudioOnly(act.text)}`;
                const buf = await fetchGeminiTtsAudioBuffer(audioCtx, spokenText, apiKey, ttsModel, voiceName);
                scheduledTts.push({ startSec: act.startSec, buffer: buf });
              } catch (ttsErr) {
                setStatus('error', `Voix off Gemini indisponible sur l'action ${act.index} (${ttsErr.message}). Export poursuivi avec les bandeaux.`);
                break;
              }
            }
          } else if (el.includeTtsInExport.checked && !apiKey) {
            showToast('Ajoutez une clé API Gemini pour incruster la voix off.');
          }

          // Mix ducked original video audio into the same destination
          try {
            const mediaSource = audioCtx.createMediaElementSource(srcVideo);
            origGain = audioCtx.createGain();
            origGain.gain.value = scheduledTts.length > 0 ? 0.14 : 1.0;
            mediaSource.connect(origGain);
            origGain.connect(dest);
          } catch { /* fallback if media element source is blocked */ }

          // Store dest for scheduling TTS right when playback begins
          window.__scoutExportDest = dest;
          dest.stream.getAudioTracks().forEach((track) => canvasStream.addTrack(track));
        }

        const mimeCandidates = [
          'video/webm;codecs=vp9,opus',
          'video/webm;codecs=vp8,opus',
          'video/webm'
        ];
        const mimeType = mimeCandidates.find((m) => MediaRecorder.isTypeSupported(m)) || '';
        const recorder = new MediaRecorder(canvasStream, mimeType ? { mimeType } : undefined);
        const chunks = [];

        recorder.ondataavailable = (ev) => {
          if (ev.data && ev.data.size > 0) chunks.push(ev.data);
        };

        const exportDone = new Promise((resolve) => {
          recorder.onstop = resolve;
        });

        const playerLabel = (state.currentPlayer || 'Joueur').toUpperCase();
        const posteLabel = (state.currentPosition || '').toUpperCase();
        const fontSize = Math.max(15, Math.round(height * 0.036));
        const padX = Math.round(width * 0.04);
        let rafId = null;

        const drawFrame = () => {
          if (state.exportCancelRequested) {
            srcVideo.pause();
            if (recorder.state !== 'inactive') recorder.stop();
            return;
          }

          ctx.drawImage(srcVideo, 0, 0, width, height);

          // Top-left scouting badge
          ctx.save();
          const badgeText = posteLabel ? `${playerLabel} • ${posteLabel}` : playerLabel;
          ctx.font = `700 ${Math.max(12, Math.round(height * 0.028))}px Inter, sans-serif`;
          const bw = ctx.measureText(badgeText).width + 32;
          const bh = Math.max(28, Math.round(height * 0.062));
          ctx.fillStyle = 'rgba(11, 17, 23, 0.78)';
          ctx.fillRect(20, 18, bw, bh);
          ctx.fillStyle = '#10b981';
          ctx.fillRect(20, 18, 5, bh);
          ctx.fillStyle = '#eef3f7';
          ctx.textBaseline = 'middle';
          ctx.fillText(badgeText, 34, 18 + bh / 2);
          ctx.restore();

          // Lower-third subtitle banner synced with action timestamp
          const t = srcVideo.currentTime;
          const active = timed.find((a) => t >= a.startSec && t <= a.endSec);
          if (active) {
            ctx.save();
            ctx.font = `600 ${fontSize}px Inter, sans-serif`;
            const maxTextW = width - padX * 2 - 28;
            const lines = wrapCanvasText(ctx, `Action ${active.index} — ${active.text}`, maxTextW).slice(0, 3);
            const lineH = Math.round(fontSize * 1.32);
            const boxH = lines.length * lineH + 22;
            const boxY = height - boxH - Math.round(height * 0.045);

            ctx.fillStyle = 'rgba(9, 15, 20, 0.82)';
            ctx.fillRect(padX, boxY, width - padX * 2, boxH);
            ctx.fillStyle = '#10b981';
            ctx.fillRect(padX, boxY, 5, boxH);

            ctx.fillStyle = '#ffffff';
            ctx.textBaseline = 'top';
            lines.forEach((ln, i) => {
              ctx.fillText(ln, padX + 16, boxY + 11 + i * lineH);
            });
            ctx.restore();
          }

          const pct = Math.min(100, Math.round((t / duration) * 100));
          el.exportProgressBar.style.width = `${pct}%`;
          el.exportProgressText.textContent = `Génération de la vidéo commentée... ${pct}%`;

          if (!srcVideo.ended && !srcVideo.paused) {
            rafId = requestAnimationFrame(drawFrame);
          }
        };

        recorder.start(250);
        srcVideo.currentTime = 0;
        await srcVideo.play();
        if (audioCtx && window.__scoutExportDest && scheduledTts.length > 0) {
          const baseTime = audioCtx.currentTime;
          scheduledTts.forEach(({ startSec, buffer }) => {
            const node = audioCtx.createBufferSource();
            node.buffer = buffer;
            const ttsGain = audioCtx.createGain();
            ttsGain.gain.value = 1.25;
            node.connect(ttsGain);
            ttsGain.connect(window.__scoutExportDest);
            node.start(baseTime + Math.max(0, startSec));
          });
        }
        drawFrame();

        await new Promise((resolve) => {
          srcVideo.onended = resolve;
          const checkCancel = setInterval(() => {
            if (state.exportCancelRequested || srcVideo.ended) {
              clearInterval(checkCancel);
              resolve();
            }
          }, 200);
        });

        if (rafId) cancelAnimationFrame(rafId);
        if (recorder.state !== 'inactive') recorder.stop();
        await exportDone;

        if (state.exportCancelRequested) {
          showToast('Export vidéo annulé.');
        } else {
          const blob = new Blob(chunks, { type: mimeType || 'video/webm' });
          const url = URL.createObjectURL(blob);
          const slug = (state.currentPlayer || 'joueur').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/(^-|-$)/g, '');
          const a = document.createElement('a');
          a.href = url;
          a.download = `scout-${slug || 'joueur'}-commentee.webm`;
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
          URL.revokeObjectURL(url);
          el.exportProgressBar.style.width = '100%';
          el.exportProgressText.textContent = 'Vidéo commentée téléchargée !';
          showToast('Vidéo commentée (.webm) exportée !');
        }
      } catch (err) {
        setStatus('error', err?.message || 'Erreur lors de la génération de la vidéo commentée.');
      } finally {
        state.isExportingVideo = false;
        state.exportCancelRequested = false;
        el.exportVideoBtn.disabled = false;
        srcVideo.pause();
        srcVideo.removeAttribute('src');
        if (audioCtx) {
          audioCtx.close().catch(() => {});
        }
        window.__scoutExportDest = null;
        setTimeout(() => {
          if (!state.isExportingVideo) el.exportProgressWrap.classList.add('hidden');
        }, 2500);
      }
    }

    function displayReport(md, joueur, poste, metaLabel) {
      state.currentMarkdown = md;
      state.currentPlayer = joueur;
      state.currentPosition = poste;

      el.reportTitle.textContent = `${getLangMeta().reportTitleLabel} — ${joueur}`;
      applyDirectionForLang();
      el.reportSubtitle.textContent = `${poste}${metaLabel ? ' • ' + metaLabel : ''}`;

      stopSpeech();
      el.renderedReportWrap.innerHTML = renderMarkdown(md);
      enhanceReportWithAudio();
      el.rawMarkdownTextarea.value = md;

      el.emptyState.classList.add('hidden');
      el.viewSwitch.classList.remove('hidden');
      el.copyReportBtn.disabled = false;
      el.downloadMdBtn.disabled = false;
      el.printBtn.disabled = false;
      switchTab(state.activeTab);
    }

    function switchTab(tab) {
      state.activeTab = tab;
      const isRendered = tab === 'rendered';
      el.renderedReportWrap.classList.toggle('hidden', !isRendered);
      el.rawMarkdownWrap.classList.toggle('hidden', isRendered);
      el.tabRendered.className = isRendered
        ? 'px-2.5 py-1 rounded-md text-xs font-medium bg-[#1a2834] text-white'
        : 'px-2.5 py-1 rounded-md text-xs font-medium text-[#93a4b3] hover:text-white';
      el.tabMarkdown.className = !isRendered
        ? 'px-2.5 py-1 rounded-md text-xs font-medium bg-[#1a2834] text-white'
        : 'px-2.5 py-1 rounded-md text-xs font-medium text-[#93a4b3] hover:text-white';
    }

    function addToHistory(entry) {
      state.history.unshift(entry);
      renderHistory();
    }

    function renderHistory() {
      if (state.history.length === 0) {
        el.historyCard.classList.add('hidden');
        return;
      }
      el.historyCard.classList.remove('hidden');
      el.historyList.innerHTML = '';
      state.history.forEach((item, idx) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'w-full text-left flex items-center justify-between gap-2 px-3 py-2.5 rounded-lg bg-[#0e171f] border border-[#1d2c39] hover:border-emerald-500/40 transition-colors';
        btn.innerHTML = `
          <div class="min-w-0">
            <div class="text-sm font-semibold text-white truncate">${escapeHtml(item.joueur)}</div>
            <div class="text-xs text-[#8ea1b0] truncate">${escapeHtml(item.poste)} • ${escapeHtml(item.time)}</div>
          </div>
          <span class="text-[11px] px-2 py-0.5 rounded bg-[#16222d] text-emerald-300 shrink-0">Ouvrir</span>
        `;
        btn.addEventListener('click', () => {
          displayReport(item.markdown, item.joueur, item.poste, item.meta);
        });
        el.historyList.appendChild(btn);
      });
    }

    function fileToBase64(file) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => {
          const result = String(reader.result || '');
          const idx = result.indexOf(',');
          resolve(idx >= 0 ? result.slice(idx + 1) : result);
        };
        reader.onerror = () => reject(new Error('Impossible de lire le fichier vidéo.'));
        reader.readAsDataURL(file);
      });
    }

    async function uploadViaFilesApi(file, apiKey) {
      setStatus('info', 'Préparation de l’envoi de la vidéo vers Gemini Files API...');
      const startRes = await fetch(`https://generativelanguage.googleapis.com/upload/v1beta/files?key=${encodeURIComponent(apiKey)}`, {
        method: 'POST',
        headers: {
          'X-Goog-Upload-Protocol': 'resumable',
          'X-Goog-Upload-Command': 'start',
          'X-Goog-Upload-Header-Content-Length': String(file.size),
          'X-Goog-Upload-Header-Content-Type': file.type || 'video/mp4',
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({ file: { display_name: file.name } })
      });

      if (!startRes.ok) {
        const errText = await startRes.text();
        throw new Error(`Erreur lors de l'initialisation de l'upload (${startRes.status}) : ${errText}`);
      }

      const uploadUrl = startRes.headers.get('X-Goog-Upload-URL') || startRes.headers.get('x-goog-upload-url');
      if (!uploadUrl) {
        throw new Error('URL d’upload Files API non retournée par le serveur.');
      }

      setStatus('info', `Envoi de la vidéo (${formatBytes(file.size)}) en cours...`);
      const uploadRes = await fetch(uploadUrl, {
        method: 'POST',
        headers: {
          'Content-Length': String(file.size),
          'X-Goog-Upload-Offset': '0',
          'X-Goog-Upload-Command': 'upload, finalize'
        },
        body: file
      });

      if (!uploadRes.ok) {
        const errText = await uploadRes.text();
        throw new Error(`Erreur pendant l'envoi de la vidéo (${uploadRes.status}) : ${errText}`);
      }

      const uploadedJson = await uploadRes.json();
      let fileInfo = uploadedJson.file || uploadedJson;
      let attempts = 0;

      while (fileInfo.state === 'PROCESSING' && attempts < 45) {
        attempts += 1;
        setStatus('info', `Traitement vidéo par Gemini... (${attempts * 2}s)`);
        await new Promise((r) => setTimeout(r, 2000));
        const pollRes = await fetch(`https://generativelanguage.googleapis.com/v1beta/${fileInfo.name}?key=${encodeURIComponent(apiKey)}`);
        if (!pollRes.ok) throw new Error('Erreur lors de la vérification du statut du fichier vidéo.');
        fileInfo = await pollRes.json();
      }

      if (fileInfo.state && fileInfo.state !== 'ACTIVE') {
        throw new Error(`Le fichier vidéo n'est pas prêt (statut : ${fileInfo.state}).`);
      }

      return {
        fileUri: fileInfo.uri,
        mimeType: fileInfo.mimeType || file.type || 'video/mp4'
      };
    }

    async function runAnalysis() {
      if (state.isAnalyzing) return;

      const apiKey = el.apiKeyInput.value.trim();
      if (!apiKey) {
        el.apiPanel.classList.remove('hidden');
        el.apiKeyInput.focus();
        setStatus('error', 'Veuillez renseigner votre clé API Gemini dans « Configuration API ».');
        return;
      }

      if (!state.videoFile) {
        setStatus('error', 'Veuillez d’abord télécharger une vidéo à analyser.');
        return;
      }

      const joueur = el.playerName.value.trim() || 'Joueur';
      const poste = getSelectedPosition();
      const model = el.modelSelect.value === 'custom' ? (el.customModelInput.value.trim() || 'gemini-3.5-flash-lite') : el.modelSelect.value;
      const prompt = buildPrompt();

      setAnalyzing(true, 'Préparation...');
      try {
        let videoPart;
        if (state.videoFile.size <= INLINE_MAX_BYTES) {
          setStatus('info', 'Encodage de la vidéo pour analyse directe...');
          const b64 = await fileToBase64(state.videoFile);
          videoPart = {
            inline_data: {
              mime_type: state.videoFile.type || 'video/mp4',
              data: b64
            }
          };
        } else {
          const uploaded = await uploadViaFilesApi(state.videoFile, apiKey);
          videoPart = {
            file_data: {
              mime_type: uploaded.mimeType,
              file_uri: uploaded.fileUri
            }
          };
        }

        setAnalyzing(true, 'Analyse tactique en cours...');
        setStatus('info', `Analyse de la séquence avec ${model}...`);

        const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(model)}:generateContent?key=${encodeURIComponent(apiKey)}`;
        const response = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [{
              role: 'user',
              parts: [
                videoPart,
                { text: prompt }
              ]
            }],
            generationConfig: {
              temperature: 0.3
            }
          })
        });

        const data = await response.json();
        if (!response.ok) {
          const msg = data?.error?.message || `Erreur API (${response.status})`;
          throw new Error(msg);
        }

        const text = (data?.candidates?.[0]?.content?.parts || [])
          .map((p) => p.text || '')
          .join('\n')
          .trim();

        if (!text) {
          throw new Error('La réponse de Gemini ne contient aucun texte. Vérifiez la vidéo ou réessayez.');
        }

        const nowLabel = new Date().toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' });
        const meta = `${model} • ${state.videoFile.name}`;
        state.isSampleReport = false;
        displayReport(text, joueur, poste, meta);
        addToHistory({ joueur, poste, time: nowLabel, meta, markdown: text });
        setStatus('success', `Rapport généré pour ${joueur} (${nowLabel}).`);
        showToast('Analyse terminée !');
      } catch (err) {
        setStatus('error', err?.message || 'Une erreur inattendue est survenue pendant l’analyse.');
      } finally {
        setAnalyzing(false, 'Analyser la vidéo avec Gemini');
      }
    }

    // Event bindings
    el.toggleApiPanel.addEventListener('click', () => {
      el.apiPanel.classList.toggle('hidden');
    });

    el.modelSelect.addEventListener('change', () => {
      el.customModelInput.classList.toggle('hidden', el.modelSelect.value !== 'custom');
    });

    el.toggleKeyVisibility.addEventListener('click', () => {
      const isPwd = el.apiKeyInput.type === 'password';
      el.apiKeyInput.type = isPwd ? 'text' : 'password';
      el.toggleKeyVisibility.textContent = isPwd ? 'Masquer' : 'Afficher';
    });

    el.apiKeyInput.addEventListener('input', () => {
      updateApiDot();
      if (el.rememberKey.checked) {
        safeStorageSet('scout_gemini_api_key', el.apiKeyInput.value.trim());
      }
    });

    el.rememberKey.addEventListener('change', () => {
      if (el.rememberKey.checked) {
        safeStorageSet('scout_gemini_api_key', el.apiKeyInput.value.trim());
      } else {
        safeStorageRemove('scout_gemini_api_key');
      }
    });

    el.videoInput.addEventListener('change', (e) => {
      const file = e.target.files && e.target.files[0];
      if (file) handleVideoFile(file);
    });

    ['dragenter', 'dragover'].forEach((evt) => {
      el.dropZone.addEventListener(evt, (e) => {
        e.preventDefault();
        el.dropZone.classList.add('dragover');
      });
    });

    ['dragleave', 'drop'].forEach((evt) => {
      el.dropZone.addEventListener(evt, (e) => {
        e.preventDefault();
        el.dropZone.classList.remove('dragover');
      });
    });

    el.dropZone.addEventListener('drop', (e) => {
      const file = e.dataTransfer?.files?.[0];
      if (file) handleVideoFile(file);
    });

    el.clearVideoBtn.addEventListener('click', clearVideo);

    el.playerPositionSelect.addEventListener('change', () => {
      el.customPositionWrap.classList.toggle('hidden', el.playerPositionSelect.value !== 'autre');
    });

    el.togglePromptBtn.addEventListener('click', () => {
      const isHidden = el.promptEditorWrap.classList.toggle('hidden');
      el.promptChevron.style.transform = isHidden ? '' : 'rotate(180deg)';
    });

    el.copyPromptBtn.addEventListener('click', () => {
      copyText(buildPrompt(), 'Prompt copié !');
    });

    el.resetPromptBtn.addEventListener('click', () => {
      el.promptTextarea.value = DEFAULT_PROMPT;
      showToast('Prompt réinitialisé.');
    });

    el.analyzeBtn.addEventListener('click', runAnalysis);

    el.demoReportBtn.addEventListener('click', () => {
      const joueur = el.playerName.value.trim() || 'Joueur exemple';
      const poste = getSelectedPosition();
      const langKey = el.languageSelect.value || 'fr';
      state.isSampleReport = true;
      displayReport(SAMPLE_REPORTS[langKey] || SAMPLE_REPORT, joueur, poste, `Exemple (${getLangMeta().name})`);
      showToast('Exemple de rapport affiché.');
    });

    el.tabRendered.addEventListener('click', () => switchTab('rendered'));
    el.tabMarkdown.addEventListener('click', () => switchTab('markdown'));

    el.copyReportBtn.addEventListener('click', () => {
      if (state.currentMarkdown) copyText(state.currentMarkdown, 'Rapport Markdown copié !');
    });

    el.downloadMdBtn.addEventListener('click', () => {
      if (!state.currentMarkdown) return;
      const slug = (state.currentPlayer || 'joueur').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/(^-|-$)/g, '');
      const blob = new Blob([state.currentMarkdown], { type: 'text/markdown;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `rapport-scout-${slug || 'joueur'}.md`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('Fichier .md téléchargé !');
    });

    el.printBtn.addEventListener('click', () => window.print());

    el.clearHistoryBtn.addEventListener('click', () => {
      state.history = [];
      renderHistory();
      showToast('Historique vidé.');
    });

    el.playAllAudioBtn.addEventListener('click', () => {
      if (state.isReadingAll) {
        stopSpeech();
        return;
      }
      if (!state.actions.length) return;
      stopSpeech();
      el.videoPreview.pause();
      state.isReadingAll = true;
      state.audioMode = 'report';
      el.stopAudioBtn.classList.remove('hidden');
      el.playAllAudioText.textContent = 'Lecture...';
      readAllActionsSequentially(0);
    });

    el.stopAudioBtn.addEventListener('click', stopSpeech);
    el.exportSrtBtn.addEventListener('click', downloadSrt);
    el.exportVideoBtn.addEventListener('click', exportStandaloneVideo);
    el.cancelExportBtn.addEventListener('click', () => {
      state.exportCancelRequested = true;
    });

    el.rateSlider.addEventListener('input', () => {
      el.rateValue.textContent = `${parseFloat(el.rateSlider.value).toFixed(2).replace(/0$/, '')}x`;
    });

    el.showLiveCaptions.addEventListener('change', () => {
      if (!el.showLiveCaptions.checked) hideLiveCaption();
    });

    el.videoPreview.addEventListener('timeupdate', () => {
      const isMainSpeaking = Boolean(el.renderedReportWrap.querySelector('li.speaking'));
      if (el.showLiveCaptions.checked && state.actions.length && !state.isReadingAll && !isMainSpeaking) {
        const curT = el.videoPreview.currentTime;
        const timedNow = getTimedActions().find((a) => curT >= a.startSec && curT <= a.endSec);
        if (timedNow) {
          const lm = getLangMeta();
          showLiveCaption(`${lm.actionLabel} ${timedNow.index} — ${timedNow.text}`);
        } else {
          hideLiveCaption();
        }
      }
      if (!el.syncVideoAudio.checked || state.isReadingAll || state.audioMode !== 'none' || (window.speechSynthesis && window.speechSynthesis.speaking) || !state.actions.length) return;
      const t = el.videoPreview.currentTime;
      const matchIdx = state.actions.findIndex(
        (a) => a.startSec !== null && t >= a.startSec && t < a.startSec + 1.4
      );
      if (matchIdx !== -1 && !state.mainSpokenSet.has(matchIdx) && matchIdx !== state.lastSpokenActionIdx) {
        state.lastSpokenActionIdx = matchIdx;
        state.mainSpokenSet.add(matchIdx);
        const action = state.actions[matchIdx];
        el.renderedReportWrap.querySelectorAll('li.speaking').forEach((li) => li.classList.remove('speaking'));
        action.li.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        el.stopAudioBtn.classList.remove('hidden');
        speakText(action.text, {
          onStart: () => {
            action.li.classList.add('speaking');
            action.btn.classList.add('active');
            action.btn.textContent = '■';
          },
          onEnd: () => {
            action.li.classList.remove('speaking');
            action.btn.classList.remove('active');
            action.btn.textContent = '🔊';
            if (!state.isReadingAll) el.stopAudioBtn.classList.add('hidden');
          }
        });
      }
    });

    function renderDescActionChips() {
      const timed = getTimedActions();
      el.descActionChips.innerHTML = '';
      if (!timed.length) {
        el.descActionChips.innerHTML = '<span class="text-xs text-[#8ea1b0]">Aucune action horodatée dans ce rapport.</span>';
        return;
      }
      timed.forEach((act) => {
        const chip = document.createElement('button');
        chip.type = 'button';
        chip.className = 'px-3 py-1.5 rounded-lg text-xs font-medium bg-[#14202b] border border-[#263949] text-[#d6e1ea] hover:border-emerald-500/60 hover:text-emerald-200 transition-colors';
        const mm = Math.floor(act.startSec / 60);
        const ss = Math.floor(act.startSec % 60).toString().padStart(2, '0');
        chip.textContent = `${getLangMeta().actionLabel} ${act.index} • ${mm}:${ss}`;
        chip.addEventListener('click', () => {
          stopDescVideoPlayback();
          state.audioMode = 'desc_video';
          el.descVideoPlayer.muted = el.descMuteOriginal.checked;
          el.descVideoPlayer.currentTime = act.startSec;
          el.descStopBtn.classList.remove('hidden');
          el.descVideoPlayer.play().catch(() => {});
          const timedList = getTimedActions();
          const curIdx = timedList.findIndex((x) => x.index === act.index);
          const safeIdx = curIdx >= 0 ? curIdx : 0;
          state.descSpokenSet.delete(safeIdx);
          speakDescAction(act, safeIdx);
        });
        el.descActionChips.appendChild(chip);
      });
    }

    function speakDescAction(act, idx) {
      const langMeta = getLangMeta();
      state.descLastActionIdx = idx;
      state.descSpokenSet.add(idx);
      state.descPendingActionIdx = -1;
      el.descModalCaption.setAttribute('dir', langMeta.dir);
      el.descModalCaption.textContent = `${langMeta.actionLabel} ${act.index} — ${act.text}`;
      el.descModalCaption.classList.remove('hidden');
      el.descActionChips.querySelectorAll('button').forEach((chip, cIdx) => {
        const isCurrent = cIdx === idx;
        chip.className = isCurrent
          ? 'px-3 py-1.5 rounded-lg text-xs font-semibold bg-emerald-500/20 border border-emerald-400 text-emerald-200 transition-colors'
          : 'px-3 py-1.5 rounded-lg text-xs font-medium bg-[#14202b] border border-[#263949] text-[#d6e1ea] hover:border-emerald-500/60 hover:text-emerald-200 transition-colors';
      });

      state.descIsSpeaking = true;
      const finish = () => {
        state.descIsSpeaking = false;
        if (state.audioMode !== 'desc_video' || el.descVideoModal.classList.contains('hidden')) return;
        // 350ms natural breathing pause before starting the queued next action or resuming video
        setTimeout(() => {
          if (state.audioMode !== 'desc_video' || el.descVideoModal.classList.contains('hidden') || state.descIsSpeaking) return;
          if (state.descPendingActionIdx !== -1) {
            const nextIdx = state.descPendingActionIdx;
            const timed = getTimedActions();
            const nextAct = timed[nextIdx];
            state.descPendingActionIdx = -1;
            if (nextAct) {
              el.descVideoPlayer.currentTime = nextAct.startSec;
              el.descVideoPlayer.play().catch(() => {});
              speakDescAction(nextAct, nextIdx);
              return;
            }
          }
          if (el.descVideoPlayer.paused && !el.descVideoPlayer.ended) {
            el.descVideoPlayer.play().catch(() => {});
          } else if (el.descVideoPlayer.ended) {
            el.descStopBtn.classList.add('hidden');
          }
        }, 350);
      };

      const code = el.languageSelect.value || 'fr';
      const selectedName = el.voiceSelect.value;
      const cleanActText = cleanTextForAudioOnly(act.text);
      const spokenLine = `${langMeta.actionLabel} ${act.index}. ${cleanActText}`;
      const useGemini = selectedName === '__gemini_tts__' || (code === 'ar' && !hasNativeVoiceForLang('ar'));

      if (useGemini) {
        if ('speechSynthesis' in window) window.speechSynthesis.cancel();
        speakViaGeminiTtsFallback(spokenLine, { onEnd: finish });
        return;
      }

      if (!('speechSynthesis' in window)) {
        finish();
        return;
      }
      stopLiveTtsBuffer();
      window.speechSynthesis.cancel();
      setTimeout(() => {
        const utter = new SpeechSynthesisUtterance(spokenLine);
        utter.lang = langMeta.speechLang;
        utter.rate = parseFloat(el.rateSlider.value) || 1.0;
        const match = window.speechSynthesis.getVoices().find((v) => v.name === selectedName);
        if (match) utter.voice = match;
        utter.onend = finish;
        utter.onerror = finish;
        window.speechSynthesis.speak(utter);
      }, 60);
    }

    function stopDescVideoPlayback() {
      state.descIsSpeaking = false;
      state.descPendingActionIdx = -1;
      if ('speechSynthesis' in window) window.speechSynthesis.cancel();
      stopLiveTtsBuffer();
      el.descVideoPlayer.pause();
      el.descStopBtn.classList.add('hidden');
      state.descLastActionIdx = -1;
      state.descSpokenSet.clear();
      state.audioMode = 'none';
    }

    function openDescVideoModal() {
      if (!state.videoUrl) {
        setStatus('error', 'Importez d’abord une vidéo pour ouvrir la description par action.');
        return;
      }
      // Strictly stop the report audio and main player so ZERO audio mixes
      stopSpeech();
      el.videoPreview.pause();
      state.audioMode = 'desc_video';

      el.descModalTitle.textContent = `Vidéo avec description par action — ${state.currentPlayer || 'Joueur'}`;
      el.descModalBadge.textContent = state.currentPosition
        ? `${state.currentPlayer || 'Joueur'} • ${state.currentPosition}`
        : (state.currentPlayer || 'Joueur');
      el.descVideoPlayer.src = state.videoUrl;
      el.descVideoPlayer.muted = el.descMuteOriginal.checked;
      el.descModalCaption.classList.add('hidden');
      el.descStopBtn.classList.add('hidden');
      renderDescActionChips();
      el.descVideoModal.classList.remove('hidden');
    }

    function closeDescVideoModal() {
      stopDescVideoPlayback();
      el.descVideoPlayer.removeAttribute('src');
      el.descVideoPlayer.load();
      el.descVideoModal.classList.add('hidden');
    }

    el.openDescVideoBtn.addEventListener('click', openDescVideoModal);
    el.closeDescModalBtn.addEventListener('click', closeDescVideoModal);
    el.descMuteOriginal.addEventListener('change', () => {
      el.descVideoPlayer.muted = el.descMuteOriginal.checked;
    });
    el.descStopBtn.addEventListener('click', stopDescVideoPlayback);
    el.descExportBtn.addEventListener('click', () => {
      closeDescVideoModal();
      exportStandaloneVideo();
    });

    el.descPlaySequenceBtn.addEventListener('click', () => {
      stopDescVideoPlayback();
      state.audioMode = 'desc_video';
      el.descVideoPlayer.muted = el.descMuteOriginal.checked;
      el.descVideoPlayer.currentTime = 0;
      el.descStopBtn.classList.remove('hidden');
      el.descVideoPlayer.play().catch(() => {});
    });

    el.descVideoPlayer.addEventListener('timeupdate', () => {
      if (el.descVideoModal.classList.contains('hidden')) return;
      const t = el.descVideoPlayer.currentTime;
      const timed = getTimedActions();
      const idx = timed.findIndex((a) => t >= a.startSec && t <= a.endSec);
      if (idx === -1) {
        if (!state.descIsSpeaking && !el.descVideoPlayer.paused) {
          el.descModalCaption.classList.add('hidden');
        }
        return;
      }
      const act = timed[idx];

      if (!el.descVideoPlayer.paused && !state.descSpokenSet.has(idx) && idx !== state.descLastActionIdx) {
        // Strictly block displaying the next action until the current commentary finishes completely
        if (state.descIsSpeaking) {
          state.descPendingActionIdx = idx;
          el.descVideoPlayer.pause();
          try {
            el.descVideoPlayer.currentTime = Math.max(0, act.startSec - 0.12);
          } catch { /* ignore */ }
          return;
        }
        speakDescAction(act, idx);
      } else if (!state.descIsSpeaking && state.descPendingActionIdx === -1) {
        const lm = getLangMeta();
        el.descModalCaption.setAttribute('dir', lm.dir);
        el.descModalCaption.textContent = `${lm.actionLabel} ${act.index} — ${act.text}`;
        el.descModalCaption.classList.remove('hidden');
      }
    });

    el.descVideoPlayer.addEventListener('seeked', () => {
      if (state.descIsSpeaking) return;
      const t = el.descVideoPlayer.currentTime;
      const timed = getTimedActions();
      const idx = timed.findIndex((a) => t >= a.startSec && t <= a.endSec);
      state.descLastActionIdx = idx !== -1 ? idx - 1 : -1;
    });

    async function translateCurrentReportToSelectedLang() {
      if (!state.currentMarkdown || state.isTranslating) return;
      const langMeta = getLangMeta();
      const langKey = el.languageSelect.value || 'fr';

      if (state.isSampleReport && SAMPLE_REPORTS[langKey]) {
        displayReport(SAMPLE_REPORTS[langKey], state.currentPlayer || 'Joueur', state.currentPosition || '', `Exemple (${langMeta.name})`);
        if (!el.descVideoModal.classList.contains('hidden')) renderDescActionChips();
        return;
      }

      const apiKey = el.apiKeyInput.value.trim();
      if (!apiKey) {
        showToast(`Langue : ${langMeta.name}. Ajoutez une clé API pour traduire le rapport affiché.`);
        return;
      }

      const model = el.modelSelect.value === 'custom'
        ? (el.customModelInput.value.trim() || 'gemini-3.5-flash-lite')
        : el.modelSelect.value;

      state.isTranslating = true;
      setStatus('info', `Traduction du rapport en ${langMeta.name}...`);
      try {
        const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(model)}:generateContent?key=${encodeURIComponent(apiKey)}`;
        const res = await fetch(endpoint, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [{
              role: 'user',
              parts: [{
                text: `Traduis fidèlement ce rapport de scouting footballistique en ${langMeta.name}. Conserve EXACTEMENT la structure Markdown en 4 sections, les puces, le gras, les timestamps (ex: 0:04) et la note /10 sans rien inventer.\n\n${state.currentMarkdown}`
              }]
            }],
            generationConfig: { temperature: 0.2 }
          })
        });
        const data = await res.json();
        if (!res.ok) throw new Error(data?.error?.message || `Erreur API (${res.status})`);
        const translated = (data?.candidates?.[0]?.content?.parts || []).map((p) => p.text || '').join('\n').trim();
        if (!translated) throw new Error('Traduction vide.');
        state.isSampleReport = false;
        displayReport(translated, state.currentPlayer || 'Joueur', state.currentPosition || '', `${langMeta.name} • ${model}`);
        if (!el.descVideoModal.classList.contains('hidden')) renderDescActionChips();
        setStatus('success', `Rapport traduit en ${langMeta.name}.`);
        showToast(`Rapport mis en ${langMeta.name} !`);
      } catch (err) {
        setStatus('error', `Impossible de traduire le rapport : ${err.message}`);
      } finally {
        state.isTranslating = false;
      }
    }

    el.languageSelect.addEventListener('change', () => {
      stopSpeech();
      populateVoices();
      applyDirectionForLang();
      if (!el.descVideoModal.classList.contains('hidden')) {
        renderDescActionChips();
      }
      if (state.currentMarkdown) {
        translateCurrentReportToSelectedLang();
      } else {
        showToast(`Langue sélectionnée : ${getLangMeta().name}`);
      }
    });

    el.apiKeyInput.addEventListener('input', () => {
      populateVoices();
    });

    el.syncOffsetSlider.addEventListener('input', () => {
      const v = parseFloat(el.syncOffsetSlider.value) || 0;
      const txt = `${v > 0 ? '+' : ''}${v.toFixed(2).replace(/\.00$/, '.0')}s`;
      el.syncOffsetValue.textContent = txt;
      el.descOffsetBadge.textContent = txt;
      state.descLastActionIdx = -1;
      if (!el.descVideoModal.classList.contains('hidden')) {
        renderDescActionChips();
      }
    });

    // Init
    applyDirectionForLang();
    populateVoices();
    if ('speechSynthesis' in window) {
      window.speechSynthesis.onvoiceschanged = populateVoices;
    }
    el.promptTextarea.value = DEFAULT_PROMPT;
    const savedKey = safeStorageGet('scout_gemini_api_key');
    if (savedKey) {
      el.apiKeyInput.value = savedKey;
      el.rememberKey.checked = true;
    }
    updateApiDot();
  </script>
</body>
</html>
