# Tiny SMS games
HTML data URI games that fit within a single SMS message (160 characters) and respect the basic character set of the [GSM 03.38](https://en.wikipedia.org/wiki/GSM_03.38) encoding. Made solely for the purpose of exploring code golf in a [YouTube video](https://www.youtube.com/watch?v=hFJ90Q2gpfw).

## Usage
To play one of the games, copy the contents of its `.html` file into your browser's address bar. The files are not meant to be opened directly.

### `reaction.html` - 154 characters (15+139)

`data:text/html,<body onload="x=s=setInterval(_=>document.all(5).style.margin=(x=x% 600+s)-320)"onkeyup="s&&alert(x>>7==2?++s:--s)"><h1><img width=320>/<q>`

This was the first "game" I wrote, mostly as an experiment to see if fitting something technically playable within 145 characters of code is even possible. (It is.)
The gameplay involves timing your inputs so that when you press a key, the quotes (`""`) are near the slash (`/`).
Each successful hit scores a point, each failed hit deducts a point. The more points you have, the faster the game gets.

- Open `<body>` with no closing tag, `onload` runs the main game code.
- `<h1>` acts as an inline wrapper, a font size setter, and as a text element. `<q>` renders the quote characters which act as the player's cursor. An `<img>` with width `320` shifts both elements to the right.
- An interval is created, globals `x` ("player" position) and `s` (speed/score) are assigned its index. This assumes that the index is greater than 0, I'm not actually sure if that's always the case.
- This was written before I found out about [named access on the Window object](https://html.spec.whatwg.org/multipage/browsers.html#named-access-on-the-window-object), so `document.all` is used as the second cheapest way to access an arbitrary element. What's nice is that we don't have to use square brackets (which are part of the extended GSM 03.38 character set), because calling it invokes the getter, I think.
- We update `x` to move it by the game speed, and modulo by 600 to have it wrap around. This new `x` value is applied to the `<q>` element's `margin`, but only after subtracting `320`. This makes the margin value range between `-320` and `280`. The negative margin offsets the width of the `<img>`, which lets the `/` character remain in the middle of the "game window" while `<q>` moves around it. Crucially, because it's wrapped by `<h1>`, `<q>` is also unaffected by the vertical component of `margin`.
- `onkeyup` reacts to keypresses (well, releases). It checks if `s` is truthy (non-zero) - if it's not, the game is considered lost. If it is, `alert` is called to display the player's score. The argument passed to `alert` is a ternary - its condition is a bit shift which effectively checks if `x` is between `256` and `383` by rounding down the lower 7 bits and checking that out of bits 8 and 9, only bit 9 (`256`) is set. If it's not, the value of `x` has to be below `256`. If it is, but bit 8 is also set, then the value of `x` would have to be over `383`. If the condition passes, `s` is incremented. Otherwise, it is decremented. The target range (`256-383`) is thus the "hit window", and lands roughly in the middle of the playfield.

### `aim.html` - 154 characters (15+139)

`data:text/html,<img onerror="s=style;p=r=0;setInterval(_=>r>540?alert(p):s.border=60-++r/9+'q solid')"onclick="s.margin=r%+66*9+' '+r%+20*30;r=++p**2"src>`

This was the second game I wrote, aiming for something more interactive and just generally more interesting. It's an aim trainer-esque game. I'm very proud of it.
The goal is to click the square as it shrinks. Once clicked, the square repositions, its size resets (but to a smaller value than before), and your score inceases.
I can get to 19 pretty consistently. 20 is much harder, and 21 is the highest score I've gotten.

- The only element is an `<img>` element with a blank `src` attribute to immediately invoke an error. This fires `onerror`, where our main code sits.
- We'll need to access the image's CSS properties more than once, so a global variable `s` is set to `style`. The `<img>` element's error event is scoped to the element itself, so we don't need to be any more specific.
- Globals `p` (box position) and `r` (timer/randomness source) are initialized to 0. You could of course initialize them to the index of the interval, but since I had enough characters to spare, I figured I might as well make it consistent.
- The value `r` is responsible for two things: it acts as a randomness source (increments every frame, making it effectively unpredictable), and as the game timer, which is inversely proportional to the size of the box. As `r` gets bigger, the box shrinks.
- At the start of the interval, the timer is checked. If it exceeds `540`, an alert displaying the score is called repeatedly and the game effectively ends. The value `540` is not arbitrary - it is the maximum half-width of the square. When at `540`, the square's size would be zero.
- The square is drawn by creating a border around the image. Because the image has no width or height, this ends up being a solid square. The size unit used for the border is `q`, which is supposed to represent a quarter millimeter. It matters for us because it's the shortest CSS unit name, and the `border` property does not accept sizes without a unit. `r` is incremented, then scaled down by a factor of 9, and subtracted from `60` - this creates the inverse timer-size relationship. The scale of 9 was chosen simply because that's the biggest digit, and allows for the largest ratio without expending an extra character.
- When the image (or rather, its border) is clicked, the `margin` of the image is used to teleport the square to a new position. The position is calculated by scaling up `r` in different ways for both axis, making it feel less symmetrical. The value of `r` is also reset to restore the square's size, but instead of resetting to 0, it gets set to the square (as in, the second power) of the player's score. This starts each next "round" with a quadratically smaller target, creating a kind of difficulty progression.

### `dino.html` - 160 characters (15+145)
I wrote this last, specifically because I wanted the video to have an interesting hook, and I thought the other two games were too abstract.
I'm not going to re-explain the code here, please see [the video](https://www.youtube.com/watch?v=hFJ90Q2gpfw) if you want the details.

There is only one major difference between the code in the video and the code here. Instead of looping the cactus to a fixed position on the right, we loop it to `X=W-Y`.
This makes it at least a little more dynamic - the height of your jump when you pass the cactus affects where it spawns. `W` is also changed from `300` to `500` to account for this.

This game, despite being mechanically much more boring, was actually significantly harder to golf. I think that's primarily because I had to manage 2 moving sprites.
I've tried as I could to make space for more dynamic gameplay (e.g., difficulty progression/scoring/randomness), but I really don't think I can save any more than a couple characters by shrinking constants.
It might seem like `src=?` can be shortened to just `src`. However, for some reason, unless you actually set the link, the image gets a square aspect ratio when used in a data URI. That breaks the game.
I'm not accepting PRs/issues here, but if you have an idea on how to shrink this further (without affecting gameplay), let me know on Discord. I'm curious.

`data:text/html,<h1 onclick=Y=Y?Y:150><img onerror="X=W=500;Y=setInterval(_=>(p.style.margin=X+Y<30?Y=-1:(Y&&--Y)+' '+(X=--X?X:W-Y),height=W-Y))"src=?>&<p id=p>Y`

- **UPDATE 18/12/2026:**
  @themackabu on Discord proposed this variant (15+138):

  `data:text/html,<body onkeydown=Y=Y?Y:66><img border=9 onerror="Y=setInterval(_=>Y+C.width<1?Y=-1:(--C.width,vspace=Y&&--Y),6)"src=?><b><canvas id=C></b>Y`

  After a few more ideas from me, we brought it down to this (15+120):

  `data:text/html,<p onclick=Y=Y?Y:66><img border=9 onerror="Y=setInterval(_=>Y+--C.width<1?C=Y=-1:vspace=Y&&--Y,6)"src=?><q><canvas id=C>`

  The core idea is to use the dead `<img>` element itself as the "player" by drawing a `border` around it. To position the sprites vertically, the image's `vspace` property is used. To position them horizontally, an empty `<canvas>` element is resized.

  Using a canvas also avoids having to teleport the cactus manually or define a constant for the width of the playfield - we take advantage of the fact that when a canvas' width is set to an invalid value (such as -1), it gets reset to 300. This has it naturally looping from 0 to 300 when decremented.

  The `<canvas>` element is also wrapped in a small no-op container. If we didn't wrap the canvas and instead just put a letter after it like in the original version, that letter would be consumed as the "alt text" for the canvas and wouldn't get rendered. Wrapping the opening `<canvas>` tag in any other element forces the parser to close the canvas, and is cheaper than spelling out the closing `</canvas>` tag. In the 135-character version, the `<q>` element is used instead to wrap the canvas in quote characters. Since that's a modifier applied to the canvas itself, it doesn't require that the canvas be closed.
