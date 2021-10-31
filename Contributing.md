# Contributing with icons

If you're a designer and you're willing to collaborate by showing your icons to the world you're more than welcome!!

Please follow these few conventions:

1. We're using SVG or PNG-24 but we prefer SVG if possible.
1. 32x32
1. Add a 2 pixel margin around it.
1. Center the icon.
1. It must be transparent.
1. Avoid using white color `(#ffffff)` in icons. Use a light gray instead `(#d2d2d2)`.

For the folder icon color, follow these steps: 
1. Choose a color from the overlaying icon that will have the greatest contrast with the overlaying icon when applied in the background.
1. Once you picked the color, inspect it in `Illustrator's` color picker, observe the `H` value and apply the **same value** in the `H` field of the **background icon**.

The `default_folder` icon has a starting value of 35 and the `default_folder_opened` has a starting value of 36. The final value of H for default_folder has to be the same as the `H` value of the color you picked from the **overlaying icon** and the final value of `H` for `default_folder_opened` has to be +1 of the `H` value of the color you picked from the overlaying icon.

Note here that entering the exact number (42) in the `H` field in `Illustrator` does not take that number. In many cases, you have to enter 2 or 3 numbers higher in order for `Illustrator` to take the correct number, due to some adjusting calculations it does.

## Recommended Settings for Adobe Illustrator.
In case you're using Adobe Illustrator use `Export for Screens` with the following configuration:

- styling: inline style
- images: preserve
- object IDs: layer names
- decimal: 2
- minify & responsive

**This feature is available in Adobe Illustrator CC 2015 or higher**