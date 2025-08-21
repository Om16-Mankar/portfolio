# portfolio
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Om Keshav Mankar - Portfolio</title>
  <style>
    body { margin: 0; font-family: Arial, sans-serif; line-height: 1.6; }
    header { background: #222; color: #fff; padding: 20px; text-align: center; }
    header h1 { margin: 0; font-size: 2rem; }
    nav { margin-top: 10px; }
    nav a { color: #fff; margin: 0 15px; text-decoration: none; font-weight: bold; }
    nav a:hover { color: #f39c12; }
    section { padding: 40px 20px; max-width: 900px; margin: auto; }
    h2 { color: #222; margin-bottom: 20px; }
    .skills, .projects { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; }
    .card { border: 1px solid #ddd; border-radius: 8px; padding: 20px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); background: #fff; }
    footer { background: #222; color: #fff; text-align: center; padding: 20px; margin-top: 30px; }
    @media (max-width: 600px) {
      header h1 { font-size: 1.5rem; }
      nav a { display: block; margin: 10px 0; }
    }
  </style>
</head>
<body>
  <header>
    <h1>Om Keshav Mankar</h1>
    <p>Electronics & Telecommunication Engineer | Web Developer | IoT Enthusiast</p>
    <nav>
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section id="about">
    <h2>About Me</h2>
    <p>Hello! I’m Om, an Electronics and Telecommunication Engineering student passionate about technology, IoT, cloud computing, and web development. I enjoy creating projects that solve real-world problems and continuously learning new technologies.</p>
  </section>

  <section id="skills">
    <h2>Skills</h2>
    <div class="skills">
      <div class="card">HTML, CSS, JavaScript</div>
      <div class="card">C, C++, Python</div>
      <div class="card">IoT & Cloud Computing</div>
      <div class="card">Embedded Systems & Microcontrollers</div>
      <div class="card">SQL & Database Management</div>
    </div>
  </section>

  <section id="projects">
    <h2>Projects</h2>
    <div class="projects">
      <div class="card">
        <h3>Smart Attendance System</h3>
        <p>A system using face recognition and IoT for automated attendance tracking.</p>
      </div>
      <div class="card">
        <h3>Water Pollution Monitoring RC Boat</h3>
        <p>IoT-enabled RC boat for real-time monitoring of water quality.</p>
      </div>
      <div class="card">
        <h3>Cybersecurity Awareness Portal</h3>
        <p>A web platform for spreading awareness and providing resources on cybersecurity.</p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact</h2>
    <p>Email: <a href="mailto:om.mankar@example.com">om.mankar@example.com</a></p>
    <p>Phone: +91-9876543210</p>
    <p>GitHub: <a href="https://github.com/" target="_blank">github.com/yourprofile</a></p>
    <p>LinkedIn: <a href="https://linkedin.com/in/" target="_blank">linkedin.com/in/yourprofile</a></p>
  </section>

  <footer>
    <p>© 2025 Om Keshav Mankar | Portfolio</p>
  </footer>
</body>
</html>
