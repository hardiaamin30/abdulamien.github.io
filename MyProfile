<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Abdul Hardia Amin - Software Engineer</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Courier New', monospace;
            line-height: 1.6;
            color: #00ff41;
            background: #0d1117;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Matrix Background Animation */
        .matrix-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            background: #0d1117;
        }

        .binary-rain {
            position: absolute;
            font-family: 'Courier New', monospace;
            font-size: 12px;
            color: rgba(0, 255, 65, 0.3);
            animation: fall linear infinite;
            white-space: nowrap;
        }

        @keyframes fall {
            0% {
                transform: translateY(-100vh);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh);
                opacity: 0;
            }
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            position: relative;
            background: radial-gradient(ellipse at center, rgba(0, 255, 65, 0.1) 0%, transparent 70%);
        }

        .hero-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
            position: relative;
            z-index: 2;
        }

        .hero-text h1 {
            font-size: 3.5rem;
            font-weight: 700;
            color: #00ff41;
            margin-bottom: 20px;
            line-height: 1.2;
            animation: glitch 2s infinite;
            text-shadow: 0 0 10px rgba(0, 255, 65, 0.5);
        }

        .hero-text .subtitle {
            font-size: 1.4rem;
            color: #58a6ff;
            margin-bottom: 30px;
            animation: typewriter 3s steps(40) 1s both;
            overflow: hidden;
            white-space: nowrap;
            border-right: 2px solid #00ff41;
        }

        .hero-text p {
            font-size: 1.1rem;
            color: #8b949e;
            margin-bottom: 40px;
            line-height: 1.8;
        }

        .terminal-prompt {
            background: rgba(13, 17, 23, 0.8);
            border: 1px solid #30363d;
            border-radius: 8px;
            padding: 20px;
            margin: 20px 0;
            font-family: 'Courier New', monospace;
        }

        .terminal-header {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid #30363d;
        }

        .terminal-dots {
            display: flex;
            gap: 5px;
        }

        .dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
        }

        .dot.red { background: #ff5f56; }
        .dot.yellow { background: #ffbd2e; }
        .dot.green { background: #27ca3f; }

        .terminal-content {
            color: #00ff41;
            font-size: 0.9rem;
        }

        .prompt-line {
            display: flex;
            align-items: center;
            margin: 5px 0;
        }

        .prompt {
            color: #58a6ff;
            margin-right: 10px;
        }

        .cta-buttons {
            display: flex;
            gap: 20px;
            margin-top: 30px;
        }

        .btn {
            padding: 15px 30px;
            border: 2px solid #00ff41;
            border-radius: 0;
            background: transparent;
            color: #00ff41;
            font-size: 1.1rem;
            font-weight: 600;
            text-decoration: none;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            font-family: 'Courier New', monospace;
        }

        .btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: rgba(0, 255, 65, 0.1);
            transition: left 0.3s ease;
        }

        .btn:hover::before {
            left: 0;
        }

        .btn:hover {
            box-shadow: 0 0 20px rgba(0, 255, 65, 0.5);
            transform: translateY(-2px);
        }

        .btn-primary {
            background: rgba(0, 255, 65, 0.1);
        }

        .hero-visual {
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
        }

        .code-editor {
            background: #161b22;
            border: 1px solid #30363d;
            border-radius: 8px;
            width: 100%;
            max-width: 500px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
        }

        .editor-header {
            background: #21262d;
            padding: 12px 20px;
            border-bottom: 1px solid #30363d;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .editor-tabs {
            display: flex;
            gap: 10px;
        }

        .tab {
            background: #161b22;
            padding: 6px 12px;
            border-radius: 4px;
            font-size: 0.85rem;
            color: #8b949e;
        }

        .tab.active {
            color: #00ff41;
            background: rgba(0, 255, 65, 0.1);
        }

        .editor-content {
            padding: 20px;
            font-family: 'Courier New', monospace;
            font-size: 0.85rem;
            line-height: 1.6;
        }

        .code-line {
            display: flex;
            align-items: center;
            margin: 3px 0;
        }

        .line-number {
            color: #6e7681;
            width: 30px;
            text-align: right;
            margin-right: 20px;
            user-select: none;
        }

        .keyword { color: #ff7b72; }
        .string { color: #a5d6ff; }
        .comment { color: #8b949e; font-style: italic; }
        .function { color: #d2a8ff; }
        .variable { color: #ffa657; }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            background: rgba(13, 17, 23, 0.95);
            backdrop-filter: blur(20px);
            z-index: 1000;
            border-bottom: 1px solid #30363d;
        }

        .nav-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: #00ff41;
            font-family: 'Courier New', monospace;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: #8b949e;
            font-weight: 500;
            transition: color 0.3s ease;
            position: relative;
            font-family: 'Courier New', monospace;
        }

        .nav-links a:hover {
            color: #00ff41;
        }

        .nav-links a::before {
            content: '> ';
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .nav-links a:hover::before {
            opacity: 1;
        }

        /* Sections */
        section {
            padding: 100px 0;
            position: relative;
        }

        .section-header {
            text-align: center;
            margin-bottom: 80px;
        }

        .section-header h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: #00ff41;
            font-family: 'Courier New', monospace;
        }

        .section-header h2::before {
            content: '<';
            color: #58a6ff;
        }

        .section-header h2::after {
            content: '/>';
            color: #58a6ff;
        }

        .section-header p {
            font-size: 1.2rem;
            color: #8b949e;
            max-width: 600px;
            margin: 0 auto;
        }

        /* Experience Section */
        .experience-grid {
            display: grid;
            gap: 40px;
        }

        .experience-item {
            background: rgba(22, 27, 34, 0.8);
            border: 1px solid #30363d;
            border-left: 4px solid #00ff41;
            border-radius: 8px;
            padding: 40px;
            transition: all 0.3s ease;
            position: relative;
        }

        .experience-item::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 2px;
            background: linear-gradient(90deg, #00ff41, transparent);
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .experience-item:hover::before {
            opacity: 1;
        }

        .experience-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 40px rgba(0, 255, 65, 0.1);
        }

        .experience-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 20px;
        }

        .experience-title h3 {
            font-size: 1.5rem;
            color: #00ff41;
            margin-bottom: 5px;
            font-family: 'Courier New', monospace;
        }

        .experience-title p {
            color: #58a6ff;
            font-weight: 600;
        }

        .experience-date {
            background: rgba(0, 255, 65, 0.1);
            color: #00ff41;
            padding: 8px 16px;
            border: 1px solid #00ff41;
            font-size: 0.9rem;
            font-family: 'Courier New', monospace;
        }

        .experience-description {
            color: #8b949e;
            line-height: 1.7;
        }

        .experience-description ul {
            list-style: none;
            margin-top: 15px;
        }

        .experience-description li {
            margin-bottom: 10px;
            position: relative;
            padding-left: 20px;
        }

        .experience-description li::before {
            content: '▶';
            color: #00ff41;
            position: absolute;
            left: 0;
        }

        /* Skills Section */
        .skills {
            background: radial-gradient(ellipse at center, rgba(0, 255, 65, 0.05) 0%, transparent 70%);
        }

        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }

        .skill-category {
            background: rgba(22, 27, 34, 0.8);
            border: 1px solid #30363d;
            border-radius: 8px;
            padding: 40px;
            text-align: center;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .skill-category::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: linear-gradient(45deg, #00ff41, #58a6ff, #00ff41);
            z-index: -1;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .skill-category:hover::before {
            opacity: 1;
        }

        .skill-category:hover {
            transform: translateY(-5px);
        }

        .skill-icon {
            font-size: 3rem;
            margin-bottom: 20px;
            color: #00ff41;
            text-shadow: 0 0 20px rgba(0, 255, 65, 0.5);
        }

        .skill-category h3 {
            margin-bottom: 20px;
            color: #00ff41;
            font-family: 'Courier New', monospace;
        }

        .skill-list {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
        }

        .skill-item {
            background: rgba(0, 255, 65, 0.1);
            border: 1px solid rgba(0, 255, 65, 0.3);
            padding: 8px 16px;
            font-size: 0.9rem;
            color: #00ff41;
            font-family: 'Courier New', monospace;
            transition: all 0.3s ease;
        }

        .skill-item:hover {
            background: rgba(0, 255, 65, 0.2);
            box-shadow: 0 0 10px rgba(0, 255, 65, 0.3);
        }

        /* Projects Section */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 40px;
        }

        .project-card {
            background: rgba(22, 27, 34, 0.8);
            border: 1px solid #30363d;
            border-radius: 8px;
            overflow: hidden;
            transition: all 0.3s ease;
            position: relative;
        }

        .project-card::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(45deg, rgba(0, 255, 65, 0.1), transparent);
            opacity: 0;
            transition: opacity 0.3s ease;
            pointer-events: none;
        }

        .project-card:hover::after {
            opacity: 1;
        }

        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0, 255, 65, 0.1);
            border-color: #00ff41;
        }

        .project-header {
            padding: 30px;
            border-bottom: 1px solid #30363d;
        }

        .project-icon {
            font-size: 2.5rem;
            color: #00ff41;
            margin-bottom: 15px;
            text-shadow: 0 0 20px rgba(0, 255, 65, 0.5);
        }

        .project-header h4 {
            color: #58a6ff;
            font-size: 0.9rem;
            margin-bottom: 5px;
            font-family: 'Courier New', monospace;
        }

        .project-header p {
            color: #8b949e;
            font-size: 0.85rem;
        }

        .project-content {
            padding: 30px;
        }

        .project-content h3 {
            margin-bottom: 15px;
            color: #00ff41;
            font-family: 'Courier New', monospace;
        }

        .project-content p {
            color: #8b949e;
            line-height: 1.6;
        }

        /* Contact Section */
        .contact {
            background: radial-gradient(ellipse at center, rgba(0, 255, 65, 0.1) 0%, transparent 70%);
        }

        .contact-content {
            text-align: center;
            max-width: 800px;
            margin: 0 auto;
        }

        .contact-content h2 {
            color: #00ff41;
            margin-bottom: 20px;
            font-family: 'Courier New', monospace;
        }

        .contact-content p {
            font-size: 1.2rem;
            margin-bottom: 40px;
            color: #8b949e;
        }

        .contact-terminal {
            background: rgba(13, 17, 23, 0.8);
            border: 1px solid #30363d;
            border-radius: 8px;
            padding: 30px;
            margin: 40px 0;
            text-align: left;
        }

        .contact-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }

        .contact-item {
            background: rgba(22, 27, 34, 0.8);
            border: 1px solid #30363d;
            border-radius: 8px;
            padding: 30px;
            transition: all 0.3s ease;
        }

        .contact-item:hover {
            border-color: #00ff41;
            box-shadow: 0 0 20px rgba(0, 255, 65, 0.1);
        }

        .contact-item h4 {
            margin-bottom: 10px;
            font-size: 1.1rem;
            color: #00ff41;
            font-family: 'Courier New', monospace;
        }

        .contact-item p {
            color: #8b949e;
        }

        /* Animations */
        @keyframes glitch {
            0% { text-shadow: 0 0 10px rgba(0, 255, 65, 0.5); }
            25% { text-shadow: -2px 0 rgba(255, 0, 0, 0.5), 2px 0 rgba(0, 255, 255, 0.5); }
            50% { text-shadow: 0 0 10px rgba(0, 255, 65, 0.5); }
            75% { text-shadow: 2px 0 rgba(255, 0, 0, 0.5), -2px 0 rgba(0, 255, 255, 0.5); }
            100% { text-shadow: 0 0 10px rgba(0, 255, 65, 0.5); }
        }

        @keyframes typewriter {
            0% { width: 0; }
            100% { width: 100%; }
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .hero-content {
                grid-template-columns: 1fr;
                text-align: center;
                gap: 40px;
            }

            .hero-text h1 {
                font-size: 2.5rem;
            }

            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }

            .nav-links {
                display: none;
            }

            .skills-grid,
            .projects-grid {
                grid-template-columns: 1fr;
            }

            .hero-text .subtitle {
                white-space: normal;
                border-right: none;
            }
        }

        /* Footer */
        footer {
            background: rgba(13, 17, 23, 0.95);
            border-top: 1px solid #30363d;
            color: #8b949e;
            text-align: center;
            padding: 40px 0;
        }

        footer p {
            font-family: 'Courier New', monospace;
        }

        /* Smooth Scroll */
        html {
            scroll-behavior: smooth;
        }
    </style>
