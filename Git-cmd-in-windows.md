# To load project

## Download and install git
Either:
* Git CMD
    * When you commit things, it might open the commit message using Vim. You can however change the text editor.
* Github for desktop and use Git Shell or the desktop version.
    * NOTE: Git Shell might not work with Windows 10 currently...

## Select directory you use your project in
```
mkdir D:/H1234
cd D:/H1234
```

## Clone git repository there
```
git clone https://asdsad.cdsa.com/
cd repository
```

## Change branch

```
git checkout master
```
> You're in master branch now

## New branch

To create new functions, please make a new branch and we add the new stuff to master branch later together. Unity binaries might mix up in a weird ways so we want to avoid this.

```
git checkout -b newBranch
```
> You're in new branch, that you created from old branch

### To check your current branch

```
git branch
> Lists all branches
```

## You've made a new thing, lets push the data to github

```
git add *
git commit
```
It opens a text editor and you add a text of line as commit message.
If it opens vim version, you can save the file in following procedure

> Press Esc    
Write :wq

Now your vim saves and exits vim editor.

```
git push
```
> Your data is in github now!

## To pull new data from github, go to your github folder in git cmd

```
git pull
```
> Pulled changed data from github, conserning the current branch.

### If you have trouble about pulling your data, reload the whole data from there using

```
git reset --hard HEAD
git pull
```

