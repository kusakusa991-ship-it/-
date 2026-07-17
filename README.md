# -<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ウェブ・チンチロ</title>
    <style>
        body {
            font-family: 'Helvetica Neue', Arial, sans-serif;
            background-color: #1a1a1a;
            color: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .container {
            text-align: center;
            background-color: #2a2a2a;
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            max-width: 400px;
            width: 100%;
        }
        h1 {
            margin-bottom: 30px;
            color: #ff4757;
            text-shadow: 0 0 10px rgba(255, 71, 87, 0.5);
        }
        .dice-area {
            display: flex;
            justify-content: space-around;
            margin-bottom: 30px;
            height: 80px;
        }
        .dice {
            width: 70px;
            height: 70px;
            background-color: white;
            color: black;
            border-radius: 12px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 2.5rem;
            font-weight: bold;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            transition: transform 0.1s ease;
        }
        /* 1の目だけ赤色にする */
        .dice.red {
            color: #ff4757;
        }
        .rolling {
            animation: shake 0.1s infinite;
        }
        @keyframes shake {
            0% { transform: translate(2px, 1px) rotate(0deg); }
            10% { transform: translate(-1px, -2px) rotate(-1deg); }
            20% { transform: translate(-3px, 0px) rotate(1deg); }
            30% { transform: translate(0px, 2px) rotate(0deg); }
            40% { transform: translate(1px, -1px) rotate(1deg); }
            50% { transform: translate(-1px, 2px) rotate(-1deg); }
            60% { transform: translate(-3px, 1px) rotate(0deg); }
            70% { transform: translate(2px, 1px) rotate(-1deg); }
            80% { transform: translate(-1px, -1px) rotate(1deg); }
            90% { transform: translate(2px, 2px) rotate(0deg); }
            100% { transform: translate(1px, -2px) rotate(-1deg); }
        }
        button {
            background-color: #ff4757;
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(255, 71, 87, 0.4);
            transition: all 0.2s ease;
        }
        button:hover {
            background-color: #ff6b81;
            transform: translateY(-2px);
        }
        button:active {
            transform: translateY(1px);
        }
        .result {
            margin-top: 30px;
            font-size: 1.5rem;
            font-weight: bold;
            min-height: 40px;
            color: #2ed573;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>チンチロリン</h1>
    <div class="dice-area">
        <div id="dice1" class="dice">?</div>
        <div id="dice2" class="dice">?</div>
        <div id="dice3" class="dice">?</div>
    </div>
    <button onclick="playChinchiro()">サイコロを振る！</button>
    <div id="result" class="result">勝負開始！</div>
</div>

<script>
    function rollDiceAnimation() {
        return new Promise(resolve => {
            const diceElements = [
                document.getElementById('dice1'),
                document.getElementById('dice2'),
                document.getElementById('dice3')
            ];

            // シャッフル中のアニメーション
            diceElements.forEach(el => el.classList.add('rolling'));
            
            let count = 0;
            const interval = setInterval(() => {
                diceElements.forEach(el => {
                    const tempVal = Math.floor(Math.random() * 6) + 1;
                    el.textContent = tempVal;
                    if (tempVal === 1) {
                        el.classList.add('red');
                    } else {
                        el.classList.remove('red');
                    }
                });
                count++;
                if (count > 10) {
                    clearInterval(interval);
                    diceElements.forEach(el => el.classList.remove('rolling'));
                    resolve();
                }
            }, 80);
        });
    }

    async function playChinchiro() {
        // 振る前のアニメーションを実行
        await rollDiceAnimation();

        // 実際の出目を確定
        const d1 = Math.floor(Math.random() * 6) + 1;
        const d2 = Math.floor(Math.random() * 6) + 1;
        const d3 = Math.floor(Math.random() * 6) + 1;

        // 画面に表示
        updateDiceUI(1, d1);
        updateDiceUI(2, d2);
        updateDiceUI(3, d3);

        // 役の判定
        const resultText = judgeHand(d1, d2, d3);
        document.getElementById('result').textContent = resultText;
    }

    function updateDiceUI(id, val) {
        const el = document.getElementById(`dice${id}`);
        el.textContent = val;
        if (val === 1) {
            el.classList.add('red');
        } else {
            el.classList.remove('red');
        }
    }

    function judgeHand(d1, d2, d3) {
        const dice = [d1, d2, d3].sort((a, b) => a - b);
        
        // ピンゾロ (1, 1, 1)
        if (dice[0] === 1 && dice[1] === 1 && dice[2] === 1) {
            return "【ピンゾロ】最強の役！（5倍払い）";
        }
        
        // ゾロ目 (2-2-2 ～ 6-6-6)
        if (dice[0] === dice[1] && dice[1] === dice[2]) {
            return `【ゾロ目 (${dice[0]})】強力な役！（3倍払い）`;
        }
        
        // シゴロ (4, 5, 6)
        if (dice[0] === 4 && dice[1] === 5 && dice[2] === 6) {
            return "【シゴロ】勝ち確定の役！（2倍払い）";
        }
        
        // ヒフミ (1, 2, 3)
        if (dice[0] === 1 && dice[1] === 2 && dice[2] === 3) {
            return "【ヒフミ】負け確定の最弱役…（2倍払い）";
        }
        
        // 目（通常ポイント）の判定
        // 2つのサイコロが同じ場合、残りの1つが「目」になる
        if (dice[0] === dice[1]) {
            return `【${dice[2]}の目】`;
        }
        if (dice[1] === dice[2]) {
            return `【${dice[0]}の目】`;
        }
        if (dice[0] === dice[2]) {
            return `【${dice[1]}の目】`;
        }
        
        // 役なし (目なし)
        return "【役なし (目なし)】もう一度！";
    }
</script>

</body>
</html>
