Assignment 1 – Boxes Layout

File organization
- index.html
  Single HTML page containing six boxes (A–F) inside one container div.
- styleA.css
  Styles the page as Version A. The six boxes are stacked vertically in the center of the window using a flexbox column. Box sizes, colors, borders, and fonts follow the assignment specifications.
- styleB.css
  Styles the page as Version B. Boxes A–E are laid out in a single horizontal row in the top left using a flexbox row. Box F is positioned at the bottom-right corner of the window using fixed positioning.

To switch between the two versions, I change the stylesheet in the <link> element in index.html from styleA.css to styleB.css (or the opposite).

Challenges faced
- Keeping the six boxes in Version A equally spaced vertically while resizing the window. I solved this using a flex container with justify-content: space-evenly and height based on the viewport.
- Making sure boxes A–E in Version B stay on one line even when the window becomes narrow. I used flex-wrap: nowrap so they never wrap.
- Positioning box F at the bottom-right corner without changing the HTML structure used for Version A. I handled this with position: fixed in styleB.css only.
- Matching the exact box dimensions, borders, background colors, font size, and hover behavior specified in the assignment.
