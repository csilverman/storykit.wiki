* Figure
    * Figure: Image
* Sidenote

## Figure
Figures are one of the most versatile elements of Storykit. They're building blocks that can contain images, text, or both.

#### Markup
```
<figure>
Content goes here
</figure>
```

#### Modifying classes
* `extend--left`: The figure will take up the entire width of the main content area, and extend left to the edge of the window.
* `extend--right`: The figure will take up the entire width of the main content area, and extend right to the edge of the window.

### Figure: Image with sidecaption
The image with sidecaption pattern can take different forms, depending on the modifier classes applied to the figure.

## Sidenote
A sidenote sits in the left or right margins of the page. It could contain a pullquote, image, footnote—anything, really. As the page gets narrower, the sidenote will shift to sit in the middle of the main content—the content will flow around it.

#### Markup
```
<aside class="footnote place--right">
Content goes here
</aside>
```
#### Modifying classes
* `place--left`: Sidenote sits in left margin
* `place--right`: Sidenote sits in right margin

