
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>geteduroam | Connect Easily</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background: #0b1020;
    color: #f5f7ff;
    min-height: 100vh;
    overflow-x: hidden;
}

/* Background */
body::before {
    content: "";
    position: fixed;
    width: 500px;
    height: 500px;
    background: #6557ff;
    filter: blur(180px);
    opacity: .25;
    top: -180px;
    right: -150px;
    z-index: -1;
}

body::after {
    content: "";
    position: fixed;
    width: 400px;
    height: 400px;
    background: #00d9c5;
    filter: blur(180px);
    opacity: .15;
    bottom: -150px;
    left: -120px;
    z-index: -1;
}

.container {
    width: min(1100px, 90%);
    margin: auto;
}

/* Navbar */
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 0;
}

.logo {
    font-size: 27px;
    font-weight: 800;
    letter-spacing: -1px;
}

.logo span {
    color: #45e5d2;
}

nav a {
    color: #d4d9ed;
    text-decoration: none;
    margin-left: 25px;
    font-size: 14px;
    transition: .3s;
}

nav a:hover {
    color: #45e5d2;
}

/* Hero */
.hero {
    display: grid;
    grid-template-columns: 1.1fr .9fr;
    align-items: center;
    gap: 40px;
    padding: 75px 0 65px;
}

.tag {
    display: inline-block;
    background: rgba(69,229,210,.12);
    color: #45e5d2;
    border: 1px solid rgba(69,229,210,.3);
    padding: 9px 16px;
    border-radius: 30px;
    font-size: 12px;
    margin-bottom: 25px;
}

h1 {
    font-size: clamp(38px, 6vw, 65px);
    line-height: 1.1;
    letter-spacing: -2px;
    margin-bottom: 22px;
}

