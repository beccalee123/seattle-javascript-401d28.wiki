## Code Review
- repl link: **TODO: add link**
- see video for CSS: **TODO: add link**
CSS Notes:
- Main never contains content itself, it's a container FOR content
- For the warmup we should always start from the beginning
- Adding in `box-sizing: border-box;` on everything is helpful since it normalizes the box model
- Adding in `html, body { height: 100%; }` gives the body/html the full height of the viewport
- Never use actual black and actual white in your CSS since it hurts people's eyes

## Sass
- Sass becomes CSS
- It's a way of writing CSS that's easier to understand
- With Sass you can write nested selectors and it will render them as normal CSS
  - Items are nested in their parent element
- Sass has to go through a compiler
  - When you write React it compiles it for you
- You can use actual variables in Sass!
- Sass lets you adjust your colors by percentages. Cool!

Helpful links:
- https://www.sassmeister.com/
- https://sass-lang.com/

## Yesterday's Lab:
- Review the video! **TODO: add video link**
- Refactoring and modularizing to extremely small pieces is important for testing. Need to revisit!
- Should add `spy.mockRestore();` to testing
- Subscribers = loggers
- Event queue = events.js file

## TCP:
- HTTP: hypertext transfer protocol
  - In this case, protocol means rules
    - Http is the bucket protocol.
    - It's stateless. Doesn't remember what's been asked from session to session
    - In the letter analogy, the envolope always has the request, but the GET would be if the address was on the outside of the envelope, whereas the POST would put it on the inside
      - With GET, there are only 1000 characters allowed per string and POST can be unlimited size
    - HTTPS uses same protocol but it's encrypted
- TCP:
  - Protocol (related to UDP)
    - TCP essentially parses out data little by little so you eventually get the whole thing. It's not easy to go back tho
    - The first part sent over is typically meta data
    - TCP works with buffers!

## Today's Lab:
- We'll write a chat app using TCP
- We'll have to take a buffer, deconstruct it, and then tell it what to do