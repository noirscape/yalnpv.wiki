Adding your Graphics pack to `dwarffortressnsis` is not hard. In fact, it's quite easy. This page aims to help you understand how it works.

# Requirements
* Your graphics pack.
* [NSIS Portable (unicode).](http://portableapps.com/apps/development/nsis_portable) (optional, only if you want to compile it yourself)
* [`git` installed on your computer.](https://git-scm.com/downloads)
* A github account.
* Notepad++

This guide assumes that you have installed NSIS Portable somewhere you can find it, and have `git` installed to your PATH (so you can use it in cmd). Otherwise use `git` bash.

# The actual steps.
**Read all the steps first before you start. If something doesn't work later, don't continue.**

## Step 1
We'll start by forking this repository. A fork is a copy of all the existing code, but instead it's assigned to your own username. To fork this repository, just click 'Fork' at the top of the window. If you have any GitHub organizations, you can also choose to fork it to an organization instead.

## Step 2
Next we're gonna clone your fork to your PC. To do this, first visit your Fork. It will be located under your GitHub repositories, but will have a special icon to distinguish it from other repositories. Once you have visited it, copy the HTTPS link (found under 'Code') to your clipboard.

Next open up a cmd window in your Documents, by going to your Documents and shift-rightclicking and choosing 'Open a command window here'. Next enter the following command (replace clipboard with your what you just copied!):

    git clone <clipboard>

This will create a directory called `dwarffortressnsis` and in it you will find the code that you're gonna work with.

## Step 3
Copy over your graphics pack to the `dwarffortressnsis` folder. Make sure to place it in a subfolder like so (replace graphicspackname with the name of your graphics pack:

     dwarffortressnsis/<graphicspackname>

## Step 4
Now that you've added your graphics pack, commit it. (This will be useful later on. Serparating this commit and the commit you used for your installer makes it easier to comment the on installer code later on if it can't be compiled). To do this, go back to your cmd window and enter the `dwarffortresssnsis` folder by doing `cd dwarffortressnsis`. Next run the following commands in order:

    git add -A
    git commit -m "Added graphics pack."
    git push origin master

A quick explanation: `git add -A` stages your graphics pack for commit, `git commit -m "Added graphics pack.` commits it with the message "Added graphics pack" and `gith push origin master` will send your commits to GitHub. (You will be asked to login on your GitHub account during commit).

## Step 5
Now we add the code to the installer. Open up `dwarffortress.nsi` and go to the line that says `Variables`. Below that are a lot of `Var` lines. Add yours at the bottom of those lines. The line should look like this:

    Var graphicspack

Note: **Var must be unique! If you use an existing Var, you will run into errors when compiling**

Now scroll down to the line that says `Section Group "Graphics Packs"`. In here you will find all existing code for already added graphics packs. Graphics packs are sorted by alphabetical order by default, with the exception of ASCII (which is always active and at the top) and Dotted tiles (which is always below ASCII).

A graphics pack is defined in a `Section`. Find your location between them and add the following lines:

    Section /o "graphicspackname" SECXX
        SetOutPath "$INSTDIR"
        SetOverwriteOn
        File /r "graphicspackfolder/*"
        SetOverwriteOff
    SectionEnd

You will need to make the following modifications to this code block:

* Replace graphicspackname with the name of your graphics pack.
* Replace graphicspackfolder with the name of the folder we copied in step 3. Make sure to leave the slash and * at the end!

Lastly scroll all the way down to section descriptions and add this line underneath the last SEC (Before it changes to G):

     !insertmacro MUI_DESCRIPTION_TEXT ${SECXX} "Description"

Change description to a short line describing your graphics pack. Also take note of the amount SEC is currently at.

Now use Ctrl-F and go to the replace tab. Enter `SECXX` in the "search for" line and in the "replace with" line enter SEC and increment the current number SEC is at by one. Example:

SEC is currently at 20. If I would add my graphics pack to it, I would do it like this:

    search for: SECXX
    replace with: SEC21

Next click on replace all and then close the search and replace window.

## Step 6
_Step 6 is optional, but it is recommended that you do it anyway, in case you're concerned about Licenses._

If you have a license on your graphics pack, you will want to have a user agree with it during installation. If so, then this step is for you.

Open up `graphicspacks.txt` in Notepad and add your License at the bottom. Save and close the file.

## Step 7
Finally we're done! Go back to your cmd window and run the following commands (you should know what they are from the previous time we did this):

    git add -A
    git commit -m "Added installer code for graphics pack."
    git push origin master

## Step 8
Now that you have added the code for your graphics pack to your fork, how about we commit the fork back to this repository? To do so, you will need to make a Pull Request. To do this, go to "Pull Requests" (on this repository!) and click on "New Pull Request". Leave `master` on the left, and on the right choose your fork to compare with. It will show you all the changes you made to the fork. Chances are it will also say "Able to merge" (if it doesn't, don't worry, merging will still be possible, I just have to do it manually).

In any case, click on Create Pull Request. Fill in a title and optionally give a comment on your changes. To view an example of a Pull Request look at this page: https://github.com/ev1l0rd/dwarffortresnsis/pull/5.

The example shown was denied. That means I didn't accept it. If it is merged, it will say so. Here are the steps I do before merging:

* Check wether code for your pack was inserted alphabetically.
* Check if you didn't use a forbidden Var (NSIS doesn't allow all Vars to be used).
* Compile the code using Portable NSIS.

If I run into any issues, I will comment on them. Change the issues and commit them using the block below and I will accept the request. (Minor things will not cause me to deny the request, I will fix those afterwards.)

    git add -A
    git commit -m "Fixed pull request issues."
    git push origin master

**Remember! I'm only human. Pull Requests take time before I look at them. I will typically reply within 24 hours. If it's longer, I'm not able to access GitHub due to network issues/IRL stuff. Bear with me on that.**