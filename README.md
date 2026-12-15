# Ex08 Event Registration Web Application
## Date: 10/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Fieldwork Design Day</title>
  <style>
    :root {
      color-scheme: light;
      --canvas: #f7f6ef;
      --white: #fff;
      --ink: #23221f;
      --muted: #55594f;
      --line: #d9dad0;
      --lime: #d9f77a;
      --dark: #252820;
      --soft: #eef1e5;
      --shadow: 0 6px 22px rgb(41 49 31 / 8%);
      --gutter: clamp(20px, 5.625vw, 72px);
      font-family: Inter, system-ui, sans-serif;
    }

    * { box-sizing: border-box; }
    body { margin: 0; background: var(--canvas); color: var(--ink); }
    [hidden] { display: none !important; }
    a { color: inherit; }
    h1, h2, p, ol { margin: 0; }
    h1, h2 { line-height: 1.06; letter-spacing: -.045em; }
    h1 { font-size: clamp(2.25rem, 5vw, 3.25rem); }
    h2 { font-size: 1.5rem; }
    p { line-height: 1.5; }
    :focus-visible { outline: 3px solid #416000; outline-offset: 4px; }

    .shell { width: min(100%, 1280px); margin-inline: auto; padding-inline: var(--gutter); }
    .sitebar { border-bottom: 1px solid var(--line); }
    .sitebar .shell, footer .shell {
      display: flex; align-items: center; justify-content: space-between;
      gap: 12px; padding-block: 14px;
    }
    .wordmark {
      display: inline-flex; align-items: center; gap: 7px;
      font-size: 1.3rem; font-weight: 800; letter-spacing: -.05em; text-decoration: none;
    }
    .wordmark span { font-size: 1.5rem; }
    .eyebrow {
      font-size: .6875rem; line-height: 1.45; font-weight: 750;
      letter-spacing: .11em; text-transform: uppercase; color: var(--muted);
    }
    .small { font-size: .8125rem; color: var(--muted); }
    .lead { font-size: clamp(.9375rem, 2vw, 1.1875rem); color: var(--muted); }
    .screen { padding-block: 32px 40px; }
    .stack { display: grid; gap: 12px; }
    .button {
      display: inline-flex; align-items: center; justify-content: center; gap: 10px;
      width: fit-content; min-height: 44px; padding: 11px 18px; border: 1px solid transparent;
      border-radius: 8px; background: var(--lime); color: var(--ink);
      font: inherit; font-size: .875rem; font-weight: 700; text-decoration: none; cursor: pointer;
    }
    .button:hover { background: #cbe968; }
    .button.secondary { background: var(--white); border-color: var(--line); }
    .button.secondary:hover { background: var(--soft); }
    .button.full { width: 100%; }

    .hero {
      display: grid; grid-template-columns: repeat(2, minmax(0, 1fr));
      align-items: center; gap: 24px; margin-bottom: 28px;
    }
    .hero h1 { font-size: clamp(2.875rem, 7vw, 4.625rem); line-height: .98; }
    .hero .lead { max-width: 29rem; }
    .pill { width: fit-content; padding: 6px 10px; border-radius: 5px; background: var(--soft); }
    .actions { display: flex; flex-wrap: wrap; gap: 14px; align-items: center; }
    .poster {
      position: relative; isolation: isolate; overflow: hidden;
      display: grid; align-content: space-between; min-height: 368px; padding: 26px;
      border-radius: 14px; background: var(--dark); color: var(--canvas);
    }
    .poster svg { position: absolute; inset: 0; width: 100%; height: 100%; z-index: -1; }
    .poster-index { display: flex; justify-content: space-between; gap: 8px; }
    .poster .eyebrow { color: var(--lime); }
    .poster-title {
      margin-bottom: 6px; font-weight: 800; line-height: .98;
      letter-spacing: -.055em; font-size: clamp(2rem, 4vw, 3rem);
    }
    .facts, .agenda {
      display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 14px;
    }
    .facts { padding: 18px; background: var(--white); border: 1px solid var(--line); border-radius: 12px; }
    .fact { display: grid; grid-template-columns: auto minmax(0, 1fr); align-items: start; gap: 10px; }
    .fact strong { display: block; font-size: .875rem; margin-block: 3px; }
    .icon {
      display: grid; place-items: center; width: 36px; height: 36px;
      border-radius: 8px; background: var(--soft); flex: none;
    }
    .icon svg { width: 19px; height: 19px; fill: none; stroke: currentColor; stroke-width: 1.7; }
    .program { margin-top: 32px; }
    .program h2 { font-size: 2rem; }
    .agenda { padding: 0; list-style: none; }
    .agenda li { padding: 15px; border-radius: 10px; background: var(--soft); }
    .agenda strong { display: block; margin-block: 4px; }

    .back { display: inline-block; width: fit-content; margin-bottom: 22px; font-size: .875rem; font-weight: 700; }
    .columns { display: grid; grid-template-columns: 7fr 5fr; align-items: start; gap: 24px; margin-top: 22px; }
    .card, .summary { padding: 24px; border-radius: 12px; }
    .card { border: 1px solid var(--line); background: var(--white); box-shadow: var(--shadow); }
    .summary { background: var(--soft); }
    .summary .icon { background: var(--canvas); }
    .names { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
    label { display: grid; gap: 5px; font-size: .875rem; font-weight: 650; }
    input {
      width: 100%; min-height: 44px; padding: 10px 12px; border: 1px solid #858b7c;
      border-radius: 7px; background: var(--canvas); color: var(--ink); font: inherit;
      font-size: 1rem; font-weight: 400;
    }
    input::placeholder { color: var(--muted); }
    hr { width: 100%; margin: 0; border: 0; border-top: 1px solid var(--line); }
    .between { display: flex; justify-content: space-between; align-items: center; gap: 12px; }
    .confirmation { width: min(100%, 660px); margin-inline: auto; padding: 32px; }
    .confirmation .message { justify-items: center; text-align: center; }
    .success {
      display: grid; place-items: center; width: 50px; height: 50px;
      border-radius: 50%; background: var(--lime); font-size: 1.5rem;
    }
    .pass-details { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
    .confirmation > .button { justify-self: center; }
    footer { border-top: 1px solid var(--line); }

    @media (max-width: 760px) {
      .hero, .facts, .agenda, .columns, .names, .pass-details { grid-template-columns: 1fr; }
      .poster { min-height: 235px; padding: 18px; }
      .screen { padding-block: 24px 30px; }
      .card, .summary, .confirmation { padding: 18px 16px; }
      .confirmation > .button { width: 100%; }
    }
  </style>
</head>
<body>
  <!-- Shared icons -->
  <svg xmlns="http://www.w3.org/2000/svg" width="0" height="0"
       style="position:absolute" aria-hidden="true">
    <symbol id="calendar" viewBox="0 0 24 24">
      <rect x="4" y="5" width="16" height="15" rx="2"/>
      <path d="M8 3v5m8-5v5M4 10h16"/>
    </symbol>
    <symbol id="pin" viewBox="0 0 24 24">
      <path d="M19 10c0 5-7 10-7 10S5 15 5 10a7 7 0 1 1 14 0Z"/>
      <circle cx="12" cy="10" r="2.2"/>
    </symbol>
    <symbol id="ticket" viewBox="0 0 24 24">
      <path d="M3 6h18v4a2 2 0 0 0 0 4v4H3v-4a2 2 0 0 0 0-4V6Zm12 0v3m0 2v2m0 2v3"/>
    </symbol>
  </svg>

  <header class="sitebar">
    <div class="shell">
      <a class="wordmark" href="#event"><span aria-hidden="true">✳</span>fieldwork.</a>
      <a id="header-register" href="#register" class="button secondary">Register</a>
      <span id="header-label" class="eyebrow" hidden>Design Day 2026</span>
    </div>
  </header>

  <main class="shell">
    <section id="event" class="screen" aria-labelledby="event-title">
      <div class="hero">
        <div class="stack">
          <p class="pill eyebrow">The 2026 edition / Oakland</p>
          <h1 id="event-title" tabindex="-1">Fieldwork<br>Design Day</h1>
          <p class="lead">A day for curious designers to make things, trade ideas, and meet the people behind the work.</p>
          <div class="actions">
            <a href="#register" class="button">Reserve my spot <span aria-hidden="true">→</span></a>
            <span class="small">Free to attend</span>
          </div>
        </div>
        <div class="poster">
          <svg viewBox="0 0 556 368" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
            <defs>
              <pattern id="poster-grid" width="100" height="66" patternUnits="userSpaceOnUse">
                <path d="M100 0H0V66" fill="none" stroke="#a9bd83" stroke-opacity=".22"/>
              </pattern>
            </defs>
            <rect width="556" height="368" fill="url(#poster-grid)"/>
            <g fill="none" stroke="#d9f77a" stroke-opacity=".8">
              <ellipse cx="378" cy="180" rx="45" ry="45"/>
              <ellipse cx="378" cy="180" rx="56" ry="60" transform="rotate(-36 378 180)"/>
              <ellipse cx="378" cy="180" rx="67" ry="75" transform="rotate(-24 378 180)"/>
              <ellipse cx="378" cy="180" rx="78" ry="90" transform="rotate(-12 378 180)"/>
              <ellipse cx="378" cy="180" rx="89" ry="105"/>
              <ellipse cx="378" cy="180" rx="100" ry="120" transform="rotate(12 378 180)" stroke-width="2"/>
              <ellipse cx="378" cy="180" rx="111" ry="135" transform="rotate(24 378 180)"/>
              <ellipse cx="378" cy="180" rx="122" ry="150" transform="rotate(36 378 180)"/>
              <ellipse cx="378" cy="180" rx="133" ry="165" transform="rotate(48 378 180)"/>
            </g>
            <circle cx="378" cy="180" r="4" fill="#d9f77a"/>
          </svg>
          <div class="poster-index eyebrow"><span>Fieldwork® / Live</span><span>01 / 26</span></div>
          <div>
            <p class="poster-title">Design<br>in practice.</p>
            <p class="eyebrow">Oakland, CA / 17 Oct</p>
          </div>
        </div>
      </div>

      <div class="facts" aria-label="Event information">
        <div class="fact" data-fact="date" data-label="When"></div>
        <div class="fact" data-fact="location" data-label="Where"></div>
        <div class="fact" data-fact="admission" data-label="Admission"></div>
      </div>

      <section class="program stack" aria-labelledby="program-title">
        <p class="eyebrow">The program</p>
        <h2 id="program-title">What’s on</h2>
        <ol class="agenda">
          <li><time class="eyebrow" datetime="10:00">10:00 AM</time>
            <strong>Design in the open</strong><p class="small">Short talks on how ideas become real.</p></li>
          <li><time class="eyebrow" datetime="11:30">11:30 AM</time>
            <strong>Make something together</strong><p class="small">A hands-on studio session in small groups.</p></li>
          <li><time class="eyebrow" datetime="14:30">02:30 PM</time>
            <strong>Open critique</strong><p class="small">Share work in progress and trade feedback.</p></li>
        </ol>
      </section>
    </section>

    <section id="register" class="screen" aria-labelledby="register-title" hidden>
      <a href="#event" class="back">← Back to event</a>
      <div class="stack">
        <p class="eyebrow">Step 02 / 03 · Registration</p>
        <h1 id="register-title" tabindex="-1">Reserve your spot</h1>
        <p class="lead">Add your details to claim one free in-person pass.</p>
      </div>
      <div class="columns">
        <form id="signup" class="card stack" aria-labelledby="form-title" aria-describedby="demo-note">
          <h2 id="form-title">Attendee details</h2>
          <p class="small">Fields marked * are required.</p>
          <div class="names">
            <label>First name *
              <input name="firstName" autocomplete="given-name" placeholder="Jane"
                     maxlength="80" pattern=".*\S.*" required>
            </label>
            <label>Last name *
              <input name="lastName" autocomplete="family-name" placeholder="Smith"
                     maxlength="80" pattern=".*\S.*" required>
            </label>
          </div>
          <label>Email address *
            <input type="email" name="email" autocomplete="email"
                   placeholder="you@example.com" maxlength="254" required>
          </label>
          <p id="demo-note" class="small">Demo only. Your details aren’t sent or saved.</p>
          <button type="submit" class="button full">Confirm registration <span aria-hidden="true">→</span></button>
        </form>
        <aside class="summary stack" aria-labelledby="summary-title">
          <p class="eyebrow">Your event</p>
          <h2 id="summary-title">Fieldwork Design Day</h2>
          <hr>
          <div class="fact" data-fact="date"></div>
          <div class="fact" data-fact="location"></div>
          <hr>
          <p class="between"><strong>1 × In-person pass</strong><strong>Free</strong></p>
        </aside>
      </div>
    </section>

    <section id="confirmed" class="screen" aria-labelledby="confirmed-title" hidden>
      <div class="card confirmation stack">
        <div class="message stack">
          <span class="success" aria-hidden="true">✓</span>
          <p class="eyebrow">Step 03 / 03 · Confirmed</p>
          <h1 id="confirmed-title" tabindex="-1">You’re registered!</h1>
          <p class="lead">Your demo registration is complete. No real spot was reserved.</p>
        </div>
        <div class="summary stack">
          <p class="between"><strong>In-person pass</strong><span class="eyebrow">1 attendee</span></p>
          <hr>
          <div class="pass-details">
            <div class="fact" data-fact="date"></div>
            <div class="fact" data-fact="location"></div>
          </div>
        </div>
        <a href="#event" class="button secondary">← Back to event details</a>
      </div>
    </section>
  </main>

  <footer>
    <div class="shell">
      <span class="small">© 2026 Fieldwork Studio</span>
      <span class="eyebrow">Oakland, CA</span>
    </div>
  </footer>

  <script>
    const facts = {
      date: ["calendar", "Sat, Oct 17, 2026", "10:00 AM–4:00 PM PT"],
      location: ["pin", "The Loom", "Oakland, California"],
      admission: ["ticket", "Free in-person pass", "Registration required"]
    };

    document.querySelectorAll("[data-fact]").forEach((node) => {
      // These values are fixed event copy, not attendee input.
      const [icon, title, detail] = facts[node.dataset.fact];
      node.innerHTML = `
        <span class="icon" aria-hidden="true">
          <svg viewBox="0 0 24 24"><use href="#${icon}"></use></svg>
        </span>
        <div>
          ${node.dataset.label ? `<p class="eyebrow">${node.dataset.label}</p>` : ""}
          <strong>${title}</strong>
          <p class="small">${detail}</p>
        </div>`;
    });

    const screens = ["event", "register", "confirmed"];
    const pageTitles = {
      event: "Fieldwork Design Day",
      register: "Registration | Fieldwork Design Day",
      confirmed: "Confirmation | Fieldwork Design Day"
    };
    const form = document.getElementById("signup");
    let submitted = false;

    function showScreen(moveFocus = false) {
      let screen = location.hash.slice(1);
      if (screen === "confirmed" && !submitted) {
        history.replaceState(null, "", "#register");
        screen = "register";
      }
      if (!screens.includes(screen)) screen = "event";

      for (const id of screens) document.getElementById(id).hidden = id !== screen;
      document.getElementById("header-register").hidden = screen !== "event";
      document.getElementById("header-label").hidden = screen === "event";
      document.title = pageTitles[screen];

      if (moveFocus) {
        document.getElementById(`${screen}-title`).focus({ preventScroll: true });
        window.scrollTo(0, 0);
      }
    }

    form.addEventListener("submit", (event) => {
      event.preventDefault();
      if (!form.reportValidity()) return;

      // For a live event, submit to your registration service here.
      // Show confirmation only after the service accepts the submission.
      submitted = true;
      form.reset();
      location.hash = "confirmed";
    });

    window.addEventListener("hashchange", () => showScreen(true));
    showScreen();
  </script>
</body>
</html>
```

## OUTPUT:
<img width="1917" height="956" alt="image" src="https://github.com/user-attachments/assets/7940a69f-789e-4237-a7f8-70ac226a2112" />
<img width="1917" height="961" alt="image" src="https://github.com/user-attachments/assets/704f935f-ab30-4648-bad9-3ac8c4ab40d7" />
<img width="1917" height="965" alt="image" src="https://github.com/user-attachments/assets/1847748a-05dd-4a41-8ca9-429cb534bd18" />





## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
