# Contributing with icons

If you're a designer and you're willing to collaborate by showing your icons to the world you're more than welcome!!

Please follow these few conventions:

1. We're using SVG.
1. 32x32
1. Add a 2 pixel margin around it.
1. Center the icon.
1. It must be transparent.
1. Avoid using white color `(#ffffff)` in icons if possible. Particularly, if you don't have a border. Use a light gray instead `(#d2d2d2)`.
1. Try to keep the icon below 2KB if possible.

> Making a folder icon from an existing file icon? See [Making folder icons](FolderIcons): folder-icon-maker generates the folder icons and picks the color for you.

To pick the folder icon color by hand, follow these steps: 
1. Choose a color from the overlaying icon that will have the greatest contrast with the overlaying icon when applied in the background.
1. Once you picked the color, inspect it in `Illustrator's` color picker, observe the `H` value and apply the **same value** in the `H` field of the **background icon**.

The `default_folder` icon has a starting value of 35 and the `default_folder_opened` has a starting value of 36. The final value of `H` for `default_folder` has to be the same as the `H` value of the color you picked from the **overlaying icon** and the final value of `H` for `default_folder_opened` has to be +1 of the `H` value of the color you picked from the overlaying icon.

Note here that entering the exact number (42) in the `H` field in `Illustrator` does not take that number. In many cases, you have to enter 2 or 3 numbers higher in order for `Illustrator` to take the correct number, due to some adjusting calculations it does.

> Alternative: You can also use [SVGOMG](https://svgomg.net/) web service to produce an optimized version of an icon.

## Recommended settings for `Inkscape`

We recommend using [Inkscape](https://inkscape.org/) as it is open source, but if you have a licensed Adobe Illustrator software that's also ok.

To save the `svg` we recommend `saving it as optimized`:

![image](https://user-images.githubusercontent.com/696981/189476749-08b47756-5b2c-459b-a786-13d06877b77a.png)

![image](https://user-images.githubusercontent.com/696981/189476857-2276b8f0-783b-4f8a-9ce1-b4e781c446f4.png)

Then click Save, and then be sure that you have these options enabled:

<img width="500" height="475" alt="image" src="https://github.com/user-attachments/assets/0f3fa4ae-06d0-4f99-a506-dc33fc91344e" />

<img width="500" height="475" alt="image" src="https://github.com/user-attachments/assets/92d0449a-ddc3-4a8d-869b-1c47e4f62980" />

<img width="500" height="475" alt="image" src="https://github.com/user-attachments/assets/0af99c55-5483-4597-a46e-648e9e0e15c1" />

Click `Ok` and you're done!

## Recommended settings for Adobe Illustrator

In case you're using Adobe Illustrator use `Export for Screens` with the following configuration:

- styling: inline style
- images: preserve
- object IDs: layer names
- decimal: 2
- minify & responsive

**This feature is available in Adobe Illustrator CC 2015 or higher**