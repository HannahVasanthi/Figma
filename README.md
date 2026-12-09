# Ex09 Event Registration Web Application
## Date: 09-12-2026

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
DESKTOP 1
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="desktop" ><img class="bg-pg" src="img/bg-pg-1-1.png" />
<img class="logo" src="img/logo-1.png" />
<div class="HACKATHON" >HACKATHON&nbsp;&nbsp;REGISTRATION</div>
<div class="text-wrapper" >2026</div>
<div class="rectangle" ></div>
<div class="div" >Register</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Login</div></div>
</body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-BlackItalic", "weight": "900", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-BlackItalic";
  src: local("Inter-BlackItalic");
}
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Sans-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Sans-BoldItalic";
  src: local("IBM Plex Sans-BoldItalic");
}

style.css

.desktop {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 3623px;
  min-height: 2916px;
  position: relative;
}

.desktop .bg-pg {
  position: absolute;
  top: 0;
  left: 0;
  width: 3623px;
  height: 2916px;
}

.desktop .logo {
  position: absolute;
  top: 113px;
  left: 35px;
  width: 3554px;
  height: 549px;
  object-fit: cover;
}

.desktop .HACKATHON {
  position: absolute;
  top: 1196px;
  left: 934px;
  width: 2897px;
  transform: rotate(0.67deg);
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper {
  position: absolute;
  top: 843px;
  left: 1465px;
  font-family: "Inter-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .rectangle {
  top: 1640px;
  left: 1264px;
  width: 749px;
  height: 196px;
  box-shadow: 0px 9px 4px #00000040;
  position: absolute;
  background-color: #d9d9d9;
}

.desktop .div {
  position: absolute;
  top: 1640px;
  left: 1401px;
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .rectangle-2 {
  top: 2276px;
  left: 1265px;
  width: 748px;
  height: 200px;
  box-shadow: 0px 10px 4px #00000040;
  position: absolute;
  background-color: #d9d9d9;
}

.desktop .text-wrapper-2 {
  position: absolute;
  top: 2276px;
  left: 1465px;
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

DESKTOP 2
index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="desktop" ><img class="bg-pg" src="img/bg-pg-1-2.png" />
<img class="logo" src="img/logo-2.png" />
<div class="rectangle" ></div>
<input class="name" placeholder="Name&amp;nbsp;&amp;nbsp;:" type="text" />
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="branch" >Branch&nbsp;&nbsp;:</div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper" >REGISTER</div>
<div class="age" >Age&nbsp;&nbsp;:</div>
<div class="email-ID" >Email-ID&nbsp;&nbsp;:</div>
<div class="text-wrapper-2" >Fill the details</div></div>
</body>
</html>

global.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "IBM Plex Sans-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "IBM Plex Sans-BoldItalic";
  src: local("IBM Plex Sans-BoldItalic");
}

style.css

.desktop {
  background-color: #ffffff;
  width: 100%;
  min-width: 3674px;
  min-height: 2888px;
  position: relative;
}

.desktop .bg-pg {
  position: absolute;
  top: 0;
  left: 0;
  width: 3674px;
  height: 2888px;
  aspect-ratio: 1;
  object-fit: cover;
}

.desktop .logo {
  position: absolute;
  top: 141px;
  left: 84px;
  width: 3451px;
  height: 519px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.desktop .rectangle {
  position: absolute;
  top: 1146px;
  left: 217px;
  width: 2405px;
  height: 266px;
  background-color: #ffffff;
}

.desktop .name {
  position: absolute;
  top: 1196px;
  left: 302px;
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
  background: transparent;
  border: none;
  padding: 0;
}

.desktop .div {
  position: absolute;
  top: 1524px;
  left: 217px;
  width: 2405px;
  height: 282px;
  background-color: var(--color-scheme-grays-white);
}

.desktop .rectangle-2 {
  position: absolute;
  top: 1889px;
  left: 217px;
  width: 2389px;
  height: 274px;
  background-color: var(--color-scheme-grays-white);
}

.desktop .branch {
  position: absolute;
  top: 1943px;
  left: 302px;
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .rectangle-3 {
  position: absolute;
  top: 2260px;
  left: 217px;
  width: 2363px;
  height: 278px;
  background-color: var(--color-scheme-grays-white);
}

.desktop .rectangle-4 {
  position: absolute;
  top: 2434px;
  left: 2690px;
  width: 919px;
  height: 331px;
  background-color: #d9d9d9;
  box-shadow: 0px 10px 65px #00000040;
}

.desktop .text-wrapper {
  position: absolute;
  top: 2525px;
  left: 2894px;
  width: 641px;
  transform: rotate(-0.43deg);
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.desktop .age {
  position: absolute;
  top: 1534px;
  left: 302px;
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .email-ID {
  position: absolute;
  top: 2268px;
  left: 302px;
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

.desktop .text-wrapper-2 {
  position: absolute;
  top: 820px;
  left: 336px;
  font-family: "IBM Plex Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 128px;
  letter-spacing: 0;
  line-height: normal;
}

styleguide.css
:root {
  --color-scheme-grays-white: var(--color-contrast-light-grays-white);
  --color-contrast-light-grays-white: rgba(255, 255, 255, 1);
  --color-contrast-dark-grays-white: rgba(255, 255, 255, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-scheme-mode="light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-scheme-mode="light"] {
  --color-scheme-grays-white: var(--color-contrast-light-grays-white);
}

[data-color-scheme-mode="dark"] {
  --color-scheme-grays-white: var(--color-contrast-dark-grays-white);
}

DESKTOP 3
index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="desktop" ><img class="bg-pg" src="img/bg-pg-1-3.png" />
<img class="logo" src="img/logo-3.png" />
<div class="THANK-YOU-FOR" >THANK YOU <br/>&nbsp;&nbsp;&nbsp;&nbsp;<br/>&nbsp;&nbsp; FOR<br/><br/>REGISTERING</div></div>
</body>
</html>

```


## OUTPUT:

<img width="1245" height="346" alt="image" src="https://github.com/user-attachments/assets/2e3c1b80-0e7a-4f52-b379-19d6312d9fb0" />



## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
