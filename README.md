<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Mon premier site web</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #1e90ff;
            color: white;
            padding: 20px;
            text-align: center;
        }
        section {
            padding: 20px;
        }
        img {
            width: 150px;
            margin: 10px;
            border-radius: 10px;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th, td {
            border: 1px solid black;
            padding: 8px;
            text-align: center;
        }
        th {
            background-color: #ddd;
        }
        footer {
            background-color: #1e90ff;
            color: white;
            text-align: center;
            padding: 10px;
        }
    </style>
</head>

<body>

<header>
    <h1>Bienvenue sur mon site web</h1>
    <p>Site créé en HTML</p>
</header>

<section>
    <h2>Ma biographie</h2>
    <p>
        Je m'appelle <b>André Kasongo Kibembe</b>.  
        Je suis étudiant en prépa à l'université de Lubumbashi.  
        Je m'intéresse à l'informatique, à l'ingénierie et à la technologie.
    </p>
</section>

<section>
    <h2>Mes photos</h2>
    <p>(Remplace les images par les tiennes)</p>

    <img src="photo3ans.jpg" alt="À 3 ans">
    <img src="photo13ans1.jpg" alt="À 13 ans">
    <img src="photo13ans2.jpg" alt="À 13 ans">
    <img src="photoactuelle1.jpg" alt="Âge actuel">
    <img src="photoactuelle2.jpg" alt="Âge actuel">
</section>

<section>
    <h2>Mon parcours</h2>
    <table>
        <tr>
            <th>N°</th>
            <th>Année</th>
            <th>Niveau</th>
            <th>Établissement</th>
        </tr>

        <!-- 16 lignes -->
        <tr><td>1</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>2</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>3</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>4</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>5</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>6</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>7</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>8</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>9</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>10</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>11</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>12</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>13</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>14</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>15</td><td>----</td><td>----</td><td>----</td></tr>
        <tr><td>16</td><td>----</td><td>----</td><td>----</td></tr>
    </table>
</section>

<footer>
    <p>© 2026 - Mon premier site web</p>
</footer>

</body>
</html>
