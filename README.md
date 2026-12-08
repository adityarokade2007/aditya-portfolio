# aditya-portfolio
basic portfolio
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<title>Aditya — Portfolio</title>
<meta name="claude:search" content="Personal portfolio website of Adi, a second-year Computer Science Engineering student. Dark slate and cyan single-page site with hero, about, skills, projects, and a contact form. Similar to a developer portfolio or resume site." />
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<style>
  html { scroll-behavior: smooth; scroll-padding-top: 72px; }
  body { font-family: Inter, system-ui, -apple-system, "Segoe UI", Arial, sans-serif; }
  :root { padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px); box-sizing: border-box; }
</style>
<script>
  tailwind.config = { theme: { extend: { colors: { primary: '#22d3ee', dark: '#020617' } } } };
</script>
</head>
<body class="bg-slate-950 text-white antialiased">

<header class="sticky top-0 z-50 bg-slate-950/90 backdrop-blur border-b border-slate-800">
  <nav class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
    <a href="#hero" class="text-2xl font-bold text-cyan-400">Adi<span class="text-white">.</span></a>
    <ul class="flex gap-5 md:gap-8 text-sm md:text-base">
      <li><a href="#hero" class="hover:text-cyan-400">Home</a></li>
      <li><a href="#about" class="hover:text-cyan-400">About</a></li>
      <li><a href="#projects" class="hover:text-cyan-400">Projects</a></li>
      <li><a href="#contact" class="hover:text-cyan-400">Contact</a></li>
    </ul>
  </nav>
</header>

