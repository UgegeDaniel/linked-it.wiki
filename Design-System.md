<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Design system</h1>
<h2>Type and shape</h2>
<ul>
<li>Font: <strong>Manrope</strong> (400 to 800).</li>
<li>Phone-first, 390 px wide screens with a bottom tab bar.</li>
<li>Cards: white or theme card colour, 1 px border, 14 to 20 px rounded corners.</li>
<li>Buttons: at least 44 px tall; primary for the main action, accent for start or send.</li>
</ul>
<h2>Themes</h2>
<p>Every colour in the app comes from a <strong>named token</strong>, never a fixed colour, so a theme changes every screen, email and the logo at once.</p>

Token | Used for
-- | --
bg | Screen background
surface | Cards
soft | Quiet panels and segmented controls
border | Card and field borders
text / muted | Main and secondary text
primary / onPrimary | Main buttons and their text
accent / onAccent | Start and send buttons and their text
ringA / ringB | The two logo rings
tint / tintInk | Pills and badges


<h2>Accessibility rules</h2>
<ul>
<li>Every text colour has at least <strong>4.5 : 1</strong> contrast with its background; logo rings and accents at least 3 : 1.</li>
<li>Where an accent is too pale to stand out on its own (Midnight Gold and High Contrast light mode), accent buttons get a dark outline.</li>
<li>Real buttons, links and labelled fields everywhere; icon-only buttons have a label for screen readers.</li>
<li>Animations stop when the phone's <strong>reduce motion</strong> setting is on.</li>
</ul>
<h2>Logo and loader</h2>
<p>The logo is <strong>two linked rings</strong>: ring A passes over ring B at the top crossing and under it at the bottom. Both rings take their colours from the theme. The loader shows them flying in from opposite sides, bouncing and linking, in a 2.6-second loop.</p>
<h2>Backgrounds</h2>
<p>Every screen except the loader has a background:</p>
<ul>
<li><strong>Subject doodles:</strong> original line drawings for 15 subjects (12 exam subjects and the 3 adult tracks). On test and quiz screens the doodle matches the subject of the current question. They sit at about a tenth of full strength and use the theme's text colour, so they work in light and dark mode.</li>
<li><strong>Photos:</strong> faint photos on the landing, sign-up, results and parent screens. Check each photo's licence before launch.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>