</head>
<body>
    <!-- Matrix Background -->
    <div class="matrix-bg" id="matrixBg"></div>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="container">
            <div class="nav-content">
                <div class="logo">[ABDUL_HARDIA_AMIN]</div>
                <ul class="nav-links">
                    <li><a href="#home">HOME</a></li>
                    <li><a href="#experience">EXPERIENCE</a></li>
                    <li><a href="#skills">SKILLS</a></li>
                    <li><a href="#projects">PROJECTS</a></li>
                    <li><a href="#contact">CONTACT</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>ABDUL HARDIA AMIN</h1>
                    <p class="subtitle">Software Engineer & Data Scientist</p>
                    <p>Aspiring Software Engineer with a strong foundation in data analysis and backend development. Passionate about financial technology and committed to learning industry best practices in collaborative environments.</p>
                    
                    <div class="terminal-prompt">
                        <div class="terminal-header">
                            <div class="terminal-dots">
                                <div class="dot red"></div>
                                <div class="dot yellow"></div>
                                <div class="dot green"></div>
                            </div>
                        </div>
                        <div class="terminal-content">
                            <div class="prompt-line">
                                <span class="prompt">user@portfolio:~$</span>
                                <span>cat skills.txt</span>
                            </div>
                            <div class="prompt-line">
                                <span style="color: #8b949e;">Java | Python | SQL | Spring Framework</span>
                            </div>
                            <div class="prompt-line">
                                <span style="color: #8b949e;">Machine Learning | Data Analysis | FinTech</span>
                            </div>
                        </div>
                    </div>

                    <div class="cta-buttons">
                        <a href="#projects" class="btn btn-primary">VIEW_PROJECTS()</a>
                        <a href="#contact" class="btn btn-secondary">CONNECT()</a>
                    </div>
                </div>
                <div class="hero-visual">
                    <div class="code-editor">
                        <div class="editor-header">
                            <div class="editor-tabs">
                                <div class="tab active">Main.java</div>
                                <div class="tab">profile.py</div>
                                <div class="tab">skills.sql</div>
                            </div>
                            <div class="terminal-dots">
                                <div class="dot red"></div>
                                <div class="dot yellow"></div>
                                <div class="dot green"></div>
                            </div>
                        </div>
                        <div class="editor-content">
                            <div class="code-line">
                                <span class="line-number">1</span>
                                <span class="keyword">public class</span> <span class="function">SoftwareEngineer</span> {
                            </div>
                            <div class="code-line">
                                <span class="line-number">2</span>
                                <span style="margin-left: 20px;"><span class="keyword">private</span> <span class="variable">String</span> name;</span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">3</span>
                                <span style="margin-left: 20px;"><span class="keyword">private</span> <span class="variable">List&lt;String&gt;</span> skills;</span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">4</span>
                                <span style="margin-left: 20px;"></span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">5</span>
                                <span style="margin-left: 20px;"><span class="keyword">public</span> <span class="function">SoftwareEngineer</span>() {</span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">6</span>
                                <span style="margin-left: 40px;">this.name = <span class="string">"Abdul Hardia Amin"</span>;</span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">7</span>
                                <span style="margin-left: 40px;">this.skills = Arrays.asList(</span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">8</span>
                                <span style="margin-left: 60px;"><span class="string">"Java"</span>, <span class="string">"Python"</span>, <span class="string">"SQL"</span></span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">9</span>
                                <span style="margin-left: 40px;">);</span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">10</span>
                                <span style="margin-left: 20px;">}</span>
                            </div>
                            <div class="code-line">
                                <span class="line-number">11</span>
                                <span>}</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Experience Section -->
    <section id="experience">
        <div class="container">
            <div class="section-header">
                <h2>experience</h2>
                <p>Professional journey in software development and data science</p>
            </div>
            <div class="experience-grid">
                <div class="experience-item">
                    <div class="experience-header">
                        <div class="experience-title">
                            <h3>Future Leadership Digital and Global</h3>
                            <p>RevoU</p>
                        </div>
                        <div class="experience-date">2024</div>
                    </div>
                    <div class="experience-description">
                        <ul>
                            <li>Led a project team to develop and pitch a sustainable product business plan, focusing on market analysis and innovative growth strategies</li>
                            <li>Created and delivered interactive project presentations to an industry panel using web-based platforms like Replit.com</li>
                            <li>Applied software engineering principles to build scalable business solutions</li>
                        </ul>
                    </div>
                </div>
                <div class="experience-item">
                    <div class="experience-header">
                        <div class="experience-title">
                            <h3>Digital Marketing Specialist</h3>
                            <p>PT Bisa Artifisial Indonesia</p>
                        </div>
                        <div class="experience-date">2023</div>
                    </div>
                    <div class="experience-description">
                        <ul>
                            <li>Implemented an AI-driven customer behavior analysis for the Jakarta market, utilizing data processing techniques that improved research efficiency by 40%</li>
                            <li>Analyzed campaign performance data and collaborated with content creators to refine content strategy on Instagram and Shopee</li>
                            <li>Executed targeted email marketing campaigns, contributing to the establishment of partnerships with over 50 companies</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="skills">
        <div class="container">
            <div class="section-header">
                <h2>skills</h2>
                <p>Technical expertise in software engineering and data science</p>
            </div>
            <div class="skills-grid">
                <div class="skill-category">
                    <div class="skill-icon">💻</div>
                    <h3>Programming Languages</h3>
                    <div class="skill-list">
                        <span class="skill-item">Java</span>
                        <span class="skill-item">Python</span>
                        <span class="skill-item">SQL</span>
                    </div>
                </div>
                <div class="skill-category">
                    <div class="skill-icon">🛠️</div>
                    <h3>Tools & Frameworks</h3>
                    <div class="skill-list">
                        <span class="skill-item">Spring Framework</span>
                        <span class="skill-item">Git & GitHub</span>
                        <span class="skill-item">Replit.com</span>
                        <span class="skill-item">Tableau</span>
                        <span class="skill-item">Power BI</span>
                    </div>
                </div>
                <div
