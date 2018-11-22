I would like to announce a call of testing for the yad snap.  Yet Another Dialog is a program that allows you to display GTK+ dialog boxes from the command line or shell scripts.

![Screenshot](https://cdn.staticaly.com/gh/Lin-Buo-Ren/yad-snap/0291100a/snap/local/screenshots/demo-text.png)

## How to Install
([Don't have snapd installed?](https://snapcraft.io/docs/core/install))

### In Terminal
    # Install Snap #
    sudo snap install --channel=beta yad
    #sudo snap install yad
    
    # Launch the Application #
    snap run yad.yad
    snap run yad.yad-icon-browser

### The Graphical Way
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/yad)

## What is Working
* `--button`
* `--column`
* `--entry`
* `--field`
* `--form`
* `--text`
* `--title`

## What is NOT Working...yet
Check out the [issue tracker](https://github.com/Lin-Buo-Ren/yad-snap/issues) for known issues.

## What to Test
* Can you properly launch the application?
* Different use cases of YAD and verify if it works as expected
* Do you notice any problems during running the application?

## How to Contribute
Here's the source repository of the snap: https://github.com/Lin-Buo-Ren/yad-snap