<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Java Script Calculator</title>
    <style>
        body {
            margin: 0;
            padding: 20px;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .calculator {
            background: #2c3e50;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
            padding: 25px;
            width: 280px;
            border: 3px solid #34495e;
        }

        .title {
            color: #3498db;
            font-size: 18px;
            font-weight: bold;
            text-align: center;
            margin-bottom: 20px;
            letter-spacing: 1px;
        }

        .display {
            background: #1a252f;
            color: #00ff88;
            font-size: 24px;
            font-weight: bold;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 10px;
            text-align: right;
            border: 2px solid #34495e;
            min-height: 30px;
            word-break: break-all;
            font-family: 'Courier New', monospace;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
        }

        .button {
            background: #34495e;
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 20px;
            font-weight: bold;
            height: 60px;
            cursor: pointer;
            transition: all 0.2s;
            border: 2px solid #475569;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }

        .button:hover {
            background: #475569;
            transform: translateY(-2px);
            box-shadow: 0 6px 12px rgba(0,0,0,0.3);
        }

        .button:active {
            transform: translateY(0);
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }

        .button.number {
            background: #2980b9;
            border-color: #3498db;
        }

        .button.number:hover {
            background: #3498db;
        }

        .button.operator {
            background: #e67e22;
            border-color: #f39c12;
        }

        .button.operator:hover {
            background: #f39c12;
        }

        .button.clear {
            background: #e74c3c;
            border-color: #c0392b;
        }

        .button.clear:hover {
            background: #c0392b;
        }

        .button.equals {
            background: #27ae60;
            border-color: #2ecc71;
        }

        .button.equals:hover {
            background: #2ecc71;
        }

        .button.special {
            background: #9b59b6;
            border-color: #8e44ad;
        }

        .button.special:hover {
            background: #8e44ad;
        }

        .bottom-row {
            grid-column: span 3;
            display: grid;
            grid-template-columns: 1fr;
            gap: 12px;
            margin-top: 12px;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <div class="title">Java Script</div>
        <div class="display" id="display">0</div>
        <div class="buttons">
            <button class="button number" onclick="inputDigit('1')">1</button>
            <button class="button special" onclick="inputHex('A')">A</button>
            <button class="button special" onclick="inputHex('B')">B</button>
            
            <button class="button number" onclick="inputDigit('0')">0</button>
            <button class="button special" onclick="inputHex('C')">C</button>
            <button class="button operator" onclick="inputOperator('*')">*</button>
            
            <button class="button clear" onclick="clearDisplay()">CL</button>
            <button class="button operator" onclick="inputOperator('+')">+</button>
            <button class="button operator" onclick="inputOperator('-')">-</button>
        </div>
        
        <div class="bottom-row">
            <button class="button equals" onclick="calculate()">=</button>
        </div>
    </div>

    <script>
        let currentInput = '';
        let operator = '';
        let previousInput = '';
        let shouldResetDisplay = false;

        const display = document.getElementById('display');

        function updateDisplay(value) {
            display.textContent = value || '0';
        }

        function inputDigit(digit) {
            if (shouldResetDisplay) {
                currentInput = '';
                shouldResetDisplay = false;
            }
            
            if (currentInput.length < 10) {
                currentInput = currentInput === '0' ? digit : currentInput + digit;
                updateDisplay(currentInput);
            }
        }

        function inputHex(hex) {
            if (shouldResetDisplay) {
                currentInput = '';
                shouldResetDisplay = false;
            }
            
            if (currentInput.length < 10) {
                currentInput = currentInput === '0' ? hex : currentInput + hex;
                updateDisplay(currentInput);
            }
        }

        function inputOperator(nextOperator) {
            if (previousInput === '' || shouldResetDisplay) {
                previousInput = currentInput || '0';
            } else if (operator) {
                const result = performCalculation();
                if (result === null) return;
                
                currentInput = String(result);
                previousInput = result;
                updateDisplay(currentInput);
            }

            shouldResetDisplay = true;
            operator = nextOperator;
        }

        function performCalculation() {
            const prev = previousInput;
            const current = currentInput;
            let result;

            // Aplicar la lógica personalizada según las imágenes
            switch (operator) {
                case '*':
                    result = multiplyLogic(prev, current);
                    break;
                case '+':
                    result = addLogic(prev, current);
                    break;
                case '-':
                    result = subtractLogic(prev, current);
                    break;
                default:
                    return null;
            }

            return result;
        }

        function multiplyLogic(a, b) {
            // Lógica de multiplicación según la imagen 1
            if (a === '1' && b === 'A') return 'A';
            if (a === '1' && b === 'B') return 'B';
            if (a === '1' && b === '1') return '1';
            if (a === '1' && b === '0') return '0';
            
            if (a === '0' && b === 'A') return '0';
            if (a === '0' && b === 'B') return '0';
            if (a === '0' && b === '1') return '0';
            if (a === '0' && b === '0') return '0';
            
            if (a === 'A' && b === 'A') return 'A';
            if (a === 'A' && b === 'B') return 'A';
            if (a === 'A' && b === '1') return 'A';
            if (a === 'A' && b === '0') return '0';
            
            if (a === 'B' && b === 'A') return 'B';
            if (a === 'B' && b === 'B') return 'B';
            if (a === 'B' && b === '1') return 'B';
            if (a === 'B' && b === '0') return '0';
            
            if (a === 'C' && b === 'C') return 'C';
            if (a === 'C' && b === 'B') return 'C';
            if (a === 'C' && b === '1') return 'C';
            if (a === 'C' && b === '0') return '0';
            
            // Casos simétricos
            if (b === '1' && a === 'A') return 'A';
            if (b === '1' && a === 'B') return 'B';
            if (b === '1' && a === 'C') return 'C';
            if (b === '0' && (a === 'A' || a === 'B' || a === 'C')) return '0';
            
            return '0';
        }

        function addLogic(a, b) {
            // Lógica de suma según la imagen 2
            if (a === '1' && b === 'A') return '1';
            if (a === '1' && b === 'B') return '1';
            if (a === '1' && b === '1') return '1';
            if (a === '1' && b === '0') return '1';
            if (a === '1' && b === 'C') return '1';
            
            if (a === '0' && b === 'A') return 'A';
            if (a === '0' && b === 'B') return 'B';
            if (a === '0' && b === '1') return '1';
            if (a === '0' && b === '0') return '0';
            if (a === '0' && b === 'C') return 'C';
            
            if (a === 'A' && b === 'A') return 'A';
            if (a === 'A' && b === 'B') return 'A';
            if (a === 'A' && b === 'C') return 'A';
            if (a === 'A' && b === '1') return '1';
            if (a === 'A' && b === '0') return 'A';
            
            if (a === 'B' && b === 'A') return 'B';
            if (a === 'B' && b === 'B') return 'B';
            if (a === 'B' && b === 'C') return 'B';
            if (a === 'B' && b === '1') return '1';
            if (a === 'B' && b === '0') return 'B';
            
            if (a === 'C' && b === 'A') return 'C';
            if (a === 'C' && b === 'B') return 'C';
            if (a === 'C' && b === '1') return '1';
            if (a === 'C' && b === '0') return 'C';
            if (a === 'C' && b === 'C') return 'C';
            
            return '0';
        }

        function subtractLogic(a, b) {
            // Lógica de resta según la imagen 2
            if (a === '1' && b === 'A') return '0';
            if (a === '1' && b === 'B') return '0';
            if (a === '1' && b === 'C') return '0';
            if (a === '1' && b === '1') return '0';
            if (a === '1' && b === '0') return '1';
            
            if (a === '0' && b === 'A') return 'A';
            if (a === '0' && b === 'B') return 'B';
            if (a === '0' && b === 'C') return 'C';
            if (a === '0' && b === '1') return '1';
            if (a === '0' && b === '0') return '0';
            
            if (a === 'A' && b === 'A') return '0';
            if (a === 'A' && b === 'B') return 'B';
            if (a === 'A' && b === 'C') return 'C';
            if (a === 'A' && b === '1') return '0';
            if (a === 'A' && b === '0') return 'A';
            
            if (a === 'B' && b === 'A') return 'A';
            if (a === 'B' && b === 'B') return '0';
            if (a === 'B' && b === 'C') return 'C';
            if (a === 'B' && b === '1') return 'B';
            if (a === 'B' && b === '0') return 'B';
            
            if (a === 'C' && b === 'A') return 'A';
            if (a === 'C' && b === 'B') return 'B';
            if (a === 'C' && b === 'C') return '0';
            if (a === 'C' && b === '1') return '0';
            if (a === 'C' && b === '0') return 'C';
            
            return '0';
        }

        function calculate() {
            if (operator && previousInput !== '' && !shouldResetDisplay) {
                const result = performCalculation();
                if (result !== null) {
                    currentInput = String(result);
                    updateDisplay(currentInput);
                    previousInput = '';
                    operator = '';
                    shouldResetDisplay = true;
                }
            }
        }

        function clearDisplay() {
            currentInput = '';
            previousInput = '';
            operator = '';
            shouldResetDisplay = false;
            updateDisplay('0');
        }

        // Soporte para teclado
        document.addEventListener('keydown', function(event) {
            const key = event.key;
            
            if (key >= '0' && key <= '9') {
                inputDigit(key);
            } else if (key === '+' || key === '-' || key === '*') {
                inputOperator(key);
            } else if (key === 'Enter' || key === '=') {
                event.preventDefault();
                calculate();
            } else if (key === 'Escape' || key === 'c' || key === 'C') {
                clearDisplay();
            } else if (key.toLowerCase() === 'a') {
                inputHex('A');
            } else if (key.toLowerCase() === 'b') {
                inputHex('B');
            }
        });

        // Inicializar display
        updateDisplay('0');
    </script>
</body>
</html>
