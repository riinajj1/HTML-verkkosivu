<!doctype html>

<html lang="fi">

<head>

  <meta charset="utf-8"> 
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/png" href="img/favicon.png">


  <title>Projektit</title>

  <!-- Muokataan tyylistä yhteneväinen muiden sivujen kanssa. -->

  <link rel="stylesheet" href="css/styles.css">

  

main {
        max-width: 1000px;
        margin: 40px auto;
        padding: 0 20px;
}
    
section {
        max-width: 1000px;                            
        padding: 30px; 
        margin: 5px auto;
        background: rgba(70, 68, 68, 0.9);                 
        backdrop-filter: blur(6px);
        border-radius: 14px;            
        border: 1px solid var(--border);
        box-shadow: 0 10px 30px rgba(0,0,0,0.35);
        color: #ffffff;
}   

  </style>


</head>


<body>

  <!-- Luodaan ylänavigaation linkit. -->

    <header>

  <nav class="nav-links">
      <a href="https://shell.hamk.fi/~trtkm25b_4/index.html">Profiili</a>
      <a href="https://shell.hamk.fi/~trtkm25b_4/cvsivu.html">CV</a>
      <a href="https://shell.hamk.fi/~trtkm25b_4/Projektisivu.html"class="active">Projektit</a>
      <a href="https://shell.hamk.fi/~trtkm25b_4/contact.html">Yhteydenotto</a>
  </nav>

    </header>

    <!-- Ensimmäisen projektin kuvaus. -->
    
    <section>
	<h2>NovaTask Manager (Java GUI -sovellus)</h2>
        <h3>Kuvaus:</h3>
        Kevyt työpöytäsovellus tehtävien hallintaan. Sisältää tehtävälistat, priorisoinnin, ilmoitukset sekä paikallisen tietokantatallennuksen. 
        Moderni graafinen käyttöliittymä toteutettu JavaFX:llä. 

        <h3>Tekniikat:</h3>
        <ul>
        <li> Java 17 </li>
        <li> JavaFX </li>
        <li> SQLite </li>
        <li> Maven </li>
        </ul>
    <img src="img/NovaTaskManager.png" alt="NovaTask Manager" width="400">
    </section>

    <!-- Toisen projektin kuvaus. -->

    <section>
    <h2>SolarSort — lajittelualgoritmien visualisoija</h2>
        <h3>Kuvaus:</h3>
        Opetusprojekti, joka visualisoi eri lajittelualgoritmien (Merge, Quick, Bubble) toimintaa. 
        Käyttäjä näkee reaaliaikaisen animaation algoritmin etenemisestä sekä suoritusaikavertailun.

        <h3>Tekniikat:</h3>
        <ul>
        <li> Java </li>
        <li> Swing </li>
        <li> OOP-periaatteet </li>
        <li> Java Collections Framework </li>
        </ul>
    <img src="img/SolarSort.png" alt="SolarSort" width="400">
    </section>

    <!-- Kolmannen projektin kuvaus. -->

    <section>
    <h2>CipherBox — salauksen harjoitusprojekti</h2>
        <h3>Kuvaus:</h3>
        Konsolipohjainen sovellus, joka tarjoaa perus kryptografiatyökaluja: Caesar-salain, Vigenère, Base64-enkoodaus ja yksinkertainen tiedoston salaus AES:llä. 
        Hyvä harjoitus projekti salauksen perusteisiin.

        <h3>Tekniikat:</h3>
        <ul>
        <li> Java </li>
        <li> Java Crypto API </li>
        <li> Maven </li>
        <li> JUnit (testaamiseen) </li>
        </ul>
    <img src="img/CipherBox.png" alt="CipherBox" width="400">
    </section>

    <!-- Luodaan alatunnus. -->

<footer>

    <div class="footer-bar">

    <p> &#x1F41F; © 2025 TRTKM25B-Ryhmä 6 &#x1F41F;</p>

  </div>

</footer>


</body>

</html>#

