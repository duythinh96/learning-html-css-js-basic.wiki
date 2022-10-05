## What is HTML, CSS, JS
- HTML: https://www.w3schools.com/html/html_intro.asp
- CSS: https://www.w3schools.com/css/css_intro.asp
- JS: https://www.w3schools.com/js/js_intro.asp

## Template
HTML default code (you can use `html:5` in editors: visual studio code, dreamweaver, phpstorm, ...)
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>My Page Title</title>
  <link rel="stylesheet" href="styles.css>
</head>
<body>
  <script src="scripts.js"></script>
</body>
</html>
```

CSS reset (https://meyerweb.com/eric/tools/css/reset/)
```
html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code,
del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var,
b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed, 
figure, figcaption, footer, header, hgroup, 
menu, nav, output, ruby, section, summary,
time, mark, audio, video {
	margin: 0;
	padding: 0;
	border: 0;
	font-size: 100%;
	font: inherit;
	vertical-align: baseline;
}
/* HTML5 display-role reset for older browsers */
article, aside, details, figcaption, figure, 
footer, header, hgroup, menu, nav, section {
	display: block;
}
body {
	line-height: 1;
}
ol, ul {
	list-style: none;
}
blockquote, q {
	quotes: none;
}
blockquote:before, blockquote:after,
q:before, q:after {
	content: '';
	content: none;
}
table {
	border-collapse: collapse;
	border-spacing: 0;
}
```

Request for this issue:
1. Create Folders and Files:
```
issue_1/
       - index.html (use default template)
       - style.css (blank)
       - scripts.js (blank)
       css/
          - reset.css
       js/
       img/
```

2. Correctly import `style.css` and `scripts.js`

3. import reset.css into style.css
```
@import "assets/css/reset.css";
```

4. Commit and Create Pull Request `#yourusername/issue_1: Structure, Template, Reset file`
   - Add reviewer 👍 
