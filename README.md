<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meus Objetivos - Cronômetro</title>
    <style>
        /* Um visual simples para você visualizar os contadores */
        body {
            font-family: sans-serif;
            background-color: #1b1b1b;
            color: white;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }
        .objetivo {
            background-color: #333;
            margin: 10px;
            padding: 20px;
            border-radius: 8px;
            width: 300px;
            text-align: center;
        }
        .contador {
            font-weight: bold;
            color: #00ff88;
            font-size: 1.2em;
        }
    </style>
</head>
<body>

    <h2>Contagem Regressiva de Objetivos</h2>

    <div class="objetivo">
        <p>Objetivo 1</p>
        <div class="contador"></div>
    </div>

    <div class="objetivo">
        <p>Objetivo 2</p>
        <div class="contador"></div>
    </div>

    <div class="objetivo">
        <p>Objetivo 3</p>
        <div class="contador"></div>
    </div>

    <div class="objetivo">
        <p>Objetivo 4</p>
        <div class="contador"></div>
    </div>

    <script>
        // 1. Selecionamos todos os elementos que têm a classe 'contador'
        const contadores = document.querySelectorAll(".contador");

        // 2. Definimos as datas alvo (conforme sua aula)
        const tempoObjetivo1 = new Date("2024-10-05T00:00:00");
        const tempoObjetivo2 = new Date("2023-12-05T00:00:00");
        const tempoObjetivo3 = new Date("2023-12-30T00:00:00");
        const tempoObjetivo4 = new Date("2024-02-01T00:00:00");

        // 3. Criamos a lista de tempos para automatizar
        const tempos = [tempoObjetivo1, tempoObjetivo2, tempoObjetivo3, tempoObjetivo4];

        // 4. Função que calcula a diferença entre o agora e o objetivo
        function calculaTempo(tempoObjetivo) {
            let tempoAtual = new Date();
            let tempoFinal = tempoObjetivo - tempoAtual;

            if (tempoFinal > 0) {
                let segundos = Math.floor(tempoFinal / 1000);
                let minutos = Math.floor(segundos / 60);
                let horas = Math.floor(minutos / 60);
                let dias = Math.floor(horas / 24);

                segundos %= 60;
                minutos %= 60;
                horas %= 24;

                return `${dias} dias ${horas} horas ${minutos} minutos ${segundos} segundos`;
            } else {
                return "Prazo Finalizado";
            }
        }

        // 5. Função que percorre a lista de contadores e atualiza o texto de cada um
        function atualizaCronometro() {
            for (let i = 0; i < contadores.length; i++) {
                contadores[i].textContent = calculaTempo(tempos[i]);
            }
        }

        // 6. Função que inicia o processo e define o intervalo de 1 segundo
        function comecaCronometro() {
            atualizaCronometro();
            setInterval(atualizaCronometro, 1000);
        }

        // Executamos a função principal
        comecaCronometro();

    </script>
</body>
</html>
