<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Luck Raja Luckdraw</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; background-color: #f0f0f0; padding: 20px; }
        #wheel { width: 200px; height: 200px; border-radius: 50%; background: conic-gradient(red 0deg, yellow 120deg, green 240deg); margin: 20px auto; position: relative; transition: transform 2s ease-out; }
        #pointer { position: absolute; top: -10px; left: 50%; transform: translateX(-50%); width: 0; height: 0; border-left: 10px solid transparent; border-right: 10px solid transparent; border-bottom: 20px solid black; }
        button { padding: 10px 20px; margin: 10px; font-size: 16px; cursor: pointer; }
        #balance { font-size: 24px; margin: 20px; }
        #history { max-height: 200px; overflow-y: auto; background: white; padding: 10px; margin: 20px auto; width: 300px; border: 1px solid #ccc; }
    </style>
</head>
<body>
    <h1>Luck Raja Luckdraw</h1>
    <p>Welcome to the luck draw! Spin the wheel for a chance to win coins.</p>
    <div id="balance">Coins: 100</div>
    <div id="wheel">
        <div id="pointer"></div>
    </div>
    <button id="buyTicket">Buy Ticket (10 Coins)</button>
    <button id="spin" disabled>Spin the Wheel</button>
    <div id="result"></div>
    <div id="history">
        <h3>Game History</h3>
        <ul id="historyList"></ul>
    </div>

    <script>
        let coins = 100; // Starting virtual coins
        let hasTicket = false;
        const outcomes = [
            { label: 'Lose', coins: -5, angle: 0 },
            { label: 'Win 20 Coins', coins: 20, angle: 120 },
            { label: 'Jackpot! 100 Coins', coins: 100, angle: 240 }
        ];
        const historyList = document.getElementById('historyList');

        // Update balance display
        function updateBalance() {
            document.getElementById('balance').textContent = `Coins: ${coins}`;
        }

        // Buy ticket
        document.getElementById('buyTicket').addEventListener('click', () => {
            if (coins >= 10) {
                coins -= 10;
                hasTicket = true;
                document.getElementById('spin').disabled = false;
                document.getElementById('result').textContent = 'Ticket bought! Ready to spin.';
                updateBalance();
            } else {
                alert('Not enough coins!');
            }
        });

        // Spin the wheel
        document.getElementById('spin').addEventListener('click', () => {
            if (!hasTicket) return;
            hasTicket = false;
            document.getElementById('spin').disabled = true;

            // Randomly select outcome
            const randomIndex = Math.floor(Math.random() * outcomes.length);
            const selected = outcomes[randomIndex];

            // Animate spin
            const wheel = document.getElementById('wheel');
            const spinAngle = 360 * 3 + selected.angle; // 3 full spins + outcome angle
            wheel.style.transform = `rotate(${spinAngle}deg)`;

            // Show result after animation
            setTimeout(() => {
                coins += selected.coins;
                document.getElementById('result').textContent = `Result: ${selected.label}`;
                updateBalance();

                // Add to history
                const li = document.createElement('li');
                li.textContent = `${selected.label} (${selected.coins > 0 ? '+' : ''}${selected.coins} coins)`;
                historyList.appendChild(li);

                // Reset wheel
                wheel.style.transform = 'rotate(0deg)';
            }, 2000);
        });

        // Initial setup
        updateBalance();
    </script>
</body>
</html># Winein0
Earn up to infinity
