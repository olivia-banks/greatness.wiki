# Script Example
Pretend to be me. No, not lierally. That would be dellusional. But you know what I mean. Anyways, lets say we have the following files:
1. ~/.bashrc
2. ~/.zshrc
3. ~/.config/alacritty/alacritty.yml
4. ~/.config/starship.toml

Granted, I have more dotfiles, such as X config files, but lets not worry about those. Lets go through the steps in order to create greatness!

## Adding
To add your files, just run `great add`:
```bash
great add ~/.bashrc ~/.zshrc ~/.config/alacritty/alacritty.yml ~/.config/starship.toml
```

## Packages
Greatness supports automatic package installation! If your .zshrc requires the command fortune, simply do:
```bash
great package add fortune
```
But on Arch Linux, fortune isn't in the main repos! And the package name is not `fortune` its `fortune-mod-archlinux`!!! Whatever shall we do? This!
```bash
great package add yay:fortune:fortune-mod-archlinux
```
Then do this to install the packages without repulling:
```bash
great package jog
```

## Encryption
Encryption is not implemented yet. I just need to figure out how `rust-crypto` works.... **PRs welcome**!

## Scripting
Lets also assume I want to keep tabs on a person named Astrid Greenwood, but I don't really know her name at the time of writting. I might as well add it into a script later...  
*~/.greatness/scripts/names.lua*
```lua
function process(data, filename)
    if string.find(data, 'COMMENT: Managed by Greatness!') then
        data = 'COMMENT: Managed by Greatness!\n\n' .. data
    end

    data = string.gsub(data, [[{{ astrid:lastname }}]], 'greenwod')
    data = string.gsub(data, [[{{ mack:firstname }}]], 'will')

    return data
end
```
*[old] ~/.astrid.data*
```sql
NAME: astrid {{ astrid:lastname }}
LOCATION: northern canada
SITUATION: lost in the quiet apocalypse
EX-SPOUSE: will mackenzie
```
*[new] ~/.astrid.data*
```sql
COMMENT: Managed by Greatness!

NAME: astrid greenwood
LOCATION: northern canada
SITUATION: lost in the quiet apocalypse
EX-SPOUSE: will mackenzie
```

*run*
```bash
great script assign ~/.astrid.data names.lua # Don't provide the full name to the script file
```

Bang! Now run `great jog` to rerun the script files, or `great pull` will do it for you if you push and repull.

## Packing
In order to push your dotfiles to a remote, you must first pack them:
```bash
great pack
```

## Pushing
In order to commit, it is recomended you use
```bash
great prompt
```
From there, run git commands as normal. All you need to do is set up a remote and push! This may be automated in the future. Other wise, you can add, set your origin, and push like so:
```bash
great git add
great git remote yourgithub/repo origin
great prompt # Then do git commit
great push
```

## Updating
Simply go back into the prompt:
```bash
greatness prompt
```

Then do:
```bash
git pull
```

After that, exit, and run:
```bash
great pull -m <your repo> # Here, -m means to replace the local repo with the stuff found in the remote.
```

Bang! All of your dotfiles are on your local machine.