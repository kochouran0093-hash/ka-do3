<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>自作写真カードバトル</title>
    <!-- PeerJSの正しいCDNを読み込み -->
    <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            -webkit-touch-callout: none;
        }
        body {
            margin: 0;
            padding: env(safe-area-inset-top, 10px) 10px env(safe-area-inset-bottom, 10px) 10px;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: #1e272e;
            color: white;
            height: 100dvh;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            overflow: hidden;
        }
        .setup-area {
            background: rgba(0, 0, 0, 0.45);
            padding: 8px 10px;
            border-radius: 10px;
            display: flex;
            flex-wrap: wrap;
            gap: 6px;
            align-items: center;
            justify-content: space-between;
            font-size: 12px;
        }
        .btn-group {
            display: flex;
            gap: 5px;
            align-items: center;
            flex-wrap: wrap;
        }
        .btn {
            background: #3498db;
            color: white;
            border: none;
            padding: 7px 11px;
            border-radius: 6px;
            font-weight: bold;
            font-size: 12px;
            cursor: pointer;
            transition: transform 0.1s, opacity 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 4px;
        }
        .btn:active {
            transform: scale(0.95);
        }
        .btn-green { background: #2ecc71; }
        .btn-orange { background: #e67e22; }
        .btn-purple { background: #9b59b6; }
        .btn:disabled {
            background: #7f8c8d;
            opacity: 0.6;
            cursor: not-allowed;
        }
        input[type="file"] {
            display: none;
        }
        .room-info {
            font-weight: bold;
            color: #f1c40f;
            font-size: 12px;
        }
        .game-board {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 6px;
            margin: 6px 0;
            overflow: hidden;
        }
        .field-zone {
            flex: 1;
            background: rgba(255, 255, 255, 0.08);
            border: 2px dashed rgba(255, 255, 255, 0.25);
            border-radius: 10px;
            padding: 8px;
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            align-content: flex-start;
            position: relative;
            overflow-y: auto;
        }
        .enemy-field {
            border-color: rgba(231, 76, 60, 0.45);
            background: rgba(231, 76, 60, 0.06);
        }
        .field-label {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: rgba(255, 255, 255, 0.22);
            font-size: 13px;
            font-weight: bold;
            pointer-events: none;
            text-align: center;
            width: 90%;
        }
        .card {
            width: 64px;
            height: 90px;
            border-radius: 7px;
            border: 2px solid #fff;
            background-size: cover;
            background-position: center;
            background-color: #2f3640;
            position: relative;
            box-shadow: 0 3px 6px rgba(0, 0, 0, 0.45);
            flex-shrink: 0;
            transition: transform 0.2s ease, margin 0.2s ease;
            cursor: pointer;
        }
        .enemy-field .card {
            border-color: #ff7675;
        }
        .card.tapped {
            transform: rotate(90deg);
            margin: 0 13px;
            filter: brightness(0.72);
            border-color: #95a5a6;
        }
        .card.tapped::after {
            content: "行動済";
            position: absolute;
            bottom: 3px;
            left: 50%;
            transform: translateX(-50%);
            background: rgba(0, 0, 0, 0.78);
            color: #f1c40f;
            font-size: 9px;
            font-weight: bold;
            padding: 1px 4px;
            border-radius: 3px;
            white-space: nowrap;
        }
        .turn-bar-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(255, 255, 255, 0.08);
            padding: 4px 8px;
            border-radius: 6px;
        }
        .turn-indicator {
            font-weight: bold;
            font-size: 13px;
            display: flex;
            align-items: center;
            gap: 5px;
        }
        .turn-indicator.my-turn { color: #2ecc71; }
        .turn-indicator.enemy-turn { color: #ff7675; }
        .end-turn-btn {
            background: #e67e22;
            color: white;
            border: none;
            padding: 5px 12px;
            border-radius: 5px;
            font-weight: bold;
            font-size: 12px;
            cursor: pointer;
            box-shadow: 0 2px 4px rgba(0,0,0,0.3);
        }
        .end-turn-btn:disabled {
            background: #7f8c8d;
            opacity: 0.55;
            cursor: not-allowed;
        }
        .card .damage-btn {
            position: absolute;
            top: -7px;
            right: -7px;
            background: #e74c3c;
            color: white;
            border: 1.5px solid white;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            font-size: 11px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
            cursor: pointer;
            z-index: 5;
        }
        .center-bar {
            display: flex;
            flex-direction: column;
            gap: 5px;
            background: rgba(0, 0, 0, 0.45);
            padding: 6px 10px;
            border-radius: 10px;
            font-size: 12px;
        }
        .hp-bar-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
            padding-bottom: 4px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.12);
        }
        .hp-box {
            display: flex;
            align-items: center;
            gap: 5px;
            background: rgba(255, 255, 255, 0.08);
            padding: 3px 8px;
            border-radius: 6px;
            font-weight: bold;
        }
        .hp-box.my-hp { border-left: 3px solid #2ecc71; }
        .hp-box.enemy-hp { border-left: 3px solid #e74c3c; }
        .hp-val {
            font-size: 15px;
            font-family: monospace;
            color: #f1c40f;
        }
        .hp-val.danger { color: #ff7675; }
        .hp-mini-btn {
            background: rgba(255,255,255,0.18);
            color: white;
            border: none;
            border-radius: 4px;
            padding: 2px 6px;
            font-size: 11px;
            font-weight: bold;
            cursor: pointer;
        }
        .hp-mini-btn:active { transform: scale(0.92); }
        .deck-bar-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .status-group {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .draw-btn {
            background: #f1c40f;
            color: #222;
            border: none;
            padding: 8px 16px;
            border-radius: 7px;
            font-weight: bold;
            font-size: 13px;
            cursor: pointer;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.3);
        }
        .draw-btn:active {
            transform: scale(0.95);
        }
        .mini-card {
            width: 32px;
            height: 45px;
            border-radius: 4px;
            border: 1px solid #aaa;
            background-size: cover;
            background-position: center;
            background-color: #222;
        }
        .hand-zone-container {
            background: rgba(0, 0, 0, 0.5);
            border-radius: 10px;
            padding: 6px 10px;
        }
        .hand-title {
            font-size: 11px;
            margin-bottom: 4px;
            color: #bdc3c7;
            display: flex;
            justify-content: space-between;
        }
        .hand-zone {
            display: flex;
            gap: 8px;
            overflow-x: auto;
            -webkit-overflow-scrolling: touch;
            padding: 4px 2px;
            min-height: 98px;
            align-items: center;
        }
        /* トースト通知 */
        #toast {
            position: fixed;
            top: 56px;
            left: 50%;
            transform: translateX(-50%) translateY(-20px);
            background: rgba(46, 204, 113, 0.95);
            color: #fff;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: bold;
            box-shadow: 0 4px 12px rgba(0,0,0,0.4);
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.25s, transform 0.25s;
            z-index: 1000;
            white-space: nowrap;
        }
        #toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }
        #toast.error {
            background: rgba(231, 76, 60, 0.95);
        }
        /* 拡大モーダル */
        #zoomModal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.85);
            z-index: 999;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            padding: 20px;
        }
        #zoomModal img {
            max-width: 85%;
            max-height: 75%;
            border-radius: 12px;
            border: 3px solid white;
            box-shadow: 0 8px 25px rgba(0,0,0,0.6);
        }
        #zoomModal p {
            margin-top: 15px;
            color: #ccc;
            font-size: 14px;
        }
        /* 部屋参加用カスタムモーダル（prompt代わり） */
        #joinModal, #attackModal {
            display: none;
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.8);
            z-index: 998;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .modal-box {
            background: #2f3640;
            border: 1px solid rgba(255,255,255,0.2);
            border-radius: 12px;
            padding: 18px;
            width: 100%;
            max-width: 310px;
            text-align: center;
        }
        .modal-box h3 {
            margin: 0 0 10px 0;
            font-size: 16px;
        }
        .modal-box input {
            width: 100%;
            padding: 10px;
            font-size: 18px;
            text-align: center;
            border-radius: 6px;
            border: none;
            margin-bottom: 12px;
            letter-spacing: 2px;
            font-weight: bold;
        }
        .quick-dmg-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 6px;
            margin-bottom: 12px;
        }
        .quick-dmg-btn {
            background: #34495e;
            color: #f1c40f;
            border: 1px solid rgba(241, 196, 15, 0.4);
            padding: 7px 4px;
            border-radius: 6px;
            font-weight: bold;
            font-size: 12px;
            cursor: pointer;
        }
        .quick-dmg-btn:active {
            background: #f1c40f;
            color: #222;
        }
        .modal-actions {
            display: flex;
            gap: 8px;
            justify-content: center;
        }
    </style>
