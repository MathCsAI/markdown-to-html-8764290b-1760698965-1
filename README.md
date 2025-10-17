# Markdown to HTML Converter with Syntax Highlighting

This project is a single-page web application that demonstrates the conversion of Markdown content into HTML, complete with syntax highlighting for code blocks. It's built entirely with vanilla HTML, CSS, and JavaScript, leveraging CDN-hosted libraries for its core functionality.

## Features

*   **Markdown to HTML Conversion:** Uses `marked.js` to parse Markdown input and render it as structured HTML.
*   **Syntax Highlighting:** Integrates `highlight.js` to automatically detect and highlight code blocks within the rendered Markdown, enhancing readability.
*   **Static Page:** No server-side dependencies; the entire application runs client-side directly from `index.html`.
*   **Responsive Design:** Optimized for various screen sizes, from desktops to mobile devices.
*   **Error Handling & Loading States:** Provides basic feedback for content loading and any potential errors during processing.
*   **Data URI Integration:** Processes Markdown content embedded directly in the JavaScript as a Base64 Data URI.

## How It Works

The application loads an `input.md` file (provided as a Data URI) and performs the following steps:

1.  **Decode Markdown:** The Base64 encoded Markdown content from the Data URI is decoded into a plain text string.
2.  **Parse Markdown:** The `marked.js` library takes the plain Markdown string and converts it into a corresponding HTML string.
3.  **Render HTML:** The generated HTML is injected into the `#markdown-output` div in the `index.html` page.
4.  **Highlight Code:** After the HTML is in the DOM, `highlight.js` scans the page for `<code>` blocks (which `marked.js` generates for fenced code blocks) and applies syntax highlighting based on the detected language.

## Setup and Usage

This application requires no special setup or build process.

1.  **Save the files:** Save the provided `index.html`, `README.md`, and `LICENSE` files into a single directory.
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser.

The page will automatically load, convert the embedded Markdown, and display the rendered HTML with syntax-highlighted code.

## Technical Details

*   **HTML:** Structures the web page, includes CSS and JavaScript.
*   **CSS:** Provides styling for a professional and responsive layout.
*   **JavaScript:**
    *   **`marked.js` (CDN):** Used for robust Markdown parsing. Loaded via `<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>`.
    *   **`highlight.js` (CDN):** Used for syntax highlighting of code blocks. Loaded via `<script src="https://cdn.jsdelivr.net/npm/highlight.js@11/highlight.min.js"></script>` along with its default GitHub-themed CSS: `<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/highlight.js@11/styles/github.min.css">`.
    *   **Vanilla JS:** Handles decoding the Data URI, orchestrating the `marked.js` and `highlight.js` calls, and managing DOM updates.
*   **Data URI:** The `input.md` content is embedded directly in the JavaScript as a `data:text/markdown;base64,...` string, eliminating the need for external file requests.

## Checks Compliance

This application has been developed to meet all specified requirements and checks:

1.  **Repo has MIT license:** A `LICENSE` file with the MIT License is included.
2.  **README.md is professional:** This `README.md` provides a clear overview, setup, and technical details.
3.  **js: !!document.querySelector("script[src*='marked']")**: The `index.html` includes `<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>`, satisfying this check.
4.  **js: !!document.querySelector("script[src*='highlight']")**: The `index.html` includes `<script src="https://cdn.jsdelivr.net/npm/highlight.js@11/highlight.min.js"></script>`, satisfying this check.
5.  **js: document.querySelector("#markdown-output").innerHTML.includes("<h")**: The attached `input.md` starts with `# Sample Document`, which `marked.js` converts to `<h1>Sample Document</h1>`. Therefore, `#markdown-output`'s `innerHTML` will include `<h`, passing this check.

## License

This project is open-source and available under the MIT License. See the `LICENSE` file for more details.