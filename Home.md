<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sales Tool Dashboard</title>
    <link rel="stylesheet" href="styles.css">
    <script src="scripts.js" defer></script>
</head>
<body>
    <header>
        <h1>Fives Group Sales Tool</h1>
    </header>
    <nav>
        <ul>
            <li><a href="#" onclick="showSection('machines')">Machines</a></li>
            <li><a href="#" onclick="showSection('services')">Services</a></li>
            <li><a href="#" onclick="showSection('brochures')">Brochures</a></li>
            <li><a href="#" onclick="showSection('photos')">Photos</a></li>
            <li><a href="#" onclick="showSection('videos')">Videos</a></li>
            <li><a href="#" onclick="showSection('powerpoints')">PowerPoints</a></li>
            <li><a href="#" onclick="showSection('flyers')">Flyers</a></li>
        </ul>
    </nav>
    <main id="content">
        <section id="machines" class="section">
            <h2>Machines</h2>
            <p>Details about machines.</p>
        </section>
        <section id="services" class="section">
            <h2>Services</h2>
            <p>Details about services.</p>
        </section>
        <section id="brochures" class="section">
            <h2>Brochures</h2>
            <p>Details about brochures.</p>
        </section>
        <section id="photos" class="section">
            <h2>Photos</h2>
            <p>Details about photos.</p>
        </section>
        <section id="videos" class="section">
            <h2>Videos</h2>
            <p>Details about videos.</p>
        </section>
        <section id="powerpoints" class="section">
            <h2>PowerPoints</h2>
            <p>Details about PowerPoints.</p>
        </section>
        <section id="flyers" class="section">
            <h2>Flyers</h2>
            <p>Details about flyers.</p>
        </section>
    </main>
</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #ececec;
}

header {
    background-color: #af007c;
    color: white;
    text-align: center;
    padding: 1em 0;
    font-family: 'Archer Medium', Arial, sans-serif;
}

nav {
    background-color: #c49c4d;
    padding: 1em;
}

nav ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    justify-content: space-around;
}

nav a {
    color: white;
    text-decoration: none;
    font-family: 'Archer Medium', Arial, sans-serif;
}

nav a:hover {
    text-decoration: underline;
}

main {
    padding: 1em;
    background-color: #c6c6c5;
}

.section {
    display: none;
}

.section.active {
    display: block;
}
function showSection(sectionId) {
    const sections = document.querySelectorAll('.section');
    sections.forEach(section => {
        if (section.id === sectionId) {
            section.classList.add('active');
        } else {
            section.classList.remove('active');
        }
    });
}