</head>
<body>
    <!-- 通知バナー -->
    <div id="toast">通知メッセージ</div>

    <!-- 上部操作エリア -->
    <div class="setup-area">
        <div class="btn-group">
            <label class="btn">
                <input type="file" id="imageInput" multiple accept="image/*">
                📷 写真選択
            </label>
            <button class="btn btn-purple" id="sampleDeckBtn">🃏 お試し山札</button>
        </div>
        <div id="connControls" class="btn-group">
            <button class="btn btn-green" id="createRoomBtn">部屋を作る</button>
            <button class="btn btn-orange" id="joinRoomBtn">参加する</button>
        </div>
        <div id="roomStatus" class="room-info">未接続</div>
    </div>

    <!-- メイン盤面 -->
    <div class="game-board">
        <!-- 相手の場 -->
        <div class="field-zone enemy-field" id="enemyFieldZone">
            <div class="field-label" id="enemyLabel">相手の場（手札: 0枚 / 山札: 0枚）</div>
        </div>

        <!-- 中央ステータスバー -->
        <div class="center-bar">
            <!-- ターン表示＆終了バー -->
            <div class="turn-bar-row">
                <div class="turn-indicator my-turn" id="turnIndicator">🟢 自分のターン</div>
                <button class="end-turn-btn" id="endTurnBtn" title="攻撃せずにターンを渡す">パス（ターン終了） ⏭️</button>
            </div>
            <!-- HP表示バー -->
            <div class="hp-bar-row">
                <div class="hp-box my-hp">
                    <span>自分HP</span>
                    <span class="hp-val" id="myHpText">10000</span>
                    <button class="hp-mini-btn" id="myHpMinusBtn" title="自分HP -500">-500</button>
                    <button class="hp-mini-btn" id="myHpPlusBtn" title="自分HP +500">+500</button>
                </div>
                <button class="hp-mini-btn" id="resetHpBtn" title="お互いのHPを10000に戻す">🔄HP</button>
                <div class="hp-box enemy-hp">
                    <span>相手HP</span>
                    <span class="hp-val" id="enemyHpText">10000</span>
                </div>
            </div>
            <!-- 山札・ドロー・墓地バー -->
            <div class="deck-bar-row">
                <div class="status-group">
                    <span>山札: <b id="deckCountText">0</b>枚</span>
                    <button class="draw-btn" id="drawBtn">ドロー！</button>
                </div>
                <div class="status-group">
                    <span>墓地: <b id="graveCount">0</b>枚</span>
                    <div class="mini-card" id="graveyardCard" title="墓地の一番上のカード"></div>
                </div>
            </div>
        </div>

        <!-- 自分の場 -->
        <div class="field-zone" id="myFieldZone">
            <div class="field-label">自分の場（タップで横向き / 長押し・右クリックで拡大）</div>
        </div>
    </div>

    <!-- 手札エリア -->
    <div class="hand-zone-container">
        <div class="hand-title">
            <span>手札（タップで場に出す / 長押し・右クリックで拡大）</span>
            <span id="handCountText">0枚</span>
        </div>
        <div class="hand-zone" id="handZone"></div>
    </div>

    <!-- 拡大表示モーダル -->
    <div id="zoomModal" onclick="this.style.display='none'">
        <img id="zoomImg" src="" alt="拡大カード">
        <p>画面をタップして閉じる</p>
    </div>

    <!-- 部屋番号入力モーダル -->
    <div id="joinModal">
        <div class="modal-box">
            <h3>部屋の4桁IDを入力</h3>
            <input type="tel" id="roomCodeInput" maxlength="4" placeholder="1234">
            <div class="modal-actions">
                <button class="btn" style="background:#7f8c8d;" id="cancelJoinBtn">キャンセル</button>
                <button class="btn btn-orange" id="confirmJoinBtn">接続する</button>
            </div>
        </div>
    </div>

    <!-- 攻撃ダメージ入力モーダル -->
    <div id="attackModal">
        <div class="modal-box">
            <h3>⚔️ 攻撃ダメージを入力</h3>
            <p style="font-size:12px; color:#bdc3c7; margin:0 0 10px 0;">相手のHP（残り <b id="modalEnemyHp">10000</b>）に与えるダメージ</p>
            <input type="number" id="attackDamageInput" inputmode="numeric" placeholder="例: 1500" step="100">
            <div class="quick-dmg-grid">
                <button type="button" class="quick-dmg-btn" data-dmg="500">500</button>
                <button type="button" class="quick-dmg-btn" data-dmg="1000">1000</button>
                <button type="button" class="quick-dmg-btn" data-dmg="1500">1500</button>
                <button type="button" class="quick-dmg-btn" data-dmg="2000">2000</button>
                <button type="button" class="quick-dmg-btn" data-dmg="2500">2500</button>
                <button type="button" class="quick-dmg-btn" data-dmg="3000">3000</button>
            </div>
            <div class="modal-actions" style="flex-wrap:wrap;">
                <button class="btn" style="background:#7f8c8d;" id="cancelAttackBtn">やめる</button>
                <button class="btn" style="background:#3498db;" id="tapOnlyBtn">横にするだけ(0)</button>
                <button class="btn btn-orange" id="confirmAttackBtn">💥 攻撃！</button>
            </div>
        </div>
    </div>

    <script>
        const INITIAL_HP = 10000;
        let deck = [];
        let hand = [];
        let myField = [];
        let graveyard = [];
        let enemyField = [];
        let enemyHandCount = 0;
        let enemyDeckCount = 0;

        let myHp = INITIAL_HP;
        let enemyHp = INITIAL_HP;
        let pendingAttackCardId = null;
        let isMyTurn = true;
        let isHost = true;

        let peer = null;
        let conn = null;
        const PREFIX = "my-photo-tcg-2026-";

        const imageInput = document.getElementById('imageInput');
        const sampleDeckBtn = document.getElementById('sampleDeckBtn');
        const deckCountText = document.getElementById('deckCountText');
        const handCountText = document.getElementById('handCountText');
        const drawBtn = document.getElementById('drawBtn');
        const handZone = document.getElementById('handZone');
        const myFieldZone = document.getElementById('myFieldZone');
        const enemyFieldZone = document.getElementById('enemyFieldZone');
        const graveyardCard = document.getElementById('graveyardCard');
        const graveCount = document.getElementById('graveCount');
        const roomStatus = document.getElementById('roomStatus');
        const createRoomBtn = document.getElementById('createRoomBtn');
        const joinRoomBtn = document.getElementById('joinRoomBtn');

        const joinModal = document.getElementById('joinModal');
        const roomCodeInput = document.getElementById('roomCodeInput');
        const cancelJoinBtn = document.getElementById('cancelJoinBtn');
        const confirmJoinBtn = document.getElementById('confirmJoinBtn');

        const myHpText = document.getElementById('myHpText');
        const enemyHpText = document.getElementById('enemyHpText');
        const myHpMinusBtn = document.getElementById('myHpMinusBtn');
        const myHpPlusBtn = document.getElementById('myHpPlusBtn');
        const resetHpBtn = document.getElementById('resetHpBtn');
        const turnIndicator = document.getElementById('turnIndicator');
        const endTurnBtn = document.getElementById('endTurnBtn');

        const attackModal = document.getElementById('attackModal');
        const modalEnemyHp = document.getElementById('modalEnemyHp');
        const attackDamageInput = document.getElementById('attackDamageInput');
        const cancelAttackBtn = document.getElementById('cancelAttackBtn');
        const tapOnlyBtn = document.getElementById('tapOnlyBtn');
        const confirmAttackBtn = document.getElementById('confirmAttackBtn');

        // プレビュー(Canvas)などの制限環境かどうかを判定
        let isSimulatedMode = false;

        // カスタム通知表示（alertの代わり）
        let toastTimer = null;
        function showToast(msg, isError = false) {
            const toast = document.getElementById('toast');
            toast.textContent = msg;
            toast.className = isError ? 'show error' : 'show';
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.className = '';
            }, 2800);
        }

        // プレビュー環境用の疑似対戦相手（CPUテスト同期）
        function startSimulatedMatch(roomCode) {
            isSimulatedMode = true;
            roomStatus.textContent = `🟡 プレビュー練習中 (ID: ${roomCode})`;
            roomStatus.style.color = "#f1c40f";
            showToast("プレビュー環境のためローカル対戦テストモードで起動しました");

            // 相手の場にテスト用カードを配置して表示確認できるようにする
            const canvas = document.createElement('canvas');
            canvas.width = 240;
            canvas.height = 336;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = "#c0392b";
            ctx.fillRect(0, 0, 240, 336);
            ctx.fillStyle = "rgba(0,0,0,0.35)";
            ctx.fillRect(14, 14, 212, 308);
            ctx.font = "85px sans-serif";
            ctx.textAlign = "center";
            ctx.fillText("👾", 120, 175);
            ctx.fillStyle = "#fff";
            ctx.font = "bold 22px sans-serif";
            ctx.fillText("テスト相手カード", 120, 60);

            enemyField = [{
                id: 'cpu-1',
                src: canvas.toDataURL('image/png'),
                tapped: false
            }];
            enemyHandCount = 4;
            enemyDeckCount = 15;
            updateUI();
        }

        // 部屋を作る
        createRoomBtn.addEventListener('click', () => {
            const roomCode = Math.floor(1000 + Math.random() * 9000);
            isHost = true;
            isMyTurn = true;
            createRoomBtn.disabled = true;
            joinRoomBtn.disabled = true;
            roomStatus.textContent = "準備中...";
            updateUI();

            try {
                if (typeof Peer === 'undefined') {
                    throw new Error("PeerJS not loaded");
                }
                peer = new Peer(PREFIX + roomCode);
                peer.on('open', () => {
                    roomStatus.textContent = `部屋ID: ${roomCode} (相手待ち)`;
                    showToast(`部屋ID: ${roomCode} を作成しました！`);
                });
                peer.on('connection', (connection) => {
                    conn = connection;
                    setupConnection();
                });
                peer.on('error', (err) => {
                    console.warn("PeerJS error:", err);
                    startSimulatedMatch(roomCode);
                });
            } catch (e) {
                console.warn("WebSocket blocked in preview:", e);
                startSimulatedMatch(roomCode);
            }
        });

        // 参加モーダルを開く
        joinRoomBtn.addEventListener('click', () => {
            roomCodeInput.value = '';
            joinModal.style.display = 'flex';
            roomCodeInput.focus();
        });

        cancelJoinBtn.addEventListener('click', () => {
            joinModal.style.display = 'none';
        });

        confirmJoinBtn.addEventListener('click', () => {
            const code = roomCodeInput.value.trim();
            if (!code) {
                showToast("4桁の数字を入力してください", true);
                return;
            }
            joinModal.style.display = 'none';
            isHost = false;
            isMyTurn = false;
            createRoomBtn.disabled = true;
            joinRoomBtn.disabled = true;
            roomStatus.textContent = "接続中...";
            updateUI();

            try {
                if (typeof Peer === 'undefined') {
                    throw new Error("PeerJS not loaded");
                }
                peer = new Peer();
                peer.on('open', () => {
                    conn = peer.connect(PREFIX + code);
                    setupConnection();
                });
                peer.on('error', (err) => {
                    console.warn("PeerJS error:", err);
                    startSimulatedMatch(code);
                });
            } catch (e) {
                console.warn("WebSocket blocked in preview:", e);
                startSimulatedMatch(code);
            }
        });

        function setupConnection() {
            conn.on('open', () => {
                roomStatus.textContent = "🟢 対戦中！";
                roomStatus.style.color = "#2ecc71";
                isMyTurn = isHost;
                updateUI();
                showToast(isMyTurn ? "接続完了！あなたが先攻（自分のターン）です" : "接続完了！相手が先攻です");
                syncState();
            });
            conn.on('data', (data) => {
                if (data.type === 'SYNC') {
                    enemyField = data.field || [];
                    enemyHandCount = data.handCount || 0;
                    enemyDeckCount = data.deckCount || 0;
                    if (typeof data.myHp === 'number') {
                        enemyHp = data.myHp;
                    }
                    updateUI();
                } else if (data.type === 'END_TURN') {
                    isMyTurn = true;
                    // 相手が攻撃表示した（またはパスした）ので、自分の行動不能が解除されカードが縦向きに戻る
                    myField.forEach(c => { c.tapped = false; });
                    updateUI();
                    syncState();
                    showToast("🟢 相手が行動しました！あなたのターンです！");
                } else if (data.type === 'ATTACK') {
                    const dmg = Number(data.damage) || 0;
                    myHp = Math.max(0, myHp - dmg);
                    updateUI();
                    syncState();
                    if (myHp === 0) {
                        showToast(`💥 ${dmg}ダメージ！自分のHPが0になりました…`, true);
                    } else {
                        showToast(`⚔️ 相手の攻撃！${dmg}ダメージを受けた！`, true);
                    }
                } else if (data.type === 'RESET_HP') {
                    myHp = INITIAL_HP;
                    enemyHp = INITIAL_HP;
                    updateUI();
                    showToast("お互いのHPが10000にリセットされました");
                }
            });
            conn.on('close', () => {
                roomStatus.textContent = "🔴 切断されました";
                roomStatus.style.color = "#e74c3c";
                showToast("相手との接続が切れました", true);
            });
        }

        function syncState() {
            if (conn && conn.open) {
                conn.send({
                    type: 'SYNC',
                    field: myField,
                    handCount: hand.length,
                    deckCount: deck.length,
                    myHp: myHp
                });
            }
        }

        // 自分HPの手動微調整ボタン
        myHpMinusBtn.addEventListener('click', () => {
            myHp = Math.max(0, myHp - 500);
            updateUI();
            syncState();
        });

        myHpPlusBtn.addEventListener('click', () => {
            myHp += 500;
            updateUI();
            syncState();
        });

        resetHpBtn.addEventListener('click', () => {
            myHp = INITIAL_HP;
            enemyHp = INITIAL_HP;
            updateUI();
            syncState();
            if (conn && conn.open) {
                conn.send({ type: 'RESET_HP' });
            }
            showToast("お互いのHPを10000にリセットしました");
        });

        // ターン終了処理（パスして相手にターンを渡す）
        endTurnBtn.addEventListener('click', () => {
            if (!isMyTurn) return;

            if (conn && conn.open) {
                isMyTurn = false;
                updateUI();
                syncState();
                conn.send({ type: 'END_TURN' });
                showToast("パスしました（相手が攻撃するまで待機中）");
            } else {
                // 未接続（ソロテスト・プレビュー環境）では相手が攻撃した想定でターンが戻る
                myField.forEach(c => { c.tapped = false; });
                updateUI();
                showToast("ターン経過！相手が行動した想定で自分のカードが回復しました");
            }
        });

        // クイックダメージボタン
        document.querySelectorAll('.quick-dmg-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                attackDamageInput.value = btn.getAttribute('data-dmg');
            });
        });

        cancelAttackBtn.addEventListener('click', () => {
            pendingAttackCardId = null;
            attackModal.style.display = 'none';
        });

        tapOnlyBtn.addEventListener('click', () => {
            executeTapAndAttack(0);
        });

        confirmAttackBtn.addEventListener('click', () => {
            const val = parseInt(attackDamageInput.value, 10);
            const dmg = isNaN(val) || val < 0 ? 0 : val;
            executeTapAndAttack(dmg);
        });

        function executeTapAndAttack(dmg) {
            if (!pendingAttackCardId) return;
            const card = myField.find(c => c.id === pendingAttackCardId);
            if (card) {
                card.tapped = true;
            }
            pendingAttackCardId = null;
            attackModal.style.display = 'none';

            if (dmg > 0) {
                enemyHp = Math.max(0, enemyHp - dmg);
                if (conn && conn.open) {
                    conn.send({ type: 'ATTACK', damage: dmg });
                }
                if (enemyHp === 0) {
                    showToast(`🏆 ${dmg}ダメージ！相手のHPを0にして勝利！`);
                } else {
                    showToast(`⚔️ ${dmg}ダメージ！相手が攻撃するまで行動不能になります`);
                }
            } else {
                showToast("攻撃表示にしました！相手が攻撃するまで行動不能になります");
            }

            // 攻撃表示にしたので自動的に自分のターンが終了し、相手が攻撃表示するまで行動不能になる
            if (conn && conn.open) {
                isMyTurn = false;
                updateUI();
                syncState();
                conn.send({ type: 'END_TURN' });
            } else {
                // ソロテスト・プレビュー環境では一度行動不能状態を見せてからテスト用相手が反撃する
                isMyTurn = false;
                updateUI();
                setTimeout(() => {
                    isMyTurn = true;
                    myField.forEach(c => { c.tapped = false; });
                    updateUI();
                    showToast("🤖 (テスト) 相手が攻撃表示しました！あなたのターン！");
                }, 1500);
            }
        }

        // 写真からデッキ生成
        imageInput.addEventListener('change', async (e) => {
            const files = Array.from(e.target.files);
            if (files.length === 0) return;

            deck = [];
            hand = [];
            myField = [];
            graveyard = [];
            roomStatus.textContent = "画像処理中...";

            for (const file of files) {
                const compressedDataUrl = await compressImage(file, 300, 0.7);
                deck.push({
                    id: Date.now() + Math.random(),
                    src: compressedDataUrl,
                    tapped: false
                });
            }

            roomStatus.textContent = conn && conn.open ? "🟢 対戦中！" : "準備完了！";
            updateUI();
            syncState();
            showToast(`${files.length}枚のカードを山札にセットしました！`);
            e.target.value = '';
        });

        // すぐに試せるサンプルデッキ生成機能
        sampleDeckBtn.addEventListener('click', () => {
            const samples = [
                { name: "炎のドラゴン", color: "#e74c3c", emoji: "🐉", atk: "ATK 2500" },
                { name: "水の精霊", color: "#3498db", emoji: "💧", atk: "ATK 1800" },
                { name: "森の守護者", color: "#2ecc71", emoji: "🌲", atk: "ATK 2000" },
                { name: "雷の騎士", color: "#f1c40f", emoji: "⚡", atk: "ATK 2200" },
                { name: "闇の魔導師", color: "#9b59b6", emoji: "🔮", atk: "ATK 2400" },
                { name: "聖なる盾", color: "#95a5a6", emoji: "🛡️", atk: "DEF 3000" }
            ];

            deck = [];
            hand = [];
            myField = [];
            graveyard = [];

            samples.forEach((item) => {
                const canvas = document.createElement('canvas');
                canvas.width = 240;
                canvas.height = 336;
                const ctx = canvas.getContext('2d');

                // 背景
                ctx.fillStyle = item.color;
                ctx.fillRect(0, 0, 240, 336);
                ctx.fillStyle = "rgba(0,0,0,0.35)";
                ctx.fillRect(14, 14, 212, 308);

                // 絵文字
                ctx.font = "90px sans-serif";
                ctx.textAlign = "center";
                ctx.fillText(item.emoji, 120, 175);

                // カード名
                ctx.fillStyle = "#ffffff";
                ctx.font = "bold 22px sans-serif";
                ctx.fillText(item.name, 120, 60);

                // ステータス
                ctx.fillStyle = "#f1c40f";
                ctx.font = "bold 20px sans-serif";
                ctx.fillText(item.atk, 120, 285);

                deck.push({
                    id: Date.now() + Math.random(),
                    src: canvas.toDataURL('image/png'),
                    tapped: false
                });
            });

            updateUI();
            syncState();
            showToast("お試しカード6枚を山札にセットしました！");
        });

        function compressImage(file, maxWidth, quality) {
            return new Promise((resolve) => {
                const reader = new FileReader();
                reader.onload = (event) => {
                    const img = new Image();
                    img.onload = () => {
                        const canvas = document.createElement('canvas');
                        const scale = Math.min(1, maxWidth / img.width);
                        canvas.width = img.width * scale;
                        canvas.height = img.height * scale;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                        resolve(canvas.toDataURL('image/jpeg', quality));
                    };
                    img.src = event.target.result;
                };
                reader.readAsDataURL(file);
            });
        }

        // ドロー処理
        drawBtn.addEventListener('click', () => {
            if (!isMyTurn) {
                showToast('相手のターン中はドローできません！', true);
                return;
            }
            if (deck.length === 0) {
                showToast('山札がありません！写真選択かお試し山札を押してください', true);
                return;
            }
            const randomIndex = Math.floor(Math.random() * deck.length);
            const drawnCard = deck.splice(randomIndex, 1)[0];
            hand.push(drawnCard);
            updateUI();
            syncState();
        });

        function playCard(cardId) {
            if (!isMyTurn) {
                showToast('相手のターン中は手札を出せません！', true);
                return;
            }
            const index = hand.findIndex(c => c.id === cardId);
            if (index !== -1) {
                const card = hand.splice(index, 1)[0];
                card.tapped = false;
                myField.push(card);
                updateUI();
                syncState();
            }
        }

        function toggleTap(cardId) {
            if (!isMyTurn) {
                showToast('相手が攻撃表示するまで何もできません！', true);
                return;
            }
            const card = myField.find(c => c.id === cardId);
            if (!card) return;

            if (!card.tapped) {
                // 縦向き→横向き（攻撃表示）にする時はダメージ入力モーダルを開く
                pendingAttackCardId = cardId;
                modalEnemyHp.textContent = enemyHp;
                attackDamageInput.value = '';
                attackModal.style.display = 'flex';
                setTimeout(() => attackDamageInput.focus(), 50);
            }
        }

        function sendToGraveyard(cardId) {
            const index = myField.findIndex(c => c.id === cardId);
            if (index !== -1) {
                const card = myField.splice(index, 1)[0];
                graveyard.push(card);
                updateUI();
                syncState();
            }
        }

        function updateUI() {
            deckCountText.textContent = deck.length;
            graveCount.textContent = graveyard.length;
            handCountText.textContent = `${hand.length}枚`;

            // ターン表示とボタン制御の更新
            if (isMyTurn) {
                turnIndicator.textContent = "🟢 自分のターン（行動可能）";
                turnIndicator.className = "turn-indicator my-turn";
                endTurnBtn.disabled = false;
                drawBtn.disabled = false;
            } else {
                turnIndicator.textContent = "🔴 行動不能（相手の攻撃待ち）";
                turnIndicator.className = "turn-indicator enemy-turn";
                endTurnBtn.disabled = true;
                drawBtn.disabled = true;
            }

            // HP表示更新
            myHpText.textContent = myHp;
            enemyHpText.textContent = enemyHp;
            myHpText.classList.toggle('danger', myHp <= 2000);
            enemyHpText.classList.toggle('danger', enemyHp <= 2000);

            // 手札描画
            handZone.innerHTML = '';
            hand.forEach(card => {
                const cardEl = createCardElement(card, () => playCard(card.id));
                handZone.appendChild(cardEl);
            });

            // 自分の場描画
            myFieldZone.innerHTML = '<div class="field-label">自分の場（タップで横向き / 長押し・右クリックで拡大）</div>';
            myField.forEach(card => {
                const cardEl = createCardElement(card, () => toggleTap(card.id));
                if (card.tapped) cardEl.classList.add('tapped');

                const dmgBtn = document.createElement('button');
                dmgBtn.className = 'damage-btn';
                dmgBtn.innerHTML = '💥';
                dmgBtn.title = '墓地へ送る';
                dmgBtn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    sendToGraveyard(card.id);
                });

                cardEl.appendChild(dmgBtn);
                myFieldZone.appendChild(cardEl);
            });

            // 相手の場描画
            enemyFieldZone.innerHTML = `<div class="field-label">相手の場（手札: ${enemyHandCount}枚 / 山札: ${enemyDeckCount}枚）</div>`;
            enemyField.forEach(card => {
                const cardEl = createCardElement(card, () => showZoom(card.src));
                if (card.tapped) cardEl.classList.add('tapped');
                enemyFieldZone.appendChild(cardEl);
            });

            // 墓地プレビュー
            if (graveyard.length > 0) {
                graveyardCard.style.backgroundImage = `url(${graveyard[graveyard.length - 1].src})`;
            } else {
                graveyardCard.style.backgroundImage = 'none';
            }
        }

        function createCardElement(card, onClickAction) {
            const div = document.createElement('div');
            div.className = 'card';
            div.style.backgroundImage = `url(${card.src})`;

            let pressTimer;
            let isLongPress = false;

            // スマホ長押し対応
            div.addEventListener('touchstart', () => {
                isLongPress = false;
                pressTimer = setTimeout(() => {
                    isLongPress = true;
                    showZoom(card.src);
                }, 450);
            }, { passive: true });
            div.addEventListener('touchend', () => clearTimeout(pressTimer));
            div.addEventListener('touchmove', () => clearTimeout(pressTimer));

            // PC右クリックでも拡大できるように対応
            div.addEventListener('contextmenu', (e) => {
                e.preventDefault();
                showZoom(card.src);
            });

            div.addEventListener('click', () => {
                if (!isLongPress && onClickAction) {
                    onClickAction();
                }
            });

            return div;
        }

        function showZoom(src) {
            document.getElementById('zoomImg').src = src;
            document.getElementById('zoomModal').style.display = 'flex';
        }
    </script>
</body>
</html>
