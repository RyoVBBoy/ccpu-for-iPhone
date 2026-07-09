<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>CCPU // MOBILE PATROL OS</title>
    <!-- PWA用のメタタグ設定 -->
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <style>
        :root {
            /* もやつきを無くし、クッキリとしたコントラストの高い配色に変更 */
            --bg-base: #0b0f19;
            --bg-card: #161d30;
            --bg-input: #1e2942;
            --text-main: #ffffff;
            --text-sub: #94a3b8;
            --accent: #38bdf8;
            --accent-solid: #0ea5e9;
            
            --signal-critical: #ef4444;
            --signal-warning: #f59e0b;
            --signal-success: #10b981;
        }

        body.light-theme {
            --bg-base: #f8fafc;
            --bg-card: #ffffff;
            --bg-input: #f1f5f9;
            --text-main: #0f172a;
            --text-sub: #64748b;
            --accent: #0284c7;
            --accent-solid: #0369a1;
        }

        * { 
            box-sizing: border-box; 
            margin: 0; 
            padding: 0; 
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: var(--bg-base);
            color: var(--text-main);
            padding-bottom: 90px; /* ボトムナビ用の余白 */
            font-size: 14px;
            line-height: 1.5;
        }

        /* 📱 モバイルヘッダー */
        header {
            background-color: var(--bg-card);
            border-bottom: 1px solid var(--bg-input);
            padding: 12px 16px;
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h1 { font-size: 1rem; font-weight: 700; color: var(--accent); }
        .theme-toggle { padding: 6px 12px; font-size: 0.75rem; background: var(--bg-input); border: none; color: var(--text-main); border-radius: 20px; font-weight: bold; }

        /* 📊 ステータスバー（iPhoneの上部にスッキリ配置） */
        .status-bar {
            display: flex;
            justify-content: space-between;
            background: rgba(0, 0, 0, 0.2);
            padding: 6px 16px;
            font-size: 0.7rem;
            color: var(--text-sub);
            border-bottom: 1px solid var(--bg-input);
        }

        /* 📦 メインコンテンツ・コンテナ */
        .container { padding: 12px; }

        /* 🚨 緊急アラート（もや・点滅を廃止し、クッキリ赤帯で視認性向上） */
        .alert-banner {
            background: var(--signal-critical);
            color: #fff;
            padding: 10px;
            border-radius: 8px;
            margin-bottom: 12px;
            font-size: 0.8rem;
            font-weight: bold;
        }

        /* 🗂️ カテゴリ切り替え（iPhoneでタップしやすい大型タブ） */
        .mobile-tabs {
            display: flex;
            gap: 6px;
            margin-bottom: 12px;
            overflow-x: auto;
            scrollbar-width: none;
        }
        .mobile-tabs::-webkit-scrollbar { display: none; }
        
        .tab-btn {
            padding: 10px 16px;
            font-size: 0.8rem;
            background: var(--bg-card);
            border: 1px solid var(--bg-input);
            color: var(--text-sub);
            border-radius: 20px;
            cursor: pointer;
            white-space: nowrap;
            font-weight: bold;
            flex-shrink: 0;
        }
        .tab-btn.active {
            background: var(--accent-solid);
            color: #fff;
            border-color: var(--accent-solid);
        }

        /* 🔍 クッキリ見えやすいカード型リスト */
        .search-card {
            background: var(--bg-card);
            border-radius: 10px;
            padding: 14px;
            margin-bottom: 10px;
            border: 1px solid var(--bg-input);
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
        .card-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 8px; }
        .card-title { font-size: 0.95rem; font-weight: bold; color: var(--text-main); }
        .card-desc { font-size: 0.75rem; color: var(--text-sub); }

        /* 🚀 SNS連携ボタン（親指で押しきれる2列グリッド） */
        .sns-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 8px;
            margin-top: 10px;
        }
        .sns-link {
            text-align: center;
            padding: 10px 0;
            font-size: 0.8rem;
            text-decoration: none;
            color: #fff;
            background: var(--bg-input);
            border-radius: 6px;
            font-weight: bold;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 4px;
        }
        .sns-link:active { opacity: 0.7; }
        .sns-link.x-btn { background: #000000; color: #fff; }
        .sns-link.insta-btn { background: #E1306C; color: #fff; }
        .sns-link.tiktok-btn { background: #010101; color: #fff; }
        .sns-link.geo-btn { background: #059669; color: #fff; }

        /* 🛠️ iPhone用コンパクトユーティリティ */
        .panel-title { font-size: 0.85rem; font-weight: bold; color: var(--accent); margin: 15px 0 8px 0; padding-left: 4px; }
        .input-group { display: flex; gap: 6px; margin-bottom: 10px; }
        .mobile-input {
            flex: 1;
            padding: 10px 12px;
            font-size: 0.85rem;
            background: var(--bg-input);
            border: 1px solid var(--bg-input);
            color: var(--text-main);
            border-radius: 8px;
        }
        .mobile-input:focus { outline: 1px solid var(--accent); }
        .action-btn { padding: 10px 14px; background: var(--accent-solid); color: white; border: none; border-radius: 8px; font-weight: bold; font-size: 0.8rem; }

        /* 📋 絵文字・ツール系 */
        .emoji-row { display: flex; gap: 10px; background: var(--bg-card); padding: 10px; border-radius: 8px; border: 1px solid var(--bg-input); }
        .emoji-btn { font-size: 1.3rem; background: none; border: none; cursor: pointer; flex: 1; text-align: center; }

        /* 📊 スプレッドシート枠（スマホ用に縦幅をコンパクトに） */
        .frame-container { background: #000; border-radius: 8px; overflow: hidden; height: 300px; border: 1px solid var(--bg-input); }
        iframe { width: 100%; height: 100%; border: none; }

        /* 📱 最下部固定：ナビゲーション ＆ 通報・パニック一発ボタン */
        .bottom-nav {
            position: fixed;
            bottom: 0; left: 0; right: 0;
            background: var(--bg-card);
            border-top: 1px solid var(--bg-input);
            padding: 8px 16px calc(8px + env(safe-area-inset-bottom)); /* iPhoneのノッチ/ホームバー対応 */
            display: flex;
            gap: 10px;
            z-index: 1000;
        }
        .nav-btn { flex: 1; padding: 12px; border-radius: 8px; text-align: center; font-weight: bold; font-size: 0.85rem; border: none; cursor: pointer; text-decoration: none; }
        .nav-report { background: var(--accent-solid); color: #fff; }
        .nav-panic { background: var(--signal-critical); color: #fff; }

        /* ページ切り替え制御 */
        .page-content { display: none; }
        .page-content.active { display: block; }
    </style>
</head>
<body>

<header>
    <h1>CCPU // PATROL MOBILE</h1>
    <button class="theme-toggle" onclick="toggleTheme()">🎨 THEME</button>
</header>

<div class="status-bar">
    <div>AGENTS: <span id="agent-count" style="color:var(--signal-success); font-weight:bold;">12</span></div>
    <div>QUEST: <span id="quest-status" style="color:var(--signal-warning);">[0/5] 巡回中</span></div>
</div>

<div class="container">
    <!-- 🚨 クッキリ見える警告表示（もや無し） -->
    <div class="alert-banner">
        ⚠️ 23:00〜4:00 深夜帯パトロール強化期間
    </div>

    <!-- 上部メインナビゲーションタブ -->
    <div style="display:flex; gap:5px; margin-bottom:15px; background:var(--bg-card); padding:4px; border-radius:8px;">
        <button class="nav-btn nav-report" id="m-tab-search" style="padding:8px; font-size:0.75rem;" onclick="switchMainPage('search-page')">🔍 隠語検索</button>
        <button class="nav-btn" id="m-tab-tools" style="padding:8px; font-size:0.75rem; background:var(--bg-input); color:var(--text-main);" onclick="switchMainPage('tool-page')">🛠️ ツール・解析</button>
        <button class="nav-btn" id="m-tab-feed" style="padding:8px; font-size:0.75rem; background:var(--bg-input); color:var(--text-main);" onclick="switchMainPage('feed-page')">📊 共有フィード</button>
    </div>

    <!-- 📄 ページ1: 隠語パトロール画面 -->
    <div id="search-page" class="page-content active">
        <div class="mobile-tabs">
            <button class="tab-btn active" onclick="switchCategory('cat1')">強盗・実行犯</button>
            <button class="tab-btn" onclick="switchCategory('cat2')">特殊詐欺・道具</button>
            <button class="tab-btn" onclick="switchCategory('cat3')">秘匿誘導</button>
        </div>

        <div id="cat1" class="category-container"></div>
        <div id="cat2" class="category-container" style="display:none;"></div>
        <div id="cat3" class="category-container" style="display:none;"></div>
    </div>

    <!-- 📄 ページ2: モバイル解析ツール画面 -->
    <div id="tool-page" class="page-content">
        <div class="panel-title">■ URLクレンジング（トラッキング除去）</div>
        <input type="text" id="dirty-url" class="mobile-input" style="width:100%;" placeholder="不審なURLをペースト" oninput="cleanURL()">
        <div id="clean-url-result" style="font-size:0.75rem; color:var(--signal-success); margin-top:4px; word-break:break-all;"></div>

        <div class="panel-title">■ 主要SNSアカウントID逆引き</div>
        <div class="input-group">
            <input type="text" id="search-id" class="mobile-input" placeholder="悪質アカウントのID">
            <button class="action-btn" onclick="reverseSearchID()">一発検索</button>
        </div>

        <div class="panel-title">■ 連絡先ID自動抽出器</div>
        <textarea id="extractor-text" class="mobile-input" style="width:100%;" rows="3" placeholder="不審な投稿文をペースト" oninput="extractIDs()"></textarea>
        <div id="extractor-result" style="font-size:0.75rem; color:var(--accent); margin-top:4px;"></div>

        <div class="panel-title">■ 絵文字クイックコピー</div>
        <div class="emoji-row">
            <button class="emoji-btn" onclick="copyEmoji('🥦')">🥦</button>
            <button class="emoji-btn" onclick="copyEmoji('🍧')">🍧</button>
            <button class="emoji-btn" onclick="copyEmoji('💰❌')">💰❌</button>
            <button class="emoji-btn" onclick="copyEmoji('🪓')">🪓</button>
        </div>
    </div>

    <!-- 📄 ページ3: スプレッドシートライブフィード -->
    <div id="feed-page" class="page-content">
        <div class="panel-title">■ LIVE INCIDENT FEED</div>
        <div class="frame-container">
            <!-- 💡 ここにGoogleスプレッドシートのウェブ公開URLを反映 -->
            <iframe src="https://docs.google.com/spreadsheets/d/e/2PACX-1vT1Z_GvQ9F3E-YourID/pubhtml?widget=true&amp;headers=false"></iframe>
        </div>
    </div>
</div>

<!-- 📱 最下部固定：パニック ＆ 報告の親指最適化エリア -->
<div class="bottom-nav">
    <button class="nav-btn nav-panic" onclick="activatePanic()">🚨 PANIC (避難)</button>
    <!-- 💡 ここにGoogleフォームのURLを反映 -->
    <a href="https://docs.google.com/forms/d/e/1FAIpQLSfs_YourFormID/viewform" target="_blank" class="nav-btn nav-report">📝 インシデント報告</a>
</div>

<script>
    let questCount = 0;

    const keywordData = {
        cat1: [
            { word: "叩き 案件", desc: "強盗・緊縛強盗の最凶隠語", amb: "たたき案件 OR タタキ案件" },
            { word: "タコ 案件", desc: "現場仕事を装った強盗募集", amb: "たこ案件 OR タコ案件" },
            { word: "臨航 案件", desc: "強盗現場への移動・車両指示", amb: "臨航 OR りんこう案件" }
        ],
        cat2: [
            { word: "受け子 募集", desc: "特殊詐欺の現金回収係", amb: "受け子 OR うけこ募集" },
            { word: "出し子 募集", desc: "ATM不正現金引き出し役", amb: "出し子 OR だしこ募集" },
            { word: "口座買取", desc: "犯罪用インフラ口座の調達", amb: "口座買取 OR 口座売買" }
        ],
        cat3: [
            { word: "詳細はシグナル", desc: "暗号化アプリSignalへの誘導", amb: "詳細はシグナル OR 詳細はSignal" },
            { word: "タスク副業", desc: "2026年急増の動画評価型詐欺", amb: "タスク副業 OR タスク案件" }
        ]
    };

    function initMobileOS() {
        renderMobileMatrix();
        // アナリスト数のシミュレーション変動
        setInterval(() => {
            document.getElementById('agent-count').innerText = Math.floor(Math.random() * 5) + 10;
        }, 8000);
    }

    function renderMobileMatrix() {
        for (let cat in keywordData) {
            const container = document.getElementById(cat);
            if (!container) continue;
            container.innerHTML = '';

            keywordData[cat].forEach(item => {
                const card = document.createElement('div');
                card.className = 'search-card';

                const query = encodeURIComponent(item.word + " OR " + item.amb);

                card.innerHTML = `
                    <div class="card-header">
                        <div class="card-title">${item.word}</div>
                        <div class="card-desc">${item.desc}</div>
                    </div>
                    <div class="sns-grid">
                        <a href="https://x.com/search?q=${query}&f=live" target="_blank" class="sns-link x-btn" onclick="countQuest()">X (Live)</a>
                        <a href="https://www.tiktok.com/search?q=${encodeURIComponent(item.word)}" target="_blank" class="sns-link tiktok-btn" onclick="countQuest()">TikTok</a>
                        <a href="https://x.com/search?q=${encodeURIComponent(item.word + " 東京 OR 大阪")}" target="_blank" class="sns-link geo-btn">🗺️ 地域検索</a>
                    </div>
                `;
                container.appendChild(card);
            });
        }
    }

    function switchCategory(catId) {
        document.querySelectorAll('.category-container').forEach(c => c.style.display = 'none');
        document.querySelectorAll('.tab-btn').forEach(t => t.classList.remove('active'));
        document.getElementById(catId).style.display = 'block';
        event.currentTarget.classList.add('active');
    }

    function switchMainPage(pageId) {
        document.querySelectorAll('.page-content').forEach(p => p.classList.remove('active'));
        document.getElementById(pageId).classList.add('active');
        
        // ボタンのアクティブ色制御
        const tabs = { 'search-page': 'm-tab-search', 'tool-page': 'm-tab-tools', 'feed-page': 'm-tab-feed' };
        document.querySelectorAll('.bottom-nav -btn, header + div .nav-btn').forEach(b => {
            b.style.background = 'var(--bg-input)';
            b.style.color = 'var(--text-main)';
        });
        const activeBtn = document.getElementById(tabs[pageId]);
        if(activeBtn) {
            activeBtn.style.background = 'var(--accent-solid)';
            activeBtn.style.color = '#fff';
        }
    }

    function copyEmoji(emoji) {
        navigator.clipboard.writeText(emoji);
        alert(`コピー完了: ${emoji}`);
    }

    function cleanURL() {
        const dirty = document.getElementById('dirty-url').value;
        try {
            const url = new URL(dirty);
            url.search = ''; 
            document.getElementById('clean-url-result').innerText = `クレンジング済み:\n${url.href}`;
        } catch(e) {
            document.getElementById('clean-url-result').innerText = 'URLを正しく入力してください';
        }
    }

    function reverseSearchID() {
        const id = document.getElementById('search-id').value.replace('@', '');
        if(!id) return;
        window.open(`https://x.com/${id}`, '_blank');
        window.open(`https://www.instagram.com/${id}`, '_blank');
    }

    function extractIDs() {
        const text = document.getElementById('extractor-text').value;
        const telegramRegex = /(?:t\.me\/|@)([a-zA-Z0-9_]{5,32})/g;
        let matches = [];
        let match;
        while ((match = telegramRegex.exec(text)) !== null) { matches.push(match[1]); }
        document.getElementById('extractor-result').innerText = matches.length ? `抽出ID: ${matches.join(', ')}` : '未検知';
    }

    function activatePanic() { window.location.href = 'https://news.google.com/'; }
    function toggleTheme() { document.body.classList.toggle('light-theme'); }

    function countQuest() {
        questCount++;
        const status = document.getElementById('quest-status');
        if (questCount >= 5) {
            status.innerHTML = '<span style="color:var(--signal-success);">🎉 MISSION CLEAR</span>';
        } else {
            status.innerText = `[${questCount}/5] 巡回中`;
        }
    }

    window.onload = initMobileOS;
</script>
</body>
</html>
