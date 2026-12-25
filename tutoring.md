---
layout: tutoring
title: Tutoring
permalink: /tutoring/
---
<!DOCTYPE html>
<html lang="en-GB">
<head>
  <meta charset="UTF-8">
  <title>{{ page.title }} – Ágnes Judit Juhász</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <style>
    :root {
      --bg: #F8F6F1;
      --text: #111827;
      --muted: #4B5563;
      --heading: #0B2D6B;
      --link: #1D56B3;
      --navy: #0B2D6B;
      --navy-light: #1D56B3;
      --slate: #5C6C7D;
      --burgundy: #7A1C2B;
      --accent: var(--heading);
      --accent-light: var(--link);
      --border: #DDD8CE;
      --max-width: 980px;
    }

    html[data-theme="dark"] {
      --bg: #101318;
      --text: #E8E4DC;
      --muted: #9AA3B2;
      --heading: #B8C7DC;
      --link: #7AB0FF;
      --navy: #5C93E8;
      --navy-light: #7AB0FF;
      --slate: #526070;
      --burgundy: #9E3A4B;
      --accent: var(--link);
      --accent-light: var(--heading);
      --border: #262C36;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
      line-height: 1.75;
      background: var(--bg);
      color: var(--text);
      padding: 3rem 1.5rem;
    }

    main {
      max-width: var(--max-width);
      margin: 0 auto;
    }

    .layout {
      display: flex;
      gap: 0;
      align-items: flex-start;
    }

    .sidebar {
      width: 280px;
      flex: 0 0 280px;
      padding-right: 1.5rem;
      border-right: 1px solid var(--border);
    }

    .content {
      flex: 1 1 auto;
      padding-left: 1.5rem;
    }

    .profile-photo {
      margin: 1.2rem 0 1.5rem 0;
      text-align: center;
    }

    .profile-photo img {
      width: 140px;
      height: auto;
      display: inline-block;
      animation: appleAppear 1.2s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    @keyframes appleAppear {
      0% {
        opacity: 0;
        transform: scale(0.25);
      }

      100% {
        opacity: 1;
        transform: scale(1);
      }
    }

    .side-label {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: var(--slate);
      font-weight: 600;
      margin-bottom: 0.45rem;
    }

    .side-links {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
    }

    .side-links a,
    .content a {
      color: var(--link);
      text-decoration: none;
    }

    .content p a {
      position: relative;
      display: inline-block;
    }

    .content p a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -0.05em;
      width: 100%;
      height: 1.5px;
      background-color: var(--burgundy);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.2s ease;
    }

    .content p a:hover {
      color: var(--burgundy);
    }

    .content p a:hover::after {
      transform: scaleX(1);
    }

    .side-links a {
      font-size: 0.92rem;
      padding: 0.1rem 0;
      display: inline-block;
      position: relative;
    }

    .side-links a::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -0.05em;
      width: 100%;
      height: 1.5px;
      background-color: var(--burgundy);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.2s ease;
    }

    .side-links a:hover {
      color: var(--burgundy);
    }

    .side-links a:hover::after {
      transform: scaleX(1);
    }

    .side-links a + a {
      margin-top: 0.3rem;
    }

    section {
      margin-top: 2rem;
      padding-top: 1.5rem;
      border-top: 1px solid var(--border);
    }

    section:first-of-type {
      margin-top: 0;
      padding-top: 0;
      border-top: none;
    }

    h1 {
      color: var(--heading);
      font-size: 1.7rem;
      line-height: 1.25;
      margin-bottom: 0.8rem;
    }

    h2 {
      font-size: 0.9rem;
      color: var(--heading);
      text-transform: uppercase;
      letter-spacing: 0.16em;
      margin-bottom: 0.9rem;
      font-weight: 500;
    }

    p {
      margin-bottom: 1rem;
      font-size: 0.96rem;
    }

    ul {
      margin-left: 1.1rem;
      margin-bottom: 0.8rem;
      padding-left: 0.2rem;
    }

    li {
      margin-bottom: 0.45rem;
      font-size: 0.95rem;
    }

    #theme-toggle {
      position: fixed;
      top: 12px;
      right: 12px;
      z-index: 9999;
      padding: 6px 14px;
      font-size: 0.85rem;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      cursor: pointer;
    }

    footer {
      max-width: var(--max-width);
      margin: 2rem auto 0;
      padding-top: 1rem;
      font-size: 0.8rem;
      color: var(--muted);
      text-align: center;
      border-top: 1px solid var(--border);
    }

    hr {
      border: none;
      border-top: 1px solid var(--border);
      margin: 2rem 0;
    }

    .calendar-embed {
      margin-top: 1rem;
      margin-bottom: 1rem;
      border: 1px solid var(--border);
      border-radius: 10px;
      overflow: hidden;
      background: #FFFFFF;
    }

    .calendar-embed iframe {
      width: 100%;
      height: 700px;
      border: 0;
      display: block;
    }

    html[data-theme="dark"] .calendar-embed {
      background: #151921;
      border-color: #2D3542;
    }

    @media (max-width: 800px) {
      body {
        padding: 2.2rem 1.1rem;
      }

      .layout {
        flex-direction: column;
        gap: 1.8rem;
      }

      .sidebar {
        width: 100%;
        border-right: none;
        border-bottom: 1px solid var(--border);
        padding-right: 0;
        padding-bottom: 1.4rem;
      }

      .content {
        padding-left: 0;
      }

      .calendar-embed iframe {
        height: 800px;
      }
    }

    .tutoring-table {
      width: 100%;
      margin: 1.2rem 0 1.5rem;
      border-top: none;
    }

    .tutoring-row {
      display: grid;
      grid-template-columns: minmax(0, 35%) minmax(0, 1fr);
      gap: 1.5rem;
      padding: 1rem 0;
      border-bottom: 1px solid var(--border);
      align-items: start;
    }

    .tutoring-category {
      color: var(--heading);
      font-size: 0.93rem;
      font-weight: 600;
      line-height: 1.6;
    }

    .tutoring-description {
      color: var(--text);
      font-size: 0.95rem;
      line-height: 1.7;
      overflow-wrap: break-word;
    }

    @media (max-width: 600px) {
      .tutoring-row {
        grid-template-columns: 1fr;
        gap: 0.3rem;
        padding: 0.9rem 0;
      }
    }
  </style>
</head>

<body>

<button id="theme-toggle">Dark mode</button>

<main>
  <div class="layout">

    <aside class="sidebar">
      <figure class="profile-photo">
        <img src="/blondapple.png" alt="Stylised biological apple">
      </figure>

      <div class="side-label">Navigation</div>

      <div class="side-links">
        <a href="/">Home</a>
        <a href="/#contact">Contact</a>
      </div>
    </aside>

    <div class="content">
      {{ content }}
    </div>

  </div>
</main>

<footer>
  © 2025 Ágnes J. Juhász — Last updated: {{ site.time | date: "%B %Y" }}
</footer>

<script>
  const toggle = document.getElementById('theme-toggle');
  const root = document.documentElement;

  toggle.addEventListener('click', () => {
    const isDark = root.getAttribute('data-theme') === 'dark';
    root.setAttribute('data-theme', isDark ? 'light' : 'dark');
    toggle.textContent = isDark ? 'Dark mode' : 'Light mode';
    localStorage.setItem('theme', isDark ? 'light' : 'dark');
  });

  const saved = localStorage.getItem('theme');
  if (saved) {
    root.setAttribute('data-theme', saved);
    toggle.textContent = saved === 'dark' ? 'Light mode' : 'Dark mode';
  }
</script>

</body>
</html>