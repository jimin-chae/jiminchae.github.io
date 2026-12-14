## JiminChae

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Jimin Chae | Data Analyst</title>
<meta name="description" content="Portfolio of Jimin Chae, Data Analyst in foodservice distribution and M.S. Data Science student.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d1117;
    --surface: #161b22;
    --text: #e6edf3;
    --muted: #8b949e;
    --line: #30363d;
    --accent: #58a6ff;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: "Inter", system-ui, sans-serif;
    line-height: 1.65;
    font-size: 16px;
  }
  a { color: var(--accent); text-decoration: none; }
  a:hover { text-decoration: underline; }
  main { max-width: 760px; margin: 0 auto; padding: 64px 24px 40px; }

  /* Header */
  .profile { display: flex; align-items: center; gap: 24px; margin-bottom: 28px; }
  .avatar {
    width: 112px; height: 112px; border-radius: 50%; flex-shrink: 0;
    object-fit: cover; border: 2px solid var(--line); background: var(--surface);
  }
  h1 { font-size: 2.1rem; font-weight: 700; letter-spacing: -.02em; line-height: 1.2; }
  .role { color: var(--muted); margin-top: 4px; }

  .intro p { margin-bottom: 12px; color: #c9d1d9; }

  .links { display: flex; flex-wrap: wrap; gap: 10px; margin: 22px 0 8px; }
  .links a {
    display: inline-block; padding: 7px 14px; font-size: .9rem; font-weight: 500;
    border: 1px solid var(--line); border-radius: 8px; color: var(--text);
    background: var(--surface);
  }
  .links a:hover { border-color: var(--accent); color: var(--accent); text-decoration: none; }
  .links a.resume { background: var(--accent); border-color: var(--accent); color: #0d1117; }
  .links a.resume:hover { opacity: .9; color: #0d1117; }

  /* Sections */
  h2 {
    font-size: 1.35rem; font-weight: 600; margin: 56px 0 4px;
    padding-bottom: 10px; border-bottom: 1px solid var(--line);
  }

  /* Projects */
  .project { padding: 32px 0; border-bottom: 1px solid var(--line); }
  .project:last-child { border-bottom: none; }
  .project h3 { font-size: 1.15rem; font-weight: 600; margin-bottom: 8px; }
  .project p { color: #c9d1d9; margin-bottom: 10px; }
  .project ul { padding-left: 20px; color: #c9d1d9; margin-bottom: 12px; }
  .project li { margin-bottom: 4px; }
  .tags { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 12px; }
  .tags span {
    font-size: .78rem; padding: 3px 10px; border-radius: 999px;
    background: var(--surface); border: 1px solid var(--line); color: var(--muted);
  }
  .project-links { display: flex; gap: 18px; font-size: .92rem; font-weight: 500; margin-bottom: 16px; }
  .project img {
    width: 100%; border-radius: 10px; border: 1px solid var(--line); display: block;
  }

  /* Education */
  .edu { padding: 18px 0; border-bottom: 1px solid var(--line); display: flex; justify-content: space-between; gap: 16px; }
  .edu:last-child { border-bottom: none; }
  .edu strong { font-weight: 600; }
  .edu .school { color: var(--muted); font-size: .94rem; }
  .edu .status { color: var(--muted); font-size: .88rem; white-space: nowrap; }

  footer {
    max-width: 760px; margin: 0 auto; padding: 24px; text-align: center;
    color: var(--muted); font-size: .85rem; border-top: 1px solid var(--line);
  }

  @media (max-width: 560px) {
    .profile { flex-direction: column; align-items: flex-start; }
    .edu { flex-direction: column; gap: 2px; }
  }
</style>
</head>
<body>
<main>

  <!-- ========== HEADER ========== -->
  <header>
    <div class="profile">
      <!-- Put your photo at assets/profile.jpg (or change the path) -->
      <img class="avatar" src="assets/profile.jpg" alt="Jimin Chae">
      <div>
        <h1>Jimin Chae</h1>
        <div class="role">Data Analyst · Omaha, Nebraska</div>
      </div>
    </div>

    <div class="intro">
      <p>Data Analyst at <strong>Performance Food Group</strong> (Performance Foodservice – Kearney), using data to support operations and supply chain decisions in foodservice distribution.</p>
      <p>Currently pursuing an <strong>M.S. in Data Science</strong> at the University of Nebraska Omaha. Background in Supply Chain Management.</p>
    </div>

    <div class="links">
      <a href="mailto:askcyj0730@gmail.com">Email</a>
      <a href="https://www.linkedin.com/in/jimin-chae" target="_blank" rel="noopener">LinkedIn</a>
      <a href="https://github.com/jimin-chae" target="_blank" rel="noopener">GitHub</a>
      <a href="https://sites.google.com/view/jimin-chae0730/home" target="_blank" rel="noopener">Website</a>
      <!-- Put your resume at assets/resume.pdf -->
      <a class="resume" href="assets/resume.pdf" target="_blank" rel="noopener">Resume</a>
    </div>
  </header>

  <!-- ========== PROJECTS ========== -->
  <h2>Selected Projects</h2>

  <!-- Copy this whole <article> block for each project -->
  <article class="project">
    <h3>Project Title One</h3>
    <p>One or two sentences on the problem and why it mattered.</p>
    <ul>
      <li>What data you used and how you prepared it</li>
      <li>Method or model you applied</li>
      <li>Result, ideally with a number (e.g. "cut forecast error by X%")</li>
    </ul>
    <div class="tags"><span>Python</span><span>Pandas</span><span>scikit-learn</span></div>
    <div class="project-links">
      <a href="#">Code</a>
      <a href="#">Report</a>
    </div>
    <!-- Optional preview image: <img src="assets/project1.png" alt="Project One preview"> -->
  </article>

  <article class="project">
    <h3>Project Title Two</h3>
    <p>One or two sentences on the problem and why it mattered.</p>
    <ul>
      <li>What data you used and how you prepared it</li>
      <li>Method or analysis</li>
      <li>Key finding or business impact</li>
    </ul>
    <div class="tags"><span>SQL</span><span>Power BI</span></div>
    <div class="project-links">
      <a href="#">Dashboard</a>
      <a href="#">Code</a>
    </div>
  </article>

  <article class="project">
    <h3>Project Title Three</h3>
    <p>One or two sentences on the problem and why it mattered.</p>
    <ul>
      <li>What data you used and how you prepared it</li>
      <li>Method or analysis</li>
      <li>Key finding or business impact</li>
    </ul>
    <div class="tags"><span>R</span><span>Tableau</span></div>
    <div class="project-links">
      <a href="#">Tableau Public</a>
    </div>
  </article>

  <!-- ========== EDUCATION ========== -->
  <h2>Education</h2>
  <div class="edu">
    <div>
      <strong>M.S. Data Science</strong>
      <div class="school">University of Nebraska Omaha</div>
    </div>
    <div class="status">In progress</div>
  </div>
  <div class="edu">
    <div>
      <strong>B.B.A. Business Administration, Supply Chain Management</strong>
      <div class="school">University of Nebraska Kearney</div>
    </div>
    <div class="status">Completed</div>
  </div>

</main>

<footer>
  © <span id="y"></span> Jimin Chae · Hosted on GitHub Pages
</footer>

<script>
  document.getElementById("y").textContent = new Date().getFullYear();
  // Hide the avatar if no photo has been added yet
  document.querySelector(".avatar").addEventListener("error", e => e.target.style.display = "none");
</script>
</body>
</html>
