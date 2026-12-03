# Using this Repo


### Installing this repo into your `.termux` Folder as a submodule

```
git submodule add --name colors -b termux https://github.com/8rents/colors
```

The `termux` branch of this repository is designed to be imported into the `Termux` repository as a submodule.

The relative symlink already exists, linking the `premade` directory to `.submodules/termux-styling/app/src/main/assets/colors`. Make sure when you `clone` the `termux` repository to use `--recurse-submodules` flag.

### Folders in this repo

```
$HOME/dotfiles/termux/colors
```

This directory holds all color informtion.

- `premade` holds themes that are included in the termux styling  app.
- `custom` holds themes I've made or modified
- `screenshots` holds screenshots for quick reference
- `favorites` holds symlinks from the `custom` and `premade` folders to keep a curated collection.

## Making a Loaded Symlink

To avoid long symlink paths, you can create a `loaded` symlink and then update that symlink instead of perpetually relinking to the .termux folder.

1. *from the .termux/colors directory*

   ```
ln -s custom/2blu/color.properties loaded.properties
   ```

2. *from the ,termux directory*
   ```
ln -s colors/loaded.properties colors.properties
   ```

3. Run

   ```
   termux-reload-services
   ```

### Using the loaded symlink to change rhe scheme in one line

Now to change a scheme simply run:

   ```
   custom/fuck-her-in-the-face/colors.property loaded.properties && trs
   ```

   and that'll update ur lame little color scheme in 1 line

## A decent color preview

After setting a new scheme however you want to, run this one liner to see a bunch of colors to gauge your waste of time work by.

```
trs && neofetch $$ lll && llt2 && lllltime
```