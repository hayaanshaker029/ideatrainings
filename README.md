ideatrainings-site/
│
├── index.html        (Home)
├── about.html        (About)
├── academies.html    (Courses)
├── corporate.html    (Corporate Training)
├── resources.html    (Calendar + PDFs)
├── contact.html      (Contact)
│
├── css/
│   └── style.css
│
├── assets/
│   └── logo-white.png
│
└── files/
    └── IdeaTrainings_Calendar_2026.pdf



<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Idea Trainings | Engineering the Future of Excellence</title>
  <link rel="stylesheet" href="css/style.css" />
</head>
<body>

<header class="header">
  <img src="assets/logo-white.png" class="logo" alt="Idea Trainings">
  <nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="academies.html">Academies</a>
    <a href="corporate.html">Corporate</a>
    <a href="resources.html">Resources</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<section class="hero">
  <h1>Engineering the Future of Professional Excellence</h1>
  <p>
    Pakistan’s premier institution bridging high-precision industrial engineering
    with visionary corporate leadership.
  </p>
  <a class="btn" href="resources.html">Download 2026 Academy Calendar</a>
</section>

<section class="trust">
  <p>Founded 2013 • 22+ Years Expertise • ISO-Aligned • ICML Certified</p>
  <p>Trusted by Fauji Cement • PepsiCo • Hubco • Interloop</p>
</section>

<footer class="footer">
  <p>© 2026 Idea Trainings • info@ideatrainings.com</p>
</footer>

</body>
</html>



<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>About | Idea Trainings</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

<header class="header">
  <img src="assets/logo-white.png" class="logo">
  <nav>
    <a href="index.html">Home</a>
    <a href="academies.html">Academies</a>
    <a href="corporate.html">Corporate</a>
    <a href="resources.html">Resources</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<section class="content">
  <h2>About Idea Trainings</h2>
  <p>
    Idea Trainings stands as Pakistan’s premier architectural force in professional
    development, uniquely bridging industrial engineering with elite leadership.
    Founded in 2013 and guided by over 22 years of multidisciplinary expertise,
    we deliver a well-rounded approach to human capacity building.
  </p>

  <p>
    With flagship campuses in DHA Phase 5 Lahore and Constitution Avenue Islamabad,
    we empower professionals to achieve peak operational reliability and leadership excellence.
  </p>
</section>

<footer class="footer">
  <p>© Idea Trainings</p>
</footer>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Academies | Idea Trainings</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

<header class="header">
  <img src="assets/logo-white.png" class="logo">
  <nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="resources.html">Resources</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<section class="content">
  <h2>Engineering Academy</h2>
  <p>Bearing Diagnostics • Vibration Analysis • Reliability Engineering</p>
  <strong>Access the full technical syllabus via the Download Brochure link below.</strong>

  <h2>Leadership Suite</h2>
  <p>Emotional Intelligence • Executive Leadership • Decision Engineering</p>
  <strong>Access the full technical syllabus via the Download Brochure link below.</strong>

  <h2>Management Masterclasses</h2>
  <p>Time & Monkey Management™ • Productivity Systems • Strategy</p>
  <strong>Access the full technical syllabus via the Download Brochure link below.</strong>
</section>

<footer class="footer">
  <p>© Idea Trainings</p>
</footer>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Resources | Idea Trainings</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>

<header class="header">
  <img src="assets/logo-white.png" class="logo">
  <nav>
    <a href="index.html">Home</a>
    <a href="academies.html">Academies</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<section class="content">
  <h2>Resources</h2>
  <a class="btn" href="files/IdeaTrainings_Calendar_2026.pdf" download>
    Download 2026 Academy Calendar (PDF)
  </a>
</section>

<footer class="footer">
  <p>© Idea Trainings</p>
</footer>

</body>
</html>


body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0b1c2d;
  color: #eaeaea;
}

.header {
  display: flex;
  justify-content: space-between;
  padding: 20px 60px;
  background: #081420;
}

.logo {
  height: 50px;
}

nav a {
  color: #d4af37;
  margin-left: 20px;
  text-decoration: none;
}

.hero {
  padding: 120px 60px;
  background: linear-gradient(#081420, #0b1c2d);
}

.hero h1 {
  font-size: 48px;
  color: #ffffff;
}

.btn {
  display: inline-block;
  margin-top: 20px;
  padding: 14px 28px;
  background: #d4af37;
  color: #000;
  text-decoration: none;
  font-weight: bold;
}

.content {
  padding: 80px 60px;
}

.footer {
  text-align: center;
  padding: 30px;
  background: #081420;
}



