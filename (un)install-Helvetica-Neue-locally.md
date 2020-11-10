On Ubuntu, (un)installing Helvetica Neue is especially useful to check if webfont is successfully loaded on websites using Boosted while remaining able to work on internal docs for Orange using Helvetica Neue.

**Pre-requisite**: you should have downloaded Helvetica Neue `.ttf` fonts and have it in `~/Téléchargements/Helvetica/*`. If you prefer to use another directory, ensure to fix paths in the following script.

The script is the following, to add to your `.bashrc` or `.zshrc`:

```sh
function togglehelvetica() {
    if [ -e ~/Téléchargements/Helvetica/HelvNeue75_W1G.ttf ]
    then
        mv ~/Téléchargements/Helvetica/HelvNeue*.ttf ~/.local/share/fonts/
        echo "Clearing font cache…"
        fc-cache -f
        echo "Checking… You should see a few Helvetica styles listed below:"
        fc-list : family | grep "Helvetica"
        echo "Helvetica Neue is installed again."
    else
        mv ~/.local/share/fonts/HelvNeue*.ttf ~/Téléchargements/Helvetica/
        echo "Clearing font cache…"
        fc-cache -f
        echo "Checking… Should confirm Helvetica is off."
        fc-list : family | grep "Helvetica"
        echo "Helvetica Neue is off again."
    fi
}
```

You may then use `togglehelvetica` in your terminal to install or uninstall Helvetica Neue.