<!-- HERO -->
<section id="hero" class="min-h-[90vh] flex items-center justify-center px-6 py-16">
  <div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-12 items-center">
    <div>
      <p class="text-cyan-400 font-medium mb-4">CSE Student · FCRIT, Mumbai</p>
      <h1 class="text-5xl md:text-6xl font-bold leading-tight mb-6">
        Hi, I’m <span class="text-cyan-400">Adi</span>
      </h1>
      <p class="text-slate-300 text-lg mb-8">
        Second-year Computer Science Engineering student building web apps, databases and
        network projects, with a focus on cloud security, AI/ML and cybersecurity.
      </p>
      <div class="flex flex-wrap gap-4">
        <a href="#projects" class="bg-cyan-400 text-black px-6 py-3 rounded-xl font-semibold hover:bg-cyan-300 transition">View Projects</a>
        <a href="#contact" class="border border-cyan-400 text-cyan-400 px-6 py-3 rounded-xl hover:bg-cyan-400/10 transition">Contact Me</a>
      </div>
    </div>
    <div class="flex justify-center">
      <div class="w-72 h-72 rounded-full border-4 border-cyan-400 shadow-2xl shadow-cyan-500/20 bg-gradient-to-br from-slate-800 to-slate-900 flex items-center justify-center" role="img" aria-label="Profile placeholder">
        <span class="text-8xl font-bold text-cyan-400">A</span>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about" class="py-24 px-6 bg-slate-900">
  <div class="max-w-5xl mx-auto text-center">
    <h2 class="text-4xl font-bold mb-8 text-cyan-400">About Me</h2>
    <p class="text-slate-300 text-lg leading-8 max-w-3xl mx-auto">
      I’m a B.Tech student in Computer Science Engineering at Fr. C. Rodrigues Institute of
      Technology (FCRIT), Vashi, University of Mumbai. I enjoy turning ideas into working
      software, from Java and MySQL systems to Flask apps and networking research, and I’m
      aiming for a global or remote tech role in cloud security, AI/ML or cybersecurity.
    </p>

    <div class="mt-12 grid sm:grid-cols-3 gap-6 text-left">
      <div class="bg-slate-950 border border-slate-800 rounded-2xl p-6">
        <h3 class="font-semibold text-cyan-400 mb-3">Languages &amp; Web</h3>
        <p class="text-slate-300 text-sm leading-7">Python, Java, C, SQL, HTML, CSS, JavaScript, Tailwind CSS</p>
      </div>
      <div class="bg-slate-950 border border-slate-800 rounded-2xl p-6">
        <h3 class="font-semibold text-cyan-400 mb-3">Tools &amp; Frameworks</h3>
        <p class="text-slate-300 text-sm leading-7">Flask, SQLite, MySQL, JDBC, Java Swing, Git</p>
      </div>
      <div class="bg-slate-950 border border-slate-800 rounded-2xl p-6">
        <h3 class="font-semibold text-cyan-400 mb-3">Interests</h3>
        <p class="text-slate-300 text-sm leading-7">Cloud security, AI/ML, cybersecurity, networking, software development</p>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects" class="py-24 px-6">
  <div class="max-w-6xl mx-auto">
    <h2 class="text-4xl font-bold text-center mb-14 text-cyan-400">Projects</h2>

    <div class="grid sm:grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

      <article class="bg-slate-900 border border-slate-800 rounded-2xl overflow-hidden flex flex-col hover:border-cyan-400/60 transition">
        <div class="h-52 bg-gradient-to-br from-cyan-500/30 via-slate-800 to-slate-900 flex items-center justify-center text-5xl" aria-hidden="true">📅</div>
        <div class="p-6 flex flex-col flex-1">
          <h3 class="text-2xl font-semibold mb-3">Syllabus &amp; Assignment Tracker</h3>
          <p class="text-slate-400 mb-4">A Flask + SQLite web app that ranks your daily work with a smart priority score: 0.5×Urgency + 0.3×Difficulty + 0.2×Weightage.</p>
          <div class="flex flex-wrap gap-2 mb-5 text-xs">
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">Python</span>
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">Flask</span>
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">SQLite</span>
          </div>
          <a href="#" class="text-cyan-400 hover:underline mt-auto">View Project →</a>
        </div>
      </article>

      <article class="bg-slate-900 border border-slate-800 rounded-2xl overflow-hidden flex flex-col hover:border-cyan-400/60 transition">
        <div class="h-52 bg-gradient-to-br from-indigo-500/30 via-slate-800 to-slate-900 flex items-center justify-center text-5xl" aria-hidden="true">✈️</div>
        <div class="p-6 flex flex-col flex-1">
          <h3 class="text-2xl font-semibold mb-3">Airline Ticket Management System</h3>
          <p class="text-slate-400 mb-4">A desktop booking system with a Java Swing GUI connected over JDBC to a MySQL database, designed from an ER diagram.</p>
          <div class="flex flex-wrap gap-2 mb-5 text-xs">
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">Java Swing</span>
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">MySQL</span>
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">JDBC</span>
          </div>
          <a href="#" class="text-cyan-400 hover:underline mt-auto">View Project →</a>
        </div>
      </article>

      <article class="bg-slate-900 border border-slate-800 rounded-2xl overflow-hidden flex flex-col hover:border-cyan-400/60 transition">
        <div class="h-52 bg-gradient-to-br from-emerald-500/30 via-slate-800 to-slate-900 flex items-center justify-center text-5xl" aria-hidden="true">📡</div>
        <div class="p-6 flex flex-col flex-1">
          <h3 class="text-2xl font-semibold mb-3">Networking Research Papers</h3>
          <p class="text-slate-400 mb-4">Two IEEE-style papers: VLAN-based network segmentation, and a Wi-Fi site survey comparison, now being prepared for publication.</p>
          <div class="flex flex-wrap gap-2 mb-5 text-xs">
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">Networking</span>
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">VLAN</span>
            <span class="px-2 py-1 rounded-full bg-slate-800 text-cyan-300">Wi-Fi</span>
          </div>
          <a href="#" class="text-cyan-400 hover:underline mt-auto">Read Paper →</a>
        </div>
      </article>

    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact" class="py-24 px-6 bg-slate-900">
  <div class="max-w-3xl mx-auto">
    <h2 class="text-4xl font-bold text-center mb-4 text-cyan-400">Contact Me</h2>
    <p class="text-center text-slate-400 mb-12">Have an opportunity or just want to say hi? Send me a message.</p>

    <form id="contact-form" class="space-y-6" novalidate>
      <div>
        <label for="name" class="sr-only">Name</label>
        <input id="name" type="text" placeholder="Name" class="w-full px-4 py-3 rounded-xl bg-slate-800 border border-transparent focus:border-cyan-400 outline-none" />
      </div>
      <div>
        <label for="email" class="sr-only">Email</label>
        <input id="email" type="email" placeholder="Email" class="w-full px-4 py-3 rounded-xl bg-slate-800 border border-transparent focus:border-cyan-400 outline-none" />
      </div>
      <div>
        <label for="message" class="sr-only">Message</label>
        <textarea id="message" rows="5" placeholder="Message" class="w-full px-4 py-3 rounded-xl bg-slate-800 border border-transparent focus:border-cyan-400 outline-none"></textarea>
      </div>
      <p id="form-status" class="text-sm min-h-[1.25rem]" role="status"></p>
      <button type="submit" class="bg-cyan-400 text-black px-6 py-3 rounded-xl font-semibold hover:bg-cyan-300 transition">Send Message</button>
    </form>
  </div>
</section>

<footer class="py-8 text-center text-slate-500 text-sm border-t border-slate-800">
  © <span id="year"></span> Adi · Built with HTML, CSS &amp; Tailwind
</footer>

<script>
  document.getElementById('year').textContent = new Date().getFullYear();


  var CONTACT_EMAIL = 'adityarokade022@gmail.com';

  document.getElementById('contact-form').addEventListener('submit', function (e) {
    e.preventDefault();
    var name = document.getElementById('name').value.trim();
    var email = document.getElementById('email').value.trim();
    var message = document.getElementById('message').value.trim();
    var status = document.getElementById('form-status');

    if (!name || !email || !message) {
      status.textContent = 'Please fill in all fields.';
      status.className = 'text-sm min-h-[1.25rem] text-red-400';
      return;
    }
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
      status.textContent = 'Please enter a valid email address.';
      status.className = 'text-sm min-h-[1.25rem] text-red-400';
      return;
    }
    var subject = encodeURIComponent('Portfolio message from ' + name);
    var body = encodeURIComponent(message + '\n\n— ' + name + ' (' + email + ')');
    status.textContent = 'Opening your email app…';
    status.className = 'text-sm min-h-[1.25rem] text-cyan-400';
    window.location.href = 'mailto:' + CONTACT_EMAIL + '?subject=' + subject + '&body=' + body;
  });
</script>
</body>
</html>
