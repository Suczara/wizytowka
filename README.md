<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Moja wizytówka</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background-color: #4b0082;
            font-family: Arial, Helvetica, sans-serif;
            color: #222222;
        }

        .wizytowka {
            background-color: #ffffff;
            width: 90%;
            max-width: 520px;
            padding: 35px 30px;
            border-radius: 16px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            text-align: center;
        }

        h1 {
            font-size: 28px;
            margin-top: 0;
            margin-bottom: 20px;
        }

        h2 {
            font-size: 18px;
            margin-top: 22px;
            margin-bottom: 10px;
        }

        p {
            font-size: 15px;
            line-height: 1.6;
            margin: 8px 0;
        }

        .lista {
            list-style: none;
            padding: 0;
            margin: 10px 0;
        }

        .lista li {
            font-size: 15px;
            margin: 6px 0;
        }

        .stopka {
            margin-top: 22px;
        }
    </style>
</head>
<body>

    <div class="wizytowka">
        <h1>Wizytówka</h1>

        <h2>Cześć!</h2>
        <p>Jestem uczniem 1 klasy Technikum nr 19 w Poznaniu.</p>

        <h2>Moje zainteresowania:</h2>
        <ul class="lista">
            <li>Gry komputerowe</li>
            <li>Muzyka</li>
            <li>Rysowanie</li>
        </ul>

        <h2>O mnie</h2>
        <p>Lubię spędzać czas z przyjaciółmi oraz grać na komputerze.</p>

        <h2>Moje plany</h2>
        <p>Chcę skończyć szkołę,pójść na studia i zdobyć dobry zawód.</p>

        <p class="stopka">Dzięki za przeglądanie mojej wizytówki!</p>
    </div>

</body>
</html>

