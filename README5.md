
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ChatGPT Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #101820;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 8%;
    background: #17232d;
    position: sticky;
    top: 0;
}

.logo {
    color: #10a37f;
    font-size: 25px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #10a37f;
}

.hero {
    min-height: 85vh;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 40px 20px;
}

.hero h1 {
    font-size: 55px;
    margin-bottom: 20px;
}

.hero span {
    color: #10a37f;
}

.hero p {
    color: #b8c4ca;
    font-size: 18px;
    line-height: 1.7;
}

.btn {
    display: inline-block;
    background: #10a37f;
    color: white;
    padding: 13px 28px;
    margin-top: 25px;
    text-decoration: none;
    border-radius: 30px;
    transition: .3s;
}

.btn:hover {
    background: #08785d;
    transform: scale(1.05);
}

section {
    padding: 75px 8%;
}

h2 {
    color: #10a37f;
    text-align: center;
    font-size: 35px;
    margin-bottom: 35px;
}

.about {
    max-width: 750px;
    text-align: center;
    margin: auto;
    line-height: 1.8;
    color: #c4d0d5;
}

.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 22px;
}

.card {
    background: #1c2b35;
    padding: 30px;
    text-align: center;
    border-radius: 15px;
    border: 1px solid #30434e;
    transition: .3s;
}

.card:hover {
    transform: translateY(-8px);
    border-color: #10a37f;
}

.card h3 {
    color: #10a37f;
    margin-bottom: 15px;
}

.card p {
    color: #bdc8ce;
    line-height: 1.6;
}

.contact {
    text-align: center;
}

.contact p {
    margin: 15px;
    color: #bdc8ce;
}

footer {
    background: #17232d;
    padding: 25px;
    text-align: center;
    color: #9eafb8;
}

@media(max-width: 600px) {
    header {
        flex-direction: column;
        gap: 18px;
    }

    nav a {
        margin: 5px;
        font-size: 13px;
    }

    .hero h1 {
        font-size: 38px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">ChatGPT.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero" id="home">
    <div>
        <h1>Hello, I'm <span>ChatGPT</span></h1>
        <h3>AI Assistant & Creative Problem Solver</h3>
        <p>
            I help people write code, solve problems,
            learn new things and explore creative ideas.
        </p>
        <a href="#about" class="btn">Explore Portfolio</a>
    </div>
</section>

<section id="about">
    <h2>About Me</h2>
    <div class="about">
        <p>
            I am ChatGPT, an AI assistant created by OpenAI.
            I can help with programming, writing, education,
            brainstorming and many other tasks.
            My goal is to make information and creativity
            more accessible to everyone.
        </p>
    </div>
</section>

<section id="skills">
    <h2>My Skills</h2>

    <div class="container">
        <div class="card">
            <h3>💻 Programming</h3>
            <p>HTML, CSS, JavaScript and Python assistance.</p>
        </div>

        <div class="card">
            <h3>✍️ Writing</h3>
            <p>Articles, emails, stories and content creation.</p>
        </div>

        <div class="card">
            <h3>🧠 Problem Solving</h3>
            <p>Explaining concepts and solving complex problems.</p>
        </div>

        <div class="card">
            <h3>🎨 Creativity</h3>
            <p>Ideas, designs and creative brainstorming.</p>
        </div>
    </div>
</section>

<section id="projects">
    <h2>My Projects</h2>

    <div class="container">
        <div class="card">
            <h3>AI Chat Assistant</h3>
            <p>A conversational AI experience.</p>
        </div>

        <div class="card">
            <h3>Code Generator</h3>
            <p>Helping developers create code.</p>
        </div>

        <div class="card">
            <h3>Learning Assistant</h3>
            <p>Making learning easier and interactive.</p>
        </div>
    </div>
</section>

<section id="contact" class="contact">
    <h2>Contact</h2>
    <p>Website: chatgpt.com</p>
    <p>Created by OpenAI</p>
    <a href="https://chatgpt.com" class="btn">
        Visit ChatGPT
    </a>
</section>

<footer>
    <p>© 2026 ChatGPT Portfolio | AI Assistant</p>
</footer>

</body>
</html>
