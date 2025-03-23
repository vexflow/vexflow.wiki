# SVG
When you output an SVG score, VexFlow will create `<text>` elements for each music symbol.

If the music symbols look like empty squares, please check for the following issues:

## ❌ `font-family` of `<svg>` is overridden

VexFlow automatically sets the `font-family` of the `<svg>` element it creates. Make sure you don't have any CSS that overrides this `font-family`.

❌ This CSS may result in empty squares:
```css
svg {
    font-family: "Times New Roman";
}
```

❌ This CSS may result in empty squares, because the universal selector will affect svg text elements:
```css
* {
    font-family: "Arial";
}
```

## ... more to come ...

# ... more to come ...