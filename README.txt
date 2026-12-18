RAINBOW BIRTHDAY WEBSITE
========================

Files
-----
- index.html : Main birthday website
- style.css  : All styling, layouts and CSS-only animations
- images/    : Place your own photos in this folder

HOW TO OPEN
-----------
1. Extract the ZIP file.
2. Open the Rainbow-Birthday-Website folder.
3. Double-click index.html, or open it with a browser.
4. Keep style.css in the same folder as index.html.

HOW TO ADD YOUR PHOTOS
----------------------
The gallery currently contains decorative placeholders.
To show your own photo, copy it into the images folder and replace
a photo-placeholder block in index.html with this:

<img src="images/photo1.jpg" alt="Birthday memory" class="gallery-photo">

Repeat with photo2.jpg and photo3.jpg for the other cards.

Then add this CSS rule to style.css:

.gallery-photo {
  display: block;
  width: 100%;
  height: 235px;
  object-fit: cover;
  border-radius: 15px;
}

CUSTOMIZE THE MESSAGE
---------------------
Open index.html and edit:
- "To someone wonderfully special"
- "Dear Someone Special"
- The birthday wish paragraph
- Footer text

IMPORTANT
---------
This project uses only HTML and CSS. There is no JavaScript.
The CSS animations work automatically. The navigation links scroll
to sections on the same page. The external Google Fonts import is
optional; the website has fallback fonts if you are offline.
