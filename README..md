
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Personal Portfolio</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background: #f8fafc;
            color: #1e293b;
        }

        /* Navbar */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 8%;
            background: white;
            box-shadow: 0 2px 10px #00000010;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #2563eb;
        }

        nav a {
            text-decoration: none;
            color: #334155;
            margin-left: 22px;
        }

        nav a:hover {
            color: #2563eb;
        }

        /* Home */
        .home {
            min-height: 85vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 50px 8%;
            gap: 50px;
        }

        .home h1 {
            font-size: 48px;
            margin-bottom: 15px;
        }

        .home h1 span {
            color: #2563eb;
        }

        .home p {
            color: #64748b;
            line-height: 1.8;
            max-width: 550px;
        }

        .btn {
            display: inline-block;
            background: #2563eb;
            color: white;
            padding: 13px 25px;
            border-radius: 5px;
            text-decoration: none;
            margin-top: 20px;
        }

        .btn:hover {
            background: #1d4ed8;
        }

        .profile-img {
            width: 230px;
            height: 230px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #2563eb;
        }

        /* Sections */
        section {
            padding: 70px 8%;
        }

        h2 {
            text-align: center;
            font-size: 32px;
            margin-bottom: 35px;
        }

        .about {
            text-align: center;
            max-width: 750px;
            margin: auto;
            color: #64748b;
            line-height: 1.8;
        }

        /* Skills and Projects */
        .container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }

        .card {
            background: white;
            padding: 30px;
            border-radius: 8px;
            text-align: center;
            box-shadow: 0 3px 12px #00000010;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card h3 {
            color: #2563eb;
            margin-bottom: 12px;
        }

        .card p {
            color: #64748b;
            line-height: 1.6;
        }

        /* Contact */
        .contact {
            text-align: center;
        }

        .contact p {
            margin: 15px;
            color: #64748b;
        }

        footer {
            background: #1e293b;
            color: white;
            text-align: center;
            padding: 22px;
        }

        /* Mobile Responsive */
        @media(max-width: 768px) {
            header {
                flex-direction: column;
                gap: 18px;
            }

            nav a {
                margin: 5px;
                font-size: 13px;
            }

            .home {
                flex-direction: column-reverse;
                text-align: center;
            }

            .home h1 {
                font-size: 35px;
            }
        }
    </style>
</head>

<body>

    <!-- Navbar -->
    <header>
        <div class="logo">MyPortfolio</div>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <!-- Home Section -->
    <section class="home" id="home">

        <div>
            <h1>Hello, I'm <span>Your Name</span></h1>

            <h3>Web Developer</h3>

            <p>
                I am a passionate web developer.
                I create modern, responsive and
                user-friendly websites.
            </p>

            <a href="#contact" class="btn">Contact Me</a>
        </div>

        <img src="profile.jpg" alt="My Profile"
             class="profile-img">

    </section>

    <!-- About Section -->
    <section id="about">
        <h2>About Me</h2>

        <div class="about">
            <p>
                I am a dedicated and creative web developer
                who enjoys building websites and learning
                new technologies. I always try to improve
                my skills and create quality work.
            </p>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills">
        <h2>My Skills</h2>

        <div class="container">

            <div class="card">
                <h3>HTML</h3>
                <p>Website Structure</p>
            </div>

            <div class="card">
                <h3>CSS</h3>
                <p>Website Designing</p>
            </div>

            <div class="card">
                <h3>JavaScript</h3>
                <p>Website Functionality</p>
            </div>

            <div class="card">
                <h3>Bootstrap</h3>
                <p>Responsive Websites</p>
            </div>

        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects">
        <h2>My Projects</h2>

        <div class="container">

            <div class="card">
                <h3>Portfolio Website</h3>
                <p>A personal portfolio website.</p>
            </div>

            <div class="card">
                <h3>Landing Page</h3>
                <p>A modern and responsive landing page.</p>
            </div>

            <div class="card">
                <h3>Business Website</h3>
                <p>A professional business website.</p>
            </div>

        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <h2>Contact Me</h2>

        <p>Email: yourname@gmail.com</p>

        <p>Location: Your City, Pakistan</p>

        <a href="mailto:yourname@gmail.com" class="btn">
            Send Message
        </a>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 AbeehaMehak. All Rights Reserved.</p>
    </footer>

</body>
</html>
