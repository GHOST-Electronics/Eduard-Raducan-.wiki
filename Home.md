html_content = """
<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eduard Răducan - Electronist și Dezvoltator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #121212;
            color: #e0e0e0;
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }
        header {
            background-color: #1f1f1f;
            padding: 20px 10px;
            text-align: center;
        }
        header h1 {
            color: #76c7c0; /* Mint green for a modern accent */
            font-size: 2.5em;
        }
        header p {
            color: #e0e0e0;
            font-size: 1.2em;
        }
        section {
            margin: 20px;
            padding: 15px;
            background-color: #1c1c1c;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        section h2 {
            color: #ffb74d; /* Amber for section titles */
            border-bottom: 2px solid #76c7c0;
            padding-bottom: 5px;
        }
        section p, li {
            color: #e0e0e0;
        }
        ul {
            padding-left: 20px;
        }
        footer {
            text-align: center;
            background-color: #1f1f1f;
            color: #aaa;
            padding: 10px 0;
            margin-top: 20px;
        }
        footer a {
            color: #76c7c0;
            text-decoration: none;
        }
        footer a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>

<header>
    <h1>Eduard Răducan</h1>
    <p>Electronist Independent și Dezvoltator</p>
</header>

<section>
    <h2>Biografie</h2>
    <p>Eduard Răducan (n. 5 august 2008, Medgidia, județul Constanța, România) este un electronist independent și dezvoltator român, cunoscut pentru contribuțiile sale în domeniul echipamentelor electronice și militare. A studiat la Liceul Tehnologic "Dragomir Hurmuzescu" și activează ca dezvoltator independent.</p>
</section>

<section>
    <h2>Proiecte Notabile</h2>
    <ul>
        <li><strong>GHOST Electronics</strong>: O afacere dedicată proiectării și producției de aparatură electronică avansată.</li>
        <li><strong>EVGarage</strong>: Un service specializat în vehicule electrice de clasă medie.</li>
        <li><strong>S.A.T.E.</strong>: Sistemul de Apărare Antiaeriană Emil, un proiect destinat eliminării dronelor UAV.</li>
        <li><strong>Emil St.002</strong>: Un exoschelet echipat cu rachete pentru utilizări tactice.</li>
    </ul>
</section>

<section>
    <h2>Domenii de Interes</h2>
    <p>Eduard este pasionat de electronica avansată, dezvoltarea echipamentelor militare și automatizări industriale.</p>
</section>

<section>
    <h2>Premii și Recunoaștere</h2>
    <ul>
        <li>Premiul I pentru comunicări științifice la secțiunea armament militar.</li>
        <li>Premiul Marele Inovator (fondat în Rusia), câștigat de patru ori.</li>
    </ul>
</section>

<section>
    <h2>Viziuni de Viitor</h2>
    <p>Planul principal al lui Eduard este să susțină Armata Română prin dezvoltarea de echipamente militare performante și tehnologii inovatoare, contribuind la modernizarea și securitatea națională.</p>
</section>

<footer>
    <p>© 2024 Eduard Răducan. Toate drepturile rezervate. | <a href="#">Contact</a></p>
</footer>

</body>
</html>
"""

# Save the HTML file
file_path = "/mnt/data/Eduard_Raducan_Webpage.html"
with open(file_path, "w", encoding="utf-8") as file:
    file.write(html_content)

file_path
