
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <title>MODRZEWIÓW - Oficjalny Serwis Lokalny</title>
    <style>
        body {
            background-color: #3a5a40; 
            background-image: url('https://www.transparenttextures.com/patterns/felt.png'); 
            color: #333;
            font-family: "Trebuchet MS", Helvetica, sans-serif;
            margin: 0;
            padding: 20px;
        }
        #page-wrapper {
            width: 850px;
            margin: 0 auto;
            background-color: #dad7cd; 
            border: 4px solid #588157;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 10px 10px 20px rgba(0,0,0,0.5);
        }
        .top-banner {
            background: linear-gradient(to bottom, #588157, #344e41);
            color: #fff;
            padding: 35px;
            text-align: center;
            border-bottom: 3px solid #a3b18a;
        }
        .top-banner h1 {
            margin: 0;
            font-size: 3.5em;
            text-shadow: 3px 3px #000;
            letter-spacing: 3px;
        }
        .main-grid {
            display: table;
            width: 100%;
        }
        .nav-col {
            display: table-cell;
            width: 180px;
            background-color: #a3b18a;
            vertical-align: top;
            padding: 20px;
            border-right: 2px solid #588157;
        }
        .content-col {
            display: table-cell;
            padding: 35px;
            vertical-align: top;
            line-height: 1.6;
        }
        .nav-col a {
            display: block;
            background-color: #344e41;
            color: white;
            padding: 12px;
            margin-bottom: 12px;
            text-decoration: none;
            text-align: center;
            border-radius: 5px;
            border: 1px solid #000;
            font-size: 0.9em;
            font-weight: bold;
        }
        .nav-col a:hover {
            background-color: #588157;
            color: #fff;
        }
        .welcome-box {
            background-color: #f0ead2;
            border: 2px solid #588157;
            padding: 20px;
            margin-bottom: 30px;
            border-radius: 5px;
        }
        .news-block {
            background-color: #fff;
            border-left: 5px solid #344e41;
            padding: 15px;
            margin-bottom: 25px;
            box-shadow: 2px 2px 5px rgba(0,0,0,0.1);
        }
        .news-block h2 {
            margin-top: 0;
            color: #344e41;
            font-size: 1.4em;
        }
        footer {
            background-color: #344e41;
            color: #a3b18a;
            text-align: center;
            padding: 20px;
            font-size: 0.8em;
            border-top: 2px solid #588157;
        }
        .photo-frame {
            border: 8px solid #fff;
            box-shadow: 4px 4px 10px rgba(0,0,0,0.3);
            margin: 20px 0;
            max-width: 100%;
        }
    </style>
</head>
<body>

<div id="page-wrapper">
    <div class="top-banner">
        <h1>MODRZEWIÓW</h1>
        <p>Internetowy Informator Miejscowości - Rok założenia 2002</p>
    </div>

    <div class="main-grid">
        <!-- Lewa kolumna: Menu -->
        <div class="nav-col">
            <a href="#">STRONA GŁÓWNA</a>
            <a href="#">O NAS</a>
            <a href="#">AKTUALNOŚCI</a>
            <a href="#">GALERIA</a>
            <a href="#">HISTORIA</a>
            <a href="#">KONTAKT</a>
            <br>
            <center>
                <img src="https://via.placeholder.com/100x120.png?text=HERB" alt="Herb miejscowości">
                <p><small>Poczta Polska<br>w Modrzewiowie<br>zaprasza!</small></p>
            </center>
        </div>

        <!-- Prawa kolumna: Treść -->
        <div class="content-col">
            <div class="welcome-box">
                <h2>Witajcie w Modrzewiowie!</h2>
                <p>Serdecznie witamy na naszej nowej stronie internetowej. Modrzewiów to malownicza miejscowość położona w sercu (tekst), słynąca z gościnności mieszkańców i pięknych lasów modrzewiowych, od których wzięła swoją nazwę.</p>
                <p>Mamy nadzieję, że ten serwis stanie się dla Państwa głównym źródłem informacji o życiu naszej małej ojczyzny.</p>
            </div>

            <div class="news-block">
                <h2>Aktualności lokalne</h2>
                <p><b>Data wpisu: 15 Czerwca 2003</b></p>
                <p>(tekst)</p>
            </div>

            <div class="news-block">
                <h2>Z życia parafii i gminy</h2>
                <p>(tekst)</p>
            </div>

            <h3>Ostatnie zdjęcia z okolicy:</h3>
            <center>
                <img src="https://via.placeholder.com/500x300.png?text=Panorama+Modrzewiowa+Lato+2003" class="photo-frame">
                <br>
                <i>Fot. 1: Widok z pagórka północnego na dolinę (rok 2003).</i>
            </center>

            <br>
            <p><b>Ogłoszenie:</b> (tekst)</p>
        </div>
    </div>

    <footer>
       <br>
        Wszystkie prawa zastrzeżone (c) 2002-2004 Modrzewiów Online <br>
        Administrator: 
    </footer>
</div>

</body>
</html>
