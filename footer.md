## Footer Fixed at the Bottom (Small Content Pages)

Ensure the footer always sticks to the bottom of the viewport, even when the main content is short.

1. Set `margin-top: auto` on the footer section from the **Style** tab.
2. Add the following code in the **Custom CSS** modal:

```css
div#preview-container > div {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
```

This makes the page container stretch to at least the full viewport height and uses a flexbox column layout, allowing `margin-top: auto` on the footer to work correctly.

---
