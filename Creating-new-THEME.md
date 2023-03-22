### Creating new theme is very easy. Here's how you do it:

1. Head to the directory `src/styles/`
2. Open themes.css with your favorite IDE (or notepad if fancy)
3. You can follow some examples there to create your own but here's a better template for you to create your own:
```css
[data-theme="name-of-the-theme"] {
  --primary-color: #hexcode; /* rgb, hsl, normal name colors and all that are fine */
  --secondary-color: #hexcode; /* rgb, hsl, normal name colors and all that are fine */
  --text-color: #hexcode; /* rgb, hsl, normal name colors and all that are fine */
}
```
4. Once that's done, you can quickly push your project and GitHub actions will build your site.

### How does this work automatically?

There's a script called extractThemes.js inside `src/scripts/` and that helps to extract the data-theme value using RegEx from themes.css