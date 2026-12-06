<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090d20">
<title>Vigaspal Ganesh Wankhade | Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #090d20;
    color: #fff;
    line-height: 1.6;
}

header {
    position: sticky;
    top: 0;
    z-index: 1000;
    background: rgba(9, 13, 32, 0.95);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(255,255,255,0.08);
}

nav {
    max-width: 1100px;
    margin: auto;
    padding: 18px 22px;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    font-size: 21px;
    font-weight: bold;
    color: #a78bfa;
}

.nav-links {
    display: flex;
    gap: 25px;
    list-style: none;
}

.nav-links a {
    text-decoration: none;
    color: #ddd;
    font-size: 14px;
    transition: 0.3s;
}

.nav-links a:hover {
    color: #a78bfa;
}

.menu-btn {
    display: none;
    background: none;
    border: none;
    color: white;
    font-size: 27px;
    cursor: pointer;
}

section {
    max-width: 1100px;
    margin: auto;
    padding: 85px 22px;
}

.hero {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
}

.hero h1 {
    font-size: clamp(36px, 7vw, 65px);
    line-height: 1.15;
    margin-bottom: 18px;
}

.gradient-text {
    background: linear-gradient(90deg, #a78bfa, #60a5fa);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
}

.hero p {
    color: #b9bfd2;
    font-size: 18px;
    max-width: 650px;
    margin-bottom: 28px;
}

.btn {
    display: inline-block;
    padding: 12px 24px;
    border-radius: 30px;
    background: linear-gradient(90deg, #7c3aed, #4f46e5);
    color: white;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 25px rgba(124,58,237,0.3);
}

.section-title {
    font-size: 32px;
    margin-bottom: 30px;
}

.section-title span {
    color: #a78bfa;
}

.card {
    background: linear-gradient(145deg, #151b35, #10152b);
    border: 1px solid rgba(167,139,250,0.15);
    border-radius: 18px;
    padding: 25px;
    margin-bottom: 20px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
    border-color: #8b5cf6;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

.card h3 {
    color: #c4b5fd;
    margin-bottom: 10px;
    font-size: 21px;
}

.card p {
    color: #c0c5d6;
    margin: 5px 0;
}

.about-text {
    color: #c0c5d6;
    font-size: 17px;
}

.academic-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 18px;
}

.academic-item {
    background: rgba(255,255,255,0.045);
    padding: 15px;
    border-radius: 12px;
    overflow-wrap: anywhere;
}

.academic-item small {
    display: block;
    color: #9ca3af;
    margin-bottom: 5px;
}

.academic-item strong {
    color: #fff;
    font-size: 16px;
}

.marks {
    font-size: 38px;
    font-weight: bold;
    color: #a78bfa;
    margin: 12px 0;
}

.interest-grid,
.project-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px;
}

.interest-card {
    background: #151b35;
    padding: 25px;
    border-radius: 16px;
    border: 1px solid rgba(167,139,250,0.15);
}

.interest-card h3 {
    color: #c4b5fd;
    margin-bottom: 8px;
}

.interest-card p {
    color: #b9bfd2;
}

.contact-card {
    text-align: center;
}

.contact-card p {
    margin-bottom: 20px;
    color: #c0c5d6;
    overflow-wrap: anywhere;
}

footer {
    text-align: center;
    padding: 25px 15px;
    border-top: 1px solid rgba(255,255,255,0.08);
    color: #9299ae;
    font-size: 14px;
}

.reveal {
    opacity: 0;
    transform: translateY(25px);
    transition: opacity 0.7s ease, transform 0.7s ease;
}

.reveal.show {
    opacity: 1;
    transform: translateY(0);
}

@media (max-width: 700px) {
    .menu-btn {
        display: block;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 65px;
        left: 0;
        width: 100%;
        flex-direction: column;
        gap: 0;
        background: #10152b;
        padding: 10px 22px 18px;
    }

    .nav-links.active {
        display: flex;
    }

    .nav-links li {
        padding: 10px 0;
    }

    .hero {
        min-height: 75vh;
    }

    section {
        padding: 65px 20px;
    }

    .interest-grid,
    .project-grid,
    .academic-grid {
        grid-template-columns: 1fr;
    }

    .section-title {
        font-size: 28px;
    }
}
</style>
</head>

<body>

<header>
<nav>
    <div class="logo">VGW.</div>

    <button class="menu-btn" id="menuBtn"
        aria-label="Toggle navigation" aria-expanded="false">☰</button>

    <ul class="nav-links" id="navLinks">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#education">Education</a></li>
        <li><a href="#interests">Interests</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
    </ul>
</nav>
</header>

<!-- HOME SECTION -->
<section class="hero" id="home">
    <h1>Hello, I'm<br>
        <span class="gradient-text">Vigaspal Ganesh Wankhade</span>
    </h1>

    <p>
        11th Standard Student | Technology Enthusiast |
        Interested in AI and IoT Projects
    </p>

    <a href="#about" class="btn">Explore My Portfolio</a>
</section>

<!-- ABOUT SECTION -->
<section id="about" class="reveal">
    <h2 class="section-title">About <span>Me</span></h2>

    <div class="card">
        <p class="about-text">
            Hello! My name is Vigaspal Ganesh Wankhade.
            I am a student currently studying in 11th Standard
            at Modern College of Arts, Science and Commerce,
            Shivajinagar, Pune.
            <br><br>
            I enjoy reading books and creating new IoT projects
            using Artificial Intelligence. I am interested in
            learning new technologies, developing creative ideas,
            and improving my technical skills.
        </p>
    </div>
</section>

<!-- EDUCATION SECTION -->
<section id="education" class="reveal">
    <h2 class="section-title">My <span>Education</span></h2>

    <!-- 10th Standard Academic Details -->
    <div class="card">
        <h3>10th Standard – Academic Details</h3>

        <div class="marks">85.40%</div>

        <div class="academic-grid">
            <div class="academic-item">
                <small>School Name</small>
                <strong>Sahakar Vidya Mandhir, Jalgaon Jamod</strong>
            </div>

            <div class="academic-item">
                <small>Board</small>
                <strong>Maharashtra State Board</strong>
            </div>

            <div class="academic-item">
                <small>Passing Year</small>
                <strong>2025–2026</strong>
            </div>

            <div class="academic-item">
                <small>Marks Format</small>
                <strong>Percentage</strong>
            </div>
        </div>
    </div>

    <!-- Current Education -->
    <div class="card">
        <h3>11th Standard – Current Education</h3>
        <p><strong>College:</strong> Modern College of Arts, Science and Commerce</p>
        <p><strong>Location:</strong> Shivajinagar, Pune</p>
        <p><strong>City:</strong> Pune, Maharashtra</p>
        <p><strong>Status:</strong> Currently Studying</p>
    </div>
</section>

<!-- INTERESTS SECTION -->
<section id="interests" class="reveal">
    <h2 class="section-title">My <span>Interests</span></h2>

    <div class="interest-grid">
        <div class="interest-card">
            <h3>📚 Reading Books</h3>
            <p>
                I enjoy reading books and discovering
                new ideas and knowledge.
            </p>
        </div>

        <div class="interest-card">
            <h3>🤖 IoT Projects</h3>
            <p>
                I enjoy creating innovative IoT projects
                and experimenting with new technologies.
            </p>
        </div>

        <div class="interest-card">
            <h3>💡 Artificial Intelligence</h3>
            <p>
                I am interested in using AI tools to
                learn, create, and solve problems.
            </p>
        </div>

        <div class="interest-card">
            <h3>💻 Technology</h3>
            <p>
                I like exploring technology and learning
                new technical skills.
            </p>
        </div>
    </div>
</section>

<!-- PROJECTS SECTION -->
<section id="projects" class="reveal">
    <h2 class="section-title">My <span>Projects</span></h2>

    <div class="project-grid">
        <div class="card">
            <h3>IoT Projects</h3>
            <p>
                Creating and experimenting with IoT-based
                projects using electronics and AI tools.
            </p>
        </div>

        <div class="card">
            <h3>Web Development</h3>
            <p>
                Learning HTML, CSS and JavaScript to
                create useful and attractive websites.
            </p>
        </div>
    </div>
</section>

<!-- CONTACT SECTION -->
<section id="contact" class="reveal">
    <h2 class="section-title">Contact <span>Me</span></h2>

    <div class="card contact-card">
        <p>
            Thank you for visiting my portfolio!
            Feel free to contact me through email.
        </p>

        <a class="btn"
           href="mailto:tottochan.library@gmail.com">
            Send Me an Email
        </a>

        <p style="margin-top:20px;">
            tottochan.library@gmail.com
        </p>
    </div>
</section>

<footer>
    <p>© <span id="year"></span> Vigaspal Ganesh Wankhade.</p>
    <p>Designed with passion and creativity.</p>
</footer>

<script>
// Mobile navigation
const menuBtn = document.getElementById("menuBtn");
const navLinks = document.getElementById("navLinks");

menuBtn.addEventListener("click", () => {
    navLinks.classList.toggle("active");

    const isOpen = navLinks.classList.contains("active");
    menuBtn.setAttribute("aria-expanded", isOpen);
    menuBtn.textContent = isOpen ? "✕" : "☰";
});

// Close menu after clicking a navigation link
document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
        navLinks.classList.remove("active");
        menuBtn.setAttribute("aria-expanded", "false");
        menuBtn.textContent = "☰";
    });
});

// Automatic copyright year
document.getElementById("year").textContent =
    new Date().getFullYear();

// Scroll reveal animation
const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.classList.add("show");
        }
    });
}, { threshold: 0.12 });

document.querySelectorAll(".reveal").forEach(element => {
    observer.observe(element);
});
</script>

</body>
</html>
