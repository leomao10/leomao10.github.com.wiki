#MacVim

Vim in Mac

## Installation

Simply install macvim using homebrew:

` sudo brew install macvim`

and follow the instructions in [dotfiles](https://github.com/mynameisrufus/dotfiles) to setup MacVim

## First Try

open your project with MacVim

```
cd ~/my_project
mvim .
```

Then you will see the NERDTree for your project. It would be a good to take few minus time to look at NERDTree's help.

## Useful Keys for NERDTree
* Open NERDTree: `:NERDTree`
* Open a new split: `i`

## CTags

Create CTags for a Rails project
```
ctags -R --exclude=.git --exclude=log * ~/.rvm/gems/ruby-head/*
```