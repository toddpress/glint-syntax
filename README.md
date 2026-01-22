# Glint Syntax Highlighting

A tiny, zero-ceremony VS Code extension that gives **first-class syntax highlighting** inside Glint’s ``html`` tagged template literals.

No compiler.
No tokenizer.
No grammar files.

VS Code already ships with a full HTML grammar — we simply tell it to apply that grammar inside Glint templates.

---

## Example

```js
import { define, html } from 'glintjs';

define('my-counter', (ctx) => {
  const { state } = ctx;
  const count = state.signal(0);
  const doubled = state.computed(() => count() * 2);

  const increment = () => count(count() + 1);

  ctx.view(() => html`
    <section>
      <h3 class="text-lg">Glint Example</h3>
      <p>Web Components that don't completely suck!</p>
    </section>
    <button onclick=${increment}>
      Count: ${count()}<br> 
      Doubled: <kbd>count</kbd>&times;2 = ${doubled()}
    </button>
  `)
})
```

---

## Features

- Full HTML syntax highlighting inside tagged template literals
- Works in JavaScript and TypeScript
- Zero config, zero build steps
- Pure semantic-token contribution — simple, stable, minimal
- Completely untested!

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

You now have first-class Glint template highlighting. Yeeeehaw! 🤠

---

## License

MIT
