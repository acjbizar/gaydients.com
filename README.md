# [Gaydients](https://gaydients.com/)

Homage to the rainbow flag. Website + domain name, 2017.

![Screenshot.](https://netplasticism.com/images/screenshot-1024x768-569.jpg)

## Implementation

The artwork is self-contained in `www/index.html`. The initial horizontal rainbow is unchanged. Each click, tap or native keyboard activation generates a gradient using the original six fixed rainbow colors in order and the original randomized stop positions. Horizontal, vertical, diagonal and circular radial gradients remain equally probable.

One native button covers the entire viewport; there are no separate touch handlers or external runtime dependencies. The initial gradient also works without JavaScript, and older CSS gradient syntaxes are supported where available. Retired Universal Analytics tracking has been removed without replacement.
