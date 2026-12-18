Ex-09- Event Registration using Figma

AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:

Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using the Anima plugin.

CODE:
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TechFest 2026 - Event Registration</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header class="hero">
    <nav class="nav">
      <span class="logo">TechFest<span>26</span></span>
      <a href="#register" class="btn btn-small">Register</a>
    </nav>
    <div class="hero-content">
      <h1>TechFest 2026</h1>
      <p>Workshops, hackathons and talks. Reserve your seat today.</p>
      <p class="meta">📅 15 January 2027 &nbsp;|&nbsp; 📍 Main Auditorium, Chennai</p>
      <a href="#register" class="btn">Register Now</a>
    </div>
  </header>

  <main>
    <section class="events">
      <h2>Featured Events</h2>
      <div class="cards">
        <article class="card"><h3>Hackathon</h3><p>24-hour coding challenge.</p></article>
        <article class="card"><h3>UI/UX Workshop</h3><p>Hands-on Figma design session.</p></article>
        <article class="card"><h3>Tech Talks</h3><p>Industry speakers and demos.</p></article>
      </div>
    </section>

    <section id="register" class="register">
      <h2>Event Registration</h2>
      <form id="regForm" novalidate>
        <label>Full Name
          <input type="text" id="name" placeholder="Your name" required />
          <small class="error" id="nameErr"></small>
        </label>
        <label>Email
          <input type="email" id="email" placeholder="you@example.com" required />
          <small class="error" id="emailErr"></small>
        </label>
        <label>Phone
          <input type="tel" id="phone" placeholder="10-digit mobile number" required />
          <small class="error" id="phoneErr"></small>
        </label>
        <label>College / Organization
          <input type="text" id="college" placeholder="Your college" required />
          <small class="error" id="collegeErr"></small>
        </label>
        <label>Event
          <select id="event" required>
            <option value="">-- Select event --</option>
            <option>Hackathon</option>
            <option>UI/UX Workshop</option>
            <option>Tech Talks</option>
          </select>
          <small class="error" id="eventErr"></small>
        </label>
        <button type="submit" class="btn">Submit Registration</button>
      </form>
      <div id="success" class="success hidden"></div>
    </section>

    <section class="list-section">
      <h2>Registered Participants</h2>
      <div class="table-wrap">
        <table>
          <thead><tr><th>#</th><th>Name</th><th>Email</th><th>Event</th></tr></thead>
          <tbody id="tableBody"></tbody>
        </table>
      </div>
      <p id="emptyMsg" class="empty">No registrations yet.</p>
    </section>
  </main>

  <footer><p>© 2026 TechFest. Designed in Figma, built with HTML, CSS and JS.</p></footer>
  <script src="script.js"></script>
</body>
</html>

OUTPUT:
<img width="1920" height="952" alt="Screenshot 2026-12-18 175219" src="https://github.com/user-attachments/assets/4b8be782-f10b-47f3-8178-157b6e77dad4" />
<img width="1920" height="1043" alt="Screenshot 2026-12-18 175231" src="https://github.com/user-attachments/assets/a9044255-6304-4af6-ad00-c781722bd4f4" />

RESULT:

The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
