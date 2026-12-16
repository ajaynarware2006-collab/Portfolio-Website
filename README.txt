PORTFOLIO WEBSITES - HOW TO CUSTOMISE

Two sites, each in its own folder:
  robot-portfolio/  - dark gold site, robot-eye hover on your photo, rolling drum scroll
  doors-portfolio/  - cream site, flipping role tag, doors, timeline

How to use
1. Open index.html in any browser (double-click). No install needed.
2. Edit index.html in VS Code or any text editor.
3. Replace images/photo.jpg with your own photo (same file name, ideally 2:3 portrait, ~720x1080).

Things to change
- Search for [Your Name], hello@yourname.com, +91 00000 00000 and replace with your details.
- Colours: edit the :root { ... } block at the top of the <style> section.
- robot-portfolio: the robot eyes are SVG circles inside <svg viewBox="0 0 1024 1536">.
  Their positions are the translate(x y) values. If you use a different photo, move them onto your eyes.
  Lens size: --r in the .photo CSS rule.
- doors-portfolio: roles in the roles=[...] array, timeline in the T={...} object (bottom <script>),
  door colours in style="--c:#..." on each .leaf.

Publish for free: drag the folder onto Netlify Drop, or use GitHub Pages / Vercel.
Fonts load from Google Fonts, so they need internet.
