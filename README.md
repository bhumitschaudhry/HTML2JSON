# HTML to JSON

A simple, single-page web application that converts HTML markup into a structured JSON representation. Parse and analyze HTML structure programmatically with real-time conversion.

## Features

- **Real-time Conversion** - JSON output updates automatically as you type HTML
- **Syntax Highlighting** - Color-coded JSON output for better readability
- **Sample Data** - Load sample HTML structure for quick testing
- **Quick Actions** - Clear input, copy to clipboard, and export as JSON file
- **Responsive Design** - Works on desktop and mobile devices
- **Dark Theme** - Clean interface optimized for code viewing
- **No Dependencies** - Runs entirely in the browser, no server required

## How to Use

1. Open `index.html` in any modern web browser
2. Paste your HTML code into the left pane labeled "HTML"
3. The JSON representation automatically appears in the right pane labeled "JSON"
4. Use the buttons to:
   - **Sample** - Load a sample HTML structure
   - **Clear** - Empty the input
   - **Copy** - Copy JSON output to clipboard
   - **Export .json** - Download the JSON as a file

## Example

### Input (HTML)
```html
<div class="container">
  <h1>Title</h1>
  <p>Paragraph text</p>
</div>
```

### Output (JSON)
```json
{
  "tag": "div",
  "attributes": {
    "class": "container"
  },
  "children": [
    {
      "tag": "h1",
      "attributes": {},
      "children": ["Title"]
    },
    {
      "tag": "p",
      "attributes": {},
      "children": ["Paragraph text"]
    }
  ]
}
```

## Browser Requirements

Any modern browser supporting:
- DOMParser API
- ES6+ JavaScript
- CSS Grid and Flexbox

## License

MIT
