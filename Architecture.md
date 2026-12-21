<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<h2>Folders</h2>

Folder | What it is
-- | --
apps/web | React app built with Vite. Installable web app (PWA) with an Install button.
apps/api | Node server (Fastify): Google sign-in, the API, and serving the built web app.
packages/core | Learning rules with no database or web code: age bands, smart repeats, quiz building, project scoring, stats. Every rule has tests.
packages/store | Reads and writes app data in the Google Sheet.
docs | The build plan and a copy of each screen design.


<h2>Where data lives</h2>
<p>All data is in the <strong>"Daily Assessments" Google Sheet</strong> (decided 19 December 2026).</p>
<ul>
<li><strong>Content the app only reads:</strong> <code>Repo</code> (questions; only <code>Status = Active</code> reach learners), <code>Study Notes</code> and <code>Projects</code>. Admins edit these by hand.</li>
<li><strong>Tabs the app writes</strong>, each with a <code>UserID</code> column: <code>App Users</code>, <code>App Settings</code>, <code>App Quizzes</code>, <code>App Answers</code>, <code>App Waitlist</code>.</li>
<li><strong>Your existing tabs</strong> (<code>Attempts</code>, <code>Detail</code>, <code>Stats</code>, <code>Project Log</code>, <code>Dashboard</code>) are left alone.</li>
</ul>
<h3>How it stays consistent</h3>
<p>The server loads the tabs into memory when it starts, answers reads from memory, and writes changes to the sheet one at a time, in order. This keeps within Google's limit of about 60 requests a minute and stops two saves overwriting each other. If a write fails, it retries every 30 seconds.</p>
<p>This only works with <strong>one server instance</strong>. Running two would need a real database.</p>
<h3>Known limits</h3>
<ul>
<li>Anyone with access to the sheet can read every learner's rows, so it's shared with the service account only.</li>
<li>Before the student track (children's data, parents' details) goes live, this choice is reviewed again. A database such as Postgres is the likely next step.</li>
</ul>
<h2>Sign-in</h2>
<p>Google sign-in only. The app receives name, email and profile picture. Sessions are signed with <code>SESSION_SECRET</code>.</p>
<h2>Hosting</h2>
<p>Fly.io, one machine, always on (pending sheet writes live in memory). Health check: <code>GET /health</code>.</p></body></html><!--EndFragment-->
</body>
</html>