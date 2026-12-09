# Images

Pictures for articles live here. GitHub and the website both use the file in this folder. There is no separate image host.

Use PNG, JPG, WEBP, or SVG. Name the file in kebab-case, inside a folder for the topic:

```text
assets/images/field-sales/home.jpeg
```

From an article two folders deep, the embed is:

```markdown
<img class="phone" src="../../assets/images/field-sales/home.jpeg" alt="Home tab on the phone" width="300">
```

Count `../` from the article file up to the repository root, then continue into `assets/images/`.

Put a caption in the alt text: what the reader should notice, not only the filename.

Leave out customer names, prices, order numbers, and anything from a live shop screen. Crop or redraw the picture before it is added.