h1 span {
    background: linear-gradient(90deg,#45e5d2,#8d83ff);
    -webkit-background-clip: text;
    color: transparent;
}

.hero p {
    color: #aab3cc;
    font-size: 17px;
    line-height: 1.8;
    max-width: 490px;
}

.hero-image {
    display: flex;
    justify-content: center;
    align-items: center;
}

.wifi-card {
    width: 290px;
    height: 290px;
    border-radius: 65px;
    background: linear-gradient(145deg,#202c4b,#11182d);
    border: 1px solid rgba(255,255,255,.12);
    box-shadow: 0 25px 80px rgba(0,0,0,.4);
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
}

.wifi-icon {
    font-size: 115px;
    color: #45e5d2;
    text-shadow: 0 0 35px rgba(69,229,210,.35);
}

/* Download section */
.section-title {
    text-align: center;
    margin-bottom: 35px;
}

.section-title h2 {
    font-size: 32px;
    margin-bottom: 10px;
}

.section-title p {
    color: #9ca8c4;
}

.downloads {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 18px;
    max-width: 750px;
    margin: auto;
}

.download-card {
    text-decoration: none;
    color: white;
    background: rgba(255,255,255,.055);
    border: 1px solid rgba(255,255,255,.1);
    border-radius: 20px;
    padding: 25px;
    display: flex;
    align-items: center;
    gap: 18px;
    transition: .3s ease;
}

.download-card:hover {
    transform: translateY(-6px);
    background: rgba(69,229,210,.1);
    border-color: #45e5d2;
    box-shadow: 0 15px 35px rgba(0,0,0,.2);
}

.download-card .icon {
    font-size: 36px;
}

.download-card h3 {
    font-size: 17px;
    margin-bottom: 5px;
}

.download-card p {
    color: #9ca8c4;
    font-size: 12px;
}

/* About */
.about {
    text-align: center;
    max-width: 750px;
    margin: 80px auto;
    padding: 35px;
    background: rgba(255,255,255,.04);
    border: 1px solid rgba(255,255,255,.08);
    border-radius: 25px;
}

.about h2 {
    margin-bottom: 15px;
}

.about p {
    color: #aab3cc;
    line-height: 1.8;
}

.about a {
    color: #45e5d2;
    text-decoration: none;
    font-weight: bold;
}

/* Sponsors */
.sponsors {
    padding: 20px 0 65px;
    text-align: center;
}

.sponsor-list {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 25px;
    margin-top: 30px;
}

.sponsor {
    min-width: 130px;
    padding: 17px 23px;
    border-radius: 14px;
    background: rgba(255,255,255,.07);
    color: #dce4f8;
    font-size: 19px;
    font-weight: 800;
    border: 1px solid rgba(255,255,255,.08);
}

/* Footer */
footer {
    text-align: center;
    padding: 25px;
    color: #75819f;
    border-top: 1px solid rgba(255,255,255,.08);
    font-size: 13px;
}

@media(max-width:700px) {
    nav a {
        display: none;
    }

    .hero {
        grid-template-columns: 1fr;
        text-align: center;
        padding: 50px 0;
    }

    .hero p {
        margin: auto;
    }

    .hero-image {
        margin-top: 20px;
    }

    .wifi-card {
        width: 220px;
        height: 220px;
        border-radius: 45px;
    }

    .wifi-icon {
        font-size: 85px;
    }

    .downloads {
        grid-template-columns: 1fr;
    }

    .section-title h2 {
        font-size: 27px;
    }

    .about {
        margin: 55px auto;
        padding: 25px;
    }
}
</style>
</head>

<body>

<div class="container">

<nav>
    <div class="logo">get<span>eduroam.</span></div>
    <div>
        <a href="#home">Home</a>
        <a href="#download">Downloads</a>
        <a href="#about">About</a>
        <a href="#sponsors">Sponsors</a>
    </div>
</nav>

<section class="hero" id="home">

    <div>
        <div class="tag">✦ SIMPLE • FAST • SECURE</div>

        <h1>
            Connect to<br>
            <span>eduroam</span><br>
            with ease.
        </h1>

        <p>
            Easily and securely connect to eduroam.
            Get online at participating universities
            and institutions with just a few clicks.
        </p>
    </div>

    <div class="hero-image">
        <div class="wifi-card">
            <div class="wifi-icon">◉</div>
        </div>
    </div>

</section>

<section id="download">

    <div class="section-title">
        <h2>Get the app</h2>
        <p>Choose your device and start connecting.</p>
    </div>

    <div class="downloads">

        <a class="download-card"
           href="https://play.google.com/store/search?q=geteduroam&c=apps"
           target="_blank">
            <div class="icon">▶</div>
            <div>
                <h3>Google Play</h3>
                <p>Download for Android</p>
            </div>
        </a>

        <a class="download-card"
           href="https://apps.apple.com/"
           target="_blank">
            <div class="icon">●</div>
            <div>
                <h3>App Store</h3>
                <p>Download for iPhone & iPad</p>
            </div>
        </a>

        <a class="download-card"
           href="https://www.eduroam.org/"
           target="_blank">
            <div class="icon">▣</div>
            <div>
                <h3>Windows</h3>
                <p>For Windows devices</p>
            </div>
        </a>

        <a class="download-card"
           href="https://www.eduroam.org/"
           target="_blank">
            <div class="icon">🐧</div>
            <div>
                <h3>Linux</h3>
                <p>For Linux devices</p>
            </div>
        </a>

    </div>
</section>

<section class="about" id="about">
    <h2>About geteduroam</h2>
    <p>
        geteduroam is a project designed to simplify
        the process of connecting to eduroam.
        Enjoy a secure and reliable connection
        wherever eduroam is available.
        <br><br>
        <a href="https://www.eduroam.org/" target="_blank">
            Learn more about eduroam →
        </a>
    </p>
</section>

<section class="sponsors" id="sponsors">
    <div class="section-title">
        <h2>Our Sponsors</h2>
        <p>Supported by research and education networks.</p>
    </div>

    <div class="sponsor-list">
        <div class="sponsor">NORDUnet</div>
        <div class="sponsor">GÉANT</div>
        <div class="sponsor">SURF</div>
        <div class="sponsor">govroam</div>
        <div class="sponsor">Switch</div>
        <div class="sponsor">Sikt</div>
    </div>
</section>

</div>

<footer>
    © 2026 geteduroam. All rights reserved.
    <br><br>
    Co-funded by the European Union.
</footer>

</body>
</html>
