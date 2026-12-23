# AI Finder

A searchable directory of AI tools, built with plain HTML, CSS and JavaScript. It lists more than 50 tools for writing, images, video, audio, research and business, each with a short description and a link.

## Features

- Instant search by name or description
- Tool cards with a logo, a description and a link to the website
- Suggestions page
- No frameworks and no build step

## Run locally

Clone the repository and open `index.html` in a browser.

## Add a tool

Add an object to the `items` list in `script.js` and put its logo in `images/`:

```js
{
  name: "Tool name",
  imageUrl: "images/tool.png",
  url: "https://example.com/",
  description: "What the tool does."
}
```

## Author

Built by [Nuri Shkreli](https://shkrelinuri.github.io/portfolio/) ([shkrelinuri](https://github.com/shkrelinuri)), backend and web developer in Tirana, Albania.
