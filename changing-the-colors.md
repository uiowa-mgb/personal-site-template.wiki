If you want to change the colors edit the file `static/css/theme.css` there are four variables of interest:
1. `--r-primary` this is the primary color of the website (default red)
2. `--r-background` this is the background color of the website (default black/blue)
3. `--r-font` this is the color of the font
4. `--r-focus` this is the color of links when you hover on them. (default a slight orange)

[Google](https://www.google.com/search?hl=en&q=color%20picker) has a builtin color picker if needed. If you're feeling uninspired [coolors.co](https://coolors.co) has a fun little color scheme generator you can give a go.

So for instance if you wanted to go with the [official uiowa colors](https://brand.uiowa.edu/color) your `theme.css` file would look like:

```css
:root {
  --r-primary : #ffcd00;
  --r-background  :#000000;
  --r-font  :#fff;
  --r-font2   : var(--r-primary);
  --r-icons : var(--r-primary);
  --r-focus   : #ffd21a;
  --r-border        : var(--r-primary);
}
```

I haven't tried this color scheme it is quite possibly ugly. It is just an example.

## What if I want my sidebar to have a different font color?

Add this to the bottom of the `theme.css` file. You can do this to override any
property you want not just text color.

```css
#sideNav {
  --r-font  :#fff;
}
```
