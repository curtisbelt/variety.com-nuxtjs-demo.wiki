- https://tailwindcss.com/docs/
- https://www.npmjs.com/package/@curtisbelt/tailwindcss-extras
- https://github.com/curtisbelt/tailwindcss-extras

## Configuration

### Colors

- TODO: define color naming rules. stick to tailwind default color names and a 100-900 scale.

- TODO: expand on brand color naming, why it matters. "Colors just want to be themselves" For example, if a brand color is red. You might configure your `red-#00` to match and call it good. But think about if your brand color ever change to green. Sure, you can rename all `red-#00` to `green-#00` but what if you already had green set at a specific hue? And if you used red-500 on a warning dialog, now it's going to be a green warning dialog.

These tools made it easy to setup a custom Tailwind CSS color palettes.

- https://javisperez.github.io/tailwindcolorshades/
- https://meyerweb.com/eric/tools/color-blend/#231F20:E1E5E6:9:hex

#### Naming Your Colors

Tailwind uses literal color names (like red, green, etc.) and a numeric scale (where 100 is light and 900 is dark, with 500 being your base color) by default.

#### Variety Colors

https://javisperez.github.io/tailwindcolorshades/#/?brand-yellow=ffec00&brand-teal=283841&teal=688B8F&blue=417ef4&brand-red=D71440&orange=F47E37&gray=828283&tv=1



## Tooling

### VSCode: Tailwind CSS Autocomplete

- https://github.com/bradlc/vscode-tailwindcss

The author is also planning to open source his `tailwindcss-language-server` soon, and is working on intelligent class sorting (https://discordapp.com/channels/486935104384532500/545695128640028684/648521903836889088).


### Classes Sorter

There is a prettier plugin recently created that claims to sort tailwind classes. If this can be part of linting as well to enforce its use, this could be valuable for making complex styles easier by any developer jumping in.

**The author of VSCode TailwindCSS is working on his own version of this (above), that will probably be more reliable as it will be aware of your tailwind.config.js.**

- https://github.com/Acidic9/prettier-plugin-tailwind-classes-sorter

