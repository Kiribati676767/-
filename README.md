<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Вландотская федерация — Релизная демка</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
            box-sizing: border-box;
        }
        body {
            margin: 0;
            min-height: 100vh;
            background: #111714;
            font-family: 'Segoe UI', 'Roboto', system-ui, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 12px;
        }
        .game-container {
            max-width: 580px;
            width: 100%;
            background: #171f1c;
            border-radius: 12px;
            border: 1px solid #6e6548;
            box-shadow: 0 12px 28px black;
            overflow: hidden;
        }
        .titlebar {
            background: #0a100e;
            padding: 12px 16px;
            border-bottom: 2px solid #9e8b55;
            text-align: center;
            position: relative;
        }
        .nation-name {
            font-size: 1.5rem;
            font-weight: 800;
            color: #ede3be;
        }
        .info-btn {
            position: absolute;
            right: 12px;
            top: 50%;
            transform: translateY(-50%);
            background: #b7a05c;
            border: none;
            width: 32px;
            height: 32px;
            border-radius: 32px;
            font-size: 1.2rem;
            font-weight: bold;
            color: #1a2a24;
            cursor: pointer;
        }
        .tabs {
            display: flex;
            background: #0c1411;
            border-bottom: 1px solid #5a4f34;
        }
        .tab-btn {
            flex: 1;
            background: none;
            border: none;
            padding: 10px 0;
            font-size: 0.75rem;
            font-weight: bold;
            color: #b9b286;
            cursor: pointer;
        }
        .tab-btn.active {
            background: #1f2e27;
            color: #f7eaca;
            border-bottom: 2px solid #e2b35c;
        }
        .tab-content {
            display: none;
        }
        .tab-content.active {
            display: block;
        }
        .party-overlay {
            background: #0b1411e6;
            backdrop-filter: blur(8px);
            padding: 20px 16px;
        }
        .party-title {
            text-align: center;
            font-size: 1.2rem;
            font-weight: bold;
            color: #ffecb3;
            margin-bottom: 20px;
        }
        .party-buttons {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }
        .party-btn {
            background: #1e2d26;
            border: 1px solid #b7a05c;
            padding: 16px 14px;
            border-radius: 28px;
            text-align: center;
            font-weight: bold;
            font-size: 1rem;
            color: #f7f0cf;
            cursor: pointer;
        }
        .party-btn:active { transform: scale(0.97); background: #2f4a3e; }
        .party-desc { font-size: 0.7rem; font-weight: normal; color: #b9c4a3; margin-top: 6px; }
        .party-ideology { font-size: 0.65rem; color: #e2c288; margin-top: 4px; }
        .war-map {
            background: #1f2824;
            padding: 16px 12px 8px;
            border-bottom: 1px solid #635c3f;
        }
        .map-svg-container { display: flex; justify-content: center; }
        svg { width: 100%; max-width: 460px; height: auto; }
        .region-label { font-size: 10px; font-weight: bold; fill: #fef2cf; text-shadow: 0 1px 0 #1f2a1c; }
        .region-hover { cursor: pointer; transition: 0.05s; }
        .region-hover:active { opacity: 0.7; }
        .resource-panel {
            background: #0e1815;
            padding: 10px 12px;
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            border-bottom: 1px solid #6e6242;
        }
        .res-item {
            flex: 1;
            background: #1b2e27;
            border-left: 3px solid #dbb259;
            padding: 3px 5px;
            border-radius: 5px;
            text-align: center;
        }
        .res-title { font-size: 0.55rem; text-transform: uppercase; color: #c9c494; }
        .res-number { font-size: 1.2rem; font-weight: 800; color: #f3da8b; line-height: 1; }
        .region-control {
            background: #0f1e19;
            padding: 8px 12px;
            display: flex;
            gap: 12px;
            border-bottom: 1px solid #5f583d;
        }
        .control-card {
            flex: 1;
            background: #1b2b25;
            padding: 5px;
            border-radius: 8px;
            cursor: pointer;
        }
        .control-header { font-weight: bold; display: flex; justify-content: space-between; color: #dde2c1; font-size: 0.75rem; }
        .loyal-bar { background: #2b3528; height: 5px; border-radius: 5px; margin: 4px 0; overflow: hidden; }
        .loyal-fill { background: #e5bc71; height: 100%; }
        .focus-tree, .shop-tree {
            background: #0f1815;
            padding: 10px 12px;
            border-bottom: 1px solid #3a4a3a;
        }
        .focus-title, .shop-title {
            font-size: 0.7rem;
            text-transform: uppercase;
            color: #cfbb79;
            margin-bottom: 8px;
            border-left: 3px solid #b68b40;
            padding-left: 8px;
        }
        .focus-buttons, .shop-buttons {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }
        .focus-btn, .shop-btn {
            background: #25362f;
            border: none;
            padding: 8px 10px;
            text-align: left;
            font-weight: 600;
            color: #f0e7c6;
            font-size: 0.75rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-radius: 40px;
            border-left: 4px solid #ccab60;
            cursor: pointer;
        }
        .cost-tag {
            background: #020a07;
            padding: 2px 8px;
            border-radius: 40px;
            font-size: 0.6rem;
        }
        .party-exclusive {
            border-left: 4px solid #e6bc75;
            background: #2a3f2e;
        }
        .promo-area {
            background: #1a2a24;
            padding: 10px;
            border-radius: 16px;
            margin-top: 10px;
            display: flex;
            gap: 8px;
        }
        .promo-input {
            flex: 2;
            background: #0c1814;
            border: 1px solid #b7a05c;
            padding: 8px;
            border-radius: 40px;
            color: #f7eaca;
            font-size: 0.8rem;
        }
        .promo-btn {
            flex: 1;
            background: #b7a05c;
            border: none;
            padding: 8px;
            border-radius: 40px;
            font-weight: bold;
            color: #1a2a24;
            cursor: pointer;
        }
        .event-feed {
            background: #0a1210;
            padding: 8px;
            font-size: 0.65rem;
            color: #dadfbd;
            max-height: 80px;
            overflow-y: auto;
            font-family: monospace;
            border-top: 1px solid #5e553a;
        }
        .reset-button {
            background: #1c261f;
            border: 1px solid #8e7d50;
            color: #f7eaca;
            text-align: center;
            padding: 8px;
            font-size: 0.7rem;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
        }
        .hidden { display: none; }
        .warning { color: #f3bc6e; }
        .nationalist-bar {
            background: #4a1a1a;
            margin: 5px 10px;
            padding: 6px;
            border-radius: 12px;
            text-align: center;
            font-size: 0.7rem;
            color: #ffaa88;
            border: 1px solid #c44;
        }
        .event-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.9);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }
        .event-card {
            background: #1e2a25;
            max-width: 500px;
            width: 90%;
            border-radius: 24px;
            border: 2px solid #e2b35c;
            padding: 20px;
        }
        .event-title { font-size: 1.2rem; font-weight: bold; color: #ffecb3; text-align: center; margin-bottom: 12px; }
        .event-desc { color: #d4e0c0; font-size: 0.85rem; text-align: center; margin-bottom: 20px; }
        .event-choices { display: flex; flex-direction: column; gap: 8px; }
        .event-choice {
            background: #2f4a3e;
            border: none;
            padding: 10px;
            border-radius: 40px;
            color: #f7eaca;
            font-weight: bold;
            cursor: pointer;
            font-size: 0.8rem;
        }
        .event-close { background: #5a3a2a; text-align: center; }
        .info-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.85);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1001;
        }
        .info-card {
            background: #1e2a25;
            max-width: 400px;
            width: 90%;
            border-radius: 24px;
            border: 2px solid #e2b35c;
            padding: 20px;
        }
        .info-title { font-size: 1.3rem; font-weight: bold; color: #ffecb3; text-align: center; margin-bottom: 15px; }
        .info-text { color: #d4e0c0; font-size: 0.85rem; margin-bottom: 8px; line-height: 1.4; }
        .info-close { background: #b7a05c; margin-top: 15px; text-align: center; }
        .region-stats {
            background: #1a2a24;
            border-radius: 16px;
            padding: 12px;
            margin: 5px;
        }
        .stat-row {
            display: flex;
            justify-content: space-between;
            padding: 5px 0;
            border-bottom: 1px solid #3a5a4a;
            font-size: 0.8rem;
        }
        .stat-label { color: #c9c494; }
        .stat-value { color: #f3da8b; font-weight: bold; }
    </style>
</head>
<body>
<div class="game-container">
    <div class="titlebar">
        <div class="nation-name">ВЛАНДОТСКАЯ ФЕДЕРАЦИЯ</div>
        <button class="info-btn" id="infoButton">?</button>
    </div>

    <div id="partySelectionScreen">
        <div class="party-overlay">
            <div class="party-title">ВЫБОР ПРАВЯЩЕЙ ПАРТИИ</div>
            <div class="party-buttons">
                <button class="party-btn" id="partyNatureBtn"><div>🌿 СОЮЗ ПРИРОДЫ И НАСЛЕДИЯ</div><div class="party-ideology">▸ Зелёный консерватизм</div><div class="party-desc">Забота об экологии, традиции</div></button>
                <button class="party-btn" id="partyLeftBtn"><div>⚒️ ТРККА</div><div class="party-ideology">▸ Демократический социализм</div><div class="party-desc">Рабочие советы, социализм</div></button>
                <button class="party-btn" id="partyThirdBtn"><div>🔧 ТРЕТИЙ ПУТЬ</div><div class="party-ideology">▸ Социал-демократия</div><div class="party-desc">Корпоративная демократия</div></button>
            </div>
        </div>
    </div>

    <div id="gameInterface" class="hidden">
        <div class="war-map">
            <div class="map-svg-container">
                <svg viewBox="0 0 500 250" id="mainMap">
                    <defs>
                        <linearGradient id="gradVland" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#4f6748"/><stop offset="100%" stop-color="#2d402a"/></linearGradient>
                        <linearGradient id="gradKotl" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#6f7552"/><stop offset="100%" stop-color="#404d32"/></linearGradient>
                        <linearGradient id="gradNationalist" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#8b1a1a"/><stop offset="100%" stop-color="#4a0000"/></linearGradient>
                    </defs>
                    <path id="vlandRegion" class="region-hover" d="M220,30 L340,40 L360,90 L330,140 L250,150 L200,130 L190,80 Z" fill="url(#gradVland)" stroke="#cbb26a" stroke-width="1.8"/>
                    <text x="270" y="90" class="region-label" text-anchor="middle">ВЛАНДОРИЯ</text>
                    <path id="kotlRegion" class="region-hover" d="M60,110 L130,90 L200,110 L190,160 L140,200 L70,190 L40,150 Z" fill="url(#gradKotl)" stroke="#cbb26a" stroke-width="1.8"/>
                    <text x="125" y="145" class="region-label" text-anchor="middle">КОТЛЯНДИЯ</text>
                    <path id="nationalistRegion" class="region-hover nationalist-territory hidden" d="M370,80 L440,70 L460,120 L440,170 L370,175 L345,140 Z" fill="url(#gradNationalist)" stroke="#ff4444" stroke-width="2" stroke-dasharray="4,3"/>
                    <text id="nationalistLabel" class="region-label hidden" x="405" y="128" fill="#ffcc88" text-anchor="middle" font-weight="bold">НАЦИОНАЛИСТЫ</text>
                    <circle cx="230" cy="75" r="4" fill="#e6b422"/>
                </svg>
            </div>
            <div style="text-align: center; font-size: 0.55rem; color:#8b9a78;">▼ клик по региону для информации ▼</div>
        </div>

        <div class="resource-panel">
            <div class="res-item"><div class="res-title">⚙️ ПРОМЫШЛЕННОСТЬ</div><div class="res-number" id="industryVal">0</div></div>
            <div class="res-item"><div class="res-title">🌾 ПРИПАСЫ</div><div class="res-number" id="supplyVal">0</div></div>
            <div class="res-item"><div class="res-title">📜 ПОЛИТВОЛЯ</div><div class="res-number" id="willVal">0</div></div>
            <div class="res-item"><div class="res-title">🏛️ РЕПУТАЦИЯ</div><div class="res-number" id="repVal">0</div></div>
            <div class="res-item"><div class="res-title">💰 БЮДЖЕТ</div><div class="res-number" id="budgetVal">0</div></div>
        </div>

        <div class="region-control">
            <div class="control-card" id="vlandCard"><div class="control-header"><span>ВЛАНДОРИЯ</span><span id="vlandLoyalSpan">0</span><span>%</span></div><div class="loyal-bar"><div class="loyal-fill" id="vlandFill"></div></div></div>
            <div class="control-card" id="kotlCard"><div class="control-header"><span>КОТЛЯНДИЯ</span><span id="kotlLoyalSpan">0</span><span>%</span></div><div class="loyal-bar"><div class="loyal-fill" id="kotlFill"></div></div></div>
        </div>

        <div id="nationalistPanel" class="nationalist-bar hidden">
            🔴 НАЦИОНАЛИСТЫ (красная зона справа) 🔴<br>
            Поддержка движения: <span id="nationalistSupport">0</span>% | Риск переворота: <span id="coupRisk">0</span>%
        </div>

        <div class="tabs">
            <button class="tab-btn active" data-tab="focus">📋 РЕШЕНИЯ</button>
            <button class="tab-btn" data-tab="shop">🛒 МАГАЗИН</button>
        </div>

        <div id="focusTab" class="tab-content active">
            <div class="focus-tree">
                <div class="focus-title">ОБЩИЕ РЕШЕНИЯ</div>
                <div class="focus-buttons">
                    <button class="focus-btn" id="focusIndustry">Индустриализация <span class="cost-tag">-12 припасов, +15 бюджета</span></button>
                    <button class="focus-btn" id="focusAgri">Аграрная реформа <span class="cost-tag">-6 пром., +10 бюджета</span></button>
                    <button class="focus-btn" id="focusBudget">Налоговая реформа <span class="cost-tag">-8 репутации, +25 бюджета</span></button>
                    <button class="focus-btn" id="focusCouncil">Совет федерации <span class="cost-tag">-6 политволи, +3 репутации</span></button>
                </div>
            </div>
            <div class="focus-tree">
                <div class="focus-title">✨ ПАРТИЙНЫЙ КУРС</div>
                <div class="focus-buttons" id="exclusiveFocuses"></div>
            </div>
        </div>

        <div id="shopTab" class="tab-content">
            <div class="shop-tree">
                <div class="shop-title">🛒 МАГАЗИН</div>
                <div class="shop-buttons">
                    <button class="shop-btn" id="buyPoster">📢 Пропаганда <span class="cost-tag">20 бюджета, +10 репутации</span></button>
                    <button class="shop-btn" id="buyInvestments">💼 Инвестиции <span class="cost-tag">50 бюджета, +20 пром.</span></button>
                    <button class="shop-btn" id="buyDictatorship">👑 Диктатура <span class="cost-tag">100 бюджета, +40 политволи, -30 репутации</span></button>
                </div>
                <div class="shop-title">🎁 ПРОМОКОДЫ</div>
                <div class="promo-area">
                    <input type="text" id="promoInput" class="promo-input" placeholder="Введите промокод">
                    <button id="activatePromoBtn" class="promo-btn">Активировать</button>
                </div>
            </div>
        </div>

        <div class="event-feed" id="eventLog"><div class="event-entry">► Игра запущена. Промокод «Бонан» активирует красную зону националистов.</div></div>
        <button class="reset-button" id="resetBtn">♻️ ПЕРЕЗАПУСК</button>
    </div>
</div>

<script>
    let game = { industry: 80, supplies: 70, polWill: 55, reputation: 65, loyalVland: 68, loyalKotl: 68, budget: 100 };
    let currentParty = "";
    let gameInterval = null;
    let nationalistActive = false;
    let nationalistSupport = 0;
    let coupTimer = null;
    
    // Инфраструктура регионов (уровни)
    let infra = {
        vlandRoads: 2,
        vlandFactories: 2,
        vlandEducation: 1,
        kotlRoads: 1,
        kotlIrrigation: 2,
        kotlMedicine: 1
    };
    
    let population = { vland: 1250, kotl: 980 };

    function clamp(v, min, max) { return Math.min(max, Math.max(min, v)); }
    
    function updateUI() {
        document.getElementById('industryVal').innerText = Math.floor(game.industry);
        document.getElementById('supplyVal').innerText = Math.floor(game.supplies);
        document.getElementById('willVal').innerText = Math.floor(game.polWill);
        document.getElementById('repVal').innerText = Math.floor(game.reputation);
        document.getElementById('budgetVal').innerText = Math.floor(game.budget);
        document.getElementById('vlandLoyalSpan').innerText = Math.floor(game.loyalVland);
        document.getElementById('kotlLoyalSpan').innerText = Math.floor(game.loyalKotl);
        document.getElementById('vlandFill').style.width = game.loyalVland + '%';
        document.getElementById('kotlFill').style.width = game.loyalKotl + '%';
    }
    
    function addEvent(msg, isWarning = false) {
        const log = document.getElementById('eventLog');
        const entry = document.createElement('div');
        entry.className = 'event-entry';
        if (isWarning) entry.style.color = '#f3bc6e';
        entry.innerHTML = '► ' + msg;
        log.appendChild(entry);
        log.scrollTop = log.scrollHeight;
        while (log.children.length > 8) log.removeChild(log.firstChild);
    }
    
    function showRegionInfo(region) {
        let title, stats;
        if (region === 'vland') {
            let development = Math.floor((infra.vlandRoads + infra.vlandFactories + infra.vlandEducation) / 3 * 20);
            title = "🏭 ВЛАНДОРИЯ — индустриальный центр";
            stats = `
                <div class="stat-row"><span class="stat-label">🏙️ Население:</span><span class="stat-value"> тыс. чел.</span></div>
                <div class="stat-row"><span class="stat-label">⚙️ Промышленность:</span><span class="stat-value"> ед.</span></div>
                <div class="stat-row"><span class="stat-label">❤️ Лояльность:</span><span class="stat-value">%</span></div>
                <div class="stat-row"><span class="stat-label">🛣️ Дороги (ур.):</span><span class="stat-value">/5</span></div>
                <div class="stat-row"><span class="stat-label">🏭 Заводы (ур.):</span><span class="stat-value">/5</span></div>
                <div class="stat-row"><span class="stat-label">📚 Образование (ур.):</span><span class="stat-value">/5</span></div>
                <div class="stat-row"><span class="stat-label">📈 Уровень развития:</span><span class="stat-value">%</span></div>
                <div class="stat-row"><span class="stat-label">💼 Занятость:</span><span class="stat-value">%</span></div>
            `;
        } else {
            let development = Math.floor((infra.kotlRoads + infra.kotlIrrigation + infra.kotlMedicine) / 3 * 20);
            title = "🌾 КОТЛЯНДИЯ — аграрный юг";
            stats = `
                <div class="stat-row"><span class="stat-label">🏙️ Население:</span><span class="stat-value"> тыс. чел.</span></div>
                <div class="stat-row"><span class="stat-label">🌾 Припасы:</span><span class="stat-value"> ед.</span></div>
                <div class="stat-row"><span class="stat-label">❤️ Лояльность:</span><span class="stat-value">%</span></div>
                <div class="stat-row"><span class="stat-label">🛣️ Дороги (ур.):</span><span class="stat-value">/5</span></div>
                <div class="stat-row"><span class="stat-label">💧 Ирригация (ур.):</span><span class="stat-value">/5</span></div>
                <div class="stat-row"><span class="stat-label">💊 Медицина (ур.):</span><span class="stat-value">/5</span></div>
                <div class="stat-row"><span class="stat-label">📈 Уровень развития:</span><span class="stat-value">%</span></div>
                <div class="stat-row"><span class="stat-label">🌱 Урожайность:</span><span class="stat-value">%</span></div>
            `;
        }
        
        const modal = document.createElement('div');
        modal.className = 'info-modal';
        modal.innerHTML = `
            <div class="info-card">
                <div class="info-title"></div>
                <div class="region-stats">
                    
                </div>
                <button class="event-choice info-close" id="regionInfoClose">Закрыть</button>
            </div>
        `;
        document.body.appendChild(modal);
        document.getElementById('regionInfoClose').addEventListener('click', () => modal.remove());
    }
    
    function updateNationalistUI() {
        document.getElementById('nationalistSupport').innerText = Math.floor(nationalistSupport);
        let risk = Math.min(100, Math.floor(nationalistSupport * 1.2));
        document.getElementById('coupRisk').innerText = risk;
    }
    
    function showGameInfoModal() {
        const modal = document.createElement('div');
        modal.className = 'info-modal';
        modal.innerHTML = `
            <div class="info-card">
                <div class="info-title">💰 О ВАЛЮТЕ</div>
                <div class="info-text">⚙️ Промышленность — нужна для заводов и армии. Растёт от развития Вландории.</div>
                <div class="info-text">🌾 Припасы — еда и ресурсы. Даёт Котляндия.</div>
                <div class="info-text">📜 Политволя — сила ваших указов. Тратится на важные решения.</div>
                <div class="info-text">🏛️ Репутация — доверие народа. Низкая репутация ведёт к бунтам.</div>
                <div class="info-text">💰 Бюджет — деньги казны. Нужен для товаров в магазине.</div>
                <button class="event-choice info-close" id="infoCloseBtn">Понятно</button>
            </div>
        `;
        document.body.appendChild(modal);
        document.getElementById('infoCloseBtn').addEventListener('click', () => modal.remove());
    }
    
    function triggerCivilWar(reason) {
        addEvent(`💥 ГРАЖДАНСКАЯ ВОЙНА! `, true);
        addEvent("Националисты захватили власть! Игра окончена.", true);
        if (coupTimer) clearInterval(coupTimer);
        nationalistActive = false;
    }
    
    function nationalistZoneAction() {
        if (!nationalistActive) {
            addEvent("Красная зона пока не активна. Активируйте промокод «Бонан»", true);
            return;
        }
        const modal = document.createElement('div');
        modal.className = 'event-modal';
        modal.innerHTML = `
            <div class="event-card">
                <div class="event-title">🔴 ТЕРРИТОРИЯ НАЦИОНАЛИСТОВ 🔴</div>
                <div class="event-desc">Красная зона на востоке. Националисты требуют внимания.</div>
                <div class="event-choices">
                    <button class="event-choice" data-choice="0">🤝 Переговоры (-15 политволи, +10% поддержки)</button>
                    <button class="event-choice" data-choice="1">⚔️ Силовая акция (-20 репутации, шанс подавления)</button>
                    <button class="event-choice event-close" data-choice="2">❌ Уйти</button>
                </div>
            </div>
        `;
        document.body.appendChild(modal);
        modal.querySelectorAll('.event-choice').forEach(btn => {
            btn.addEventListener('click', () => {
                let choice = parseInt(btn.getAttribute('data-choice'));
                if (choice === 0) {
                    if (game.polWill >= 15) {
                        game.polWill -= 15;
                        nationalistSupport = clamp(nationalistSupport + 10, 0, 100);
                        addEvent("Переговоры: -15 политволи, поддержка националистов +10%");
                    } else addEvent("Не хватает политволи!", true);
                } else if (choice === 1) {
                    game.reputation -= 20;
                    if (Math.random() < 0.5) {
                        nationalistSupport = clamp(nationalistSupport - 20, 0, 100);
                        addEvent("Силовая акция: -20 репутации, поддержка -20%");
                    } else {
                        addEvent("Силовая акция провалилась! Националисты озлоблены.", true);
                    }
                }
                updateUI();
                updateNationalistUI();
                modal.remove();
                if (nationalistSupport >= 80 && Math.random() < 0.3) triggerCivilWar("Националисты подняли мятеж!");
            });
        });
    }
    
    function activateBonan() {
        if (nationalistActive) {
            addEvent("Националистическое движение уже активно!", true);
            return;
        }
        nationalistActive = true;
        nationalistSupport = 20;
        document.getElementById('nationalistPanel').classList.remove('hidden');
        document.getElementById('nationalistRegion').classList.remove('hidden');
        document.getElementById('nationalistLabel').classList.remove('hidden');
        addEvent("🔴 ПРОМОКОД БОНАЛ АКТИВИРОВАН! Красная зона националистов появилась на востоке карты!", true);
        updateNationalistUI();
        
        if (coupTimer) clearInterval(coupTimer);
        coupTimer = setInterval(() => {
            if (nationalistActive) {
                let growth = (Math.random() * 3) + (game.reputation < 40 ? 2 : 0);
                nationalistSupport = clamp(nationalistSupport + growth, 0, 100);
                updateNationalistUI();
                if (nationalistSupport >= 85 && Math.random() < 0.25) {
                    clearInterval(coupTimer);
                    triggerCivilWar("Националисты захватили власть!");
                } else if (nationalistSupport > 60) {
                    addEvent(`⚠️ Националисты набирают силу! Поддержка: %`, true);
                }
            }
        }, 12000);
    }
    
    function applyPromo(code) {
        let upper = code.toUpperCase();
        if (upper === "ИМПЕРАТОР") { game.polWill = clamp(game.polWill + 80, 0, 200); addEvent("+80 политволи"); updateUI(); return true; }
        if (upper === "КИРИБАТИ") { 
            let oldInd=game.industry, oldSup=game.supplies; 
            game.industry*=2; game.supplies*=2; updateUI(); 
            setTimeout(()=>{ game.industry=oldInd; game.supplies=oldSup; updateUI(); addEvent("Эффект КИРИБАТИ закончился"); },60000); 
            addEvent("Удвоение ресурсов на 60 секунд!"); return true; 
        }
        if (upper === "АМАЛИОН") { game.reputation = clamp(game.reputation + 20, 0, 100); addEvent("+20 репутации"); updateUI(); return true; }
        if (upper === "БОНАН" || upper === "БОНАЛ") { activateBonan(); return true; }
        addEvent("Неверный промокод", true); return false;
    }
    
    function actionIndustrialize() { if (game.supplies>=12) { game.supplies-=12; game.industry+=8; game.budget+=15; game.loyalVland+=5; game.loyalKotl-=2; addEvent("Индустриализация: +8 пром., +15 бюджета, Вландория +5%, Котляндия -2%"); updateUI(); } else addEvent("Не хватает припасов",true); }
    function actionAgrarian() { if (game.industry>=6) { game.industry-=6; game.supplies+=10; game.budget+=10; game.loyalKotl+=6; game.loyalVland-=2; addEvent("Аграрная реформа: +10 припасов, +10 бюджета, Котляндия +6%, Вландория -2%"); updateUI(); } else addEvent("Не хватает пром.",true); }
    function actionBudgetReform() { if (game.reputation>=8) { game.reputation-=8; game.budget+=25; addEvent("Налоговая: +25 бюджета, -8 репутации"); updateUI(); } else addEvent("Нужно 8 репутации",true); }
    function actionCouncil() { if (game.polWill>=6) { game.polWill-=6; game.loyalVland+=5; game.loyalKotl+=5; game.reputation+=3; addEvent("Совет: +5% лояльности, +3 репутации"); updateUI(); } else addEvent("Нужно 6 политволи",true); }
    
    function vlandAction() { showRegionInfo('vland'); }
    function kotlAction() { showRegionInfo('kotl'); }
    
    function buyPoster() { if (game.budget>=20) { game.budget-=20; game.reputation+=10; game.loyalVland+=5; game.loyalKotl+=5; addEvent("Плакат: +10 репутации, +5% лояльности"); updateUI(); } else addEvent("Не хватает бюджета",true); }
    function buyInvestments() { if (game.budget>=50) { game.budget-=50; game.industry+=20; addEvent("Инвестиции: +20 промышленности"); updateUI(); } else addEvent("Не хватает бюджета",true); }
    function buyDictatorship() { if (game.budget>=100 && game.reputation>=30) { game.budget-=100; game.reputation-=30; game.polWill+=40; addEvent("Диктатура: +40 политволи, -30 репутации"); updateUI(); } else addEvent("Нужно 100 бюджета и 30 репутации",true); }
    
    function applyPartyBonuses(partyId) {
        if (partyId === 'NATURE') { game.reputation+=12; game.supplies+=50; game.budget+=30; addEvent("🌿 Союз природы и наследия у власти: +12 репутации, +50 припасов, +30 бюджета"); }
        else if (partyId === 'TRKKA') { game.reputation+=5; game.supplies-=20; game.budget+=20; addEvent("⚒️ ТРККА у власти: +5 репутации, -20 припасов, +20 бюджета"); }
        else if (partyId === 'THIRD') { game.reputation+=5; game.supplies+=50; game.industry=Math.floor(game.industry*0.5); game.budget+=40; addEvent("🔧 Третий путь у власти: +5 репутации, +50 припасов, -50% пром., +40 бюджета"); }
        updateUI();
    }
    
    function renderPartyExclusives() {
        const container = document.getElementById('exclusiveFocuses');
        if (!container) return;
        container.innerHTML = '';
        if (currentParty === 'NATURE') {
            container.innerHTML = `
                <button class="focus-btn party-exclusive" id="exGreenReform">🌱 Зелёная модернизация <span class="cost-tag">-15 пром., +25 припасов, +15 бюджета</span></button>
                <button class="focus-btn party-exclusive" id="exEcoLaw">📜 Закон о наследии <span class="cost-tag">-8 политволи, +15 репутации</span></button>
                <button class="focus-btn party-exclusive" id="exForestPlan">🌲 Лесной протекторат <span class="cost-tag">-5 припасов, +12% лояльности Котляндии</span></button>
            `;
            document.getElementById('exGreenReform')?.addEventListener('click', () => { if (game.industry>=15) { game.industry-=15; game.supplies+=25; game.budget+=15; game.loyalKotl+=5; addEvent("Зелёная модернизация: +25 припасов, +15 бюджета, Котляндия +5%"); updateUI(); } else addEvent("Не хватает 15 пром.",true); });
            document.getElementById('exEcoLaw')?.addEventListener('click', () => { if (game.polWill>=8) { game.polWill-=8; game.reputation+=15; addEvent("Закон о наследии: +15 репутации"); updateUI(); } else addEvent("Нужно 8 политволи",true); });
            document.getElementById('exForestPlan')?.addEventListener('click', () => { if (game.supplies>=5) { game.supplies-=5; game.loyalKotl+=12; addEvent("Лесной протекторат: +12% лояльности Котляндии"); updateUI(); } else addEvent("Нужно 5 припасов",true); });
        } else if (currentParty === 'TRKKA') {
            container.innerHTML = `
                <button class="focus-btn party-exclusive" id="exWorkerControl">🏭 Рабочий контроль <span class="cost-tag">-10 репутации, +15 пром., +10 бюджета</span></button>
                <button class="focus-btn party-exclusive" id="exNationalize">⚡ Национализация <span class="cost-tag">-8 политволи, +20 припасов, +20 бюджета</span></button>
                <button class="focus-btn party-exclusive" id="exRedGuard">🚩 Красная гвардия <span class="cost-tag">-5 репутации</span></button>
            `;
            document.getElementById('exWorkerControl')?.addEventListener('click', () => { if (game.reputation>=10) { game.reputation-=10; game.industry+=15; game.budget+=10; addEvent("Рабочий контроль: +15 пром., +10 бюджета, -10 репутации"); updateUI(); } else addEvent("Нужно 10 репутации",true); });
            document.getElementById('exNationalize')?.addEventListener('click', () => { if (game.polWill>=8) { game.polWill-=8; game.supplies+=20; game.budget+=20; addEvent("Национализация: +20 припасов, +20 бюджета"); updateUI(); } else addEvent("Нужно 8 политволи",true); });
            document.getElementById('exRedGuard')?.addEventListener('click', () => { if (game.reputation>=5) { game.reputation-=5; addEvent("Красная гвардия стабилизирует ситуацию"); updateUI(); } else addEvent("Нужно 5 репутации",true); });
        } else if (currentParty === 'THIRD') {
            container.innerHTML = `
                <button class="focus-btn party-exclusive" id="exSyndicateTrade">🤝 Синдикальная торговля <span class="cost-tag">-6 пром., +20 припасов, +15 бюджета</span></button>
                <button class="focus-btn party-exclusive" id="exCorporatism">📊 Корпоративная хартия <span class="cost-tag">-12 репутации, +20 политволи, +25 бюджета</span></button>
                <button class="focus-btn party-exclusive" id="exGuilds">⚙️ Гильдейское возрождение <span class="cost-tag">-10 припасов, +12 пром.</span></button>
            `;
            document.getElementById('exSyndicateTrade')?.addEventListener('click', () => { if (game.industry>=6) { game.industry-=6; game.supplies+=20; game.budget+=15; addEvent("Синдикальная торговля: +20 припасов, +15 бюджета"); updateUI(); } else addEvent("Нужно 6 пром.",true); });
            document.getElementById('exCorporatism')?.addEventListener('click', () => { if (game.reputation>=12) { game.reputation-=12; game.polWill+=20; game.budget+=25; addEvent("Корпоративная хартия: +20 политволи, +25 бюджета, -12 репутации"); updateUI(); } else addEvent("Нужно 12 репутации",true); });
            document.getElementById('exGuilds')?.addEventListener('click', () => { if (game.supplies>=10) { game.supplies-=10; game.industry+=12; addEvent("Гильдейское возрождение: +12 промышленности"); updateUI(); } else addEvent("Нужно 10 припасов",true); });
        }
    }
    
    function initGame(partyId) {
        if (gameInterval) clearInterval(gameInterval);
        if (coupTimer) clearInterval(coupTimer);
        currentParty = partyId;
        nationalistActive = false;
        nationalistSupport = 0;
        document.getElementById('nationalistRegion').classList.add('hidden');
        document.getElementById('nationalistLabel').classList.add('hidden');
        document.getElementById('nationalistPanel').classList.add('hidden');
        game = { industry:80, supplies:70, polWill:55, reputation:65, loyalVland:68, loyalKotl:68, budget:100 };
        applyPartyBonuses(partyId);
        renderPartyExclusives();
        updateUI();
        document.getElementById('partySelectionScreen').classList.add('hidden');
        document.getElementById('gameInterface').classList.remove('hidden');
        addEvent("✨ Игра начата! Клик по региону показывает подробную статистику.");
        
        gameInterval = setInterval(() => {
            if (document.getElementById('gameInterface') && !document.getElementById('gameInterface').classList.contains('hidden')) {
                let vlandBonus = game.loyalVland>65?1:(game.loyalVland<40?-1:0);
                let kotlBonus = game.loyalKotl>65?1:(game.loyalKotl<40?-1:0);
                if (vlandBonus===1) game.industry = clamp(game.industry+1,0,400);
                if (kotlBonus===1) game.supplies = clamp(game.supplies+1,0,400);
                if (game.loyalVland>55 && game.loyalKotl>55 && game.reputation<85) game.reputation = clamp(game.reputation+1,0,100);
                updateUI();
            }
        }, 15000);
    }
    
    function resetGame() {
        if (gameInterval) clearInterval(gameInterval);
        if (coupTimer) clearInterval(coupTimer);
        document.getElementById('partySelectionScreen').classList.remove('hidden');
        document.getElementById('gameInterface').classList.add('hidden');
        nationalistActive = false;
    }
    
    document.getElementById('infoButton').onclick = showGameInfoModal;
    document.getElementById('partyNatureBtn').onclick = () => initGame('NATURE');
    document.getElementById('partyLeftBtn').onclick = () => initGame('TRKKA');
    document.getElementById('partyThirdBtn').onclick = () => initGame('THIRD');
    document.getElementById('resetBtn').onclick = resetGame;
    document.getElementById('vlandRegion')?.addEventListener('click', vlandAction);
    document.getElementById('kotlRegion')?.addEventListener('click', kotlAction);
    document.getElementById('vlandCard')?.addEventListener('click', vlandAction);
    document.getElementById('kotlCard')?.addEventListener('click', kotlAction);
    document.getElementById('nationalistRegion')?.addEventListener('click', nationalistZoneAction);
    document.getElementById('focusIndustry').onclick = actionIndustrialize;
    document.getElementById('focusAgri').onclick = actionAgrarian;
    document.getElementById('focusBudget').onclick = actionBudgetReform;
    document.getElementById('focusCouncil').onclick = actionCouncil;
    document.getElementById('buyPoster').onclick = buyPoster;
    document.getElementById('buyInvestments').onclick = buyInvestments;
    document.getElementById('buyDictatorship').onclick = buyDictatorship;
    document.getElementById('activatePromoBtn').onclick = () => { let val = document.getElementById('promoInput').value; applyPromo(val); document.getElementById('promoInput').value = ''; };
    
    document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.onclick = () => {
            document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
            document.getElementById(btn.getAttribute('data-tab') + 'Tab').classList.add('active');
            btn.classList.add('active');
        };
    });
</script>
</body>
</html>
