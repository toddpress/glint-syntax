# Glint Syntax Highlighting

A tiny, zero-ceremony VS Code extension that gives **first-class syntax highlighting** inside Glint’s ``html`` tagged template literals.

No compiler.
No tokenizer.
No grammar files.

VS Code already ships with a full HTML grammar — we simply tell it to apply that grammar inside Glint templates.

---

## Example

```js
const App = () => html`
  <section>
    <h3 class="text-lg">Glint MVP v1.4.0</h3>
    <p>Signals, templating, component system, and TaskBoard demo.</p>
  </section>
  <tsp-counter start="5" />
`;
```

---

## Features

- Full HTML syntax highlighting inside tagged template literals
- Works in JavaScript and TypeScript
- Zero config, zero build steps
- Pure semantic-token contribution — simple, stable, minimal

---

## Installation (local)

1. Install `vsce` if you haven't:

   ```sh
   npm install -g @vscode/vsce
   ```

2. Package the extension:

   ```sh
   vsce package
   ```

   This creates:

   ```
   glint-syntax-0.0.1.vsix
   ```

3. Install it:

   ```sh
   code --install-extension glint-syntax-0.0.1.vsix
   ```

4. Reload VS Code.

You now have first-class Glint template highlighting.a

---

## License

MIT
