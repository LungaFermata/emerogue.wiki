## Introduction
This guide will walk you through using GitHub actions to compile a version of emerald rogue containing your own edits.  
If you wish to compile locally consult <https://github.com/Pokabbie/pokeemerald-rogue/blob/expansion-dev/INSTALL.md>.  
For information or tutorials not specific to emerald rogue's mechanics, e.g. maps, music etc. [The Rom Hacking Hideout](https://github.com/rh-hideout/pokeemerald-expansion), [Team Aqua's tutorial series](https://www.pokecommunity.com/threads/announcing-a-gen-iii-romhacking-video-tutorial-series-for-beginners.475900/) and their discords are excellent resources, alongside the [PokeCommunity forums](https://www.pokecommunity.com/forums/decomps-disassemblies.436/). [Pret](https://github.com/pret/pokeemerald/) can be consulted for questions about decomps in general as opposed to rom hacking.

To follow this tutorial you will need a GitHub account, it is also recommended to get a desktop GitHub manager such as GitHub Kraken or GitHub Desktop and for larger changes or projects you may also want a code editor which has integration for these managers and extensions for any coding languages you will be working with e.g. VScode. You can bypass the work of this tutorial by forking this repository, which is almost identical to Mocha's patch but with return added to the moveset of most pokemon but if you are planning extensive changes I would recommend against it.

## 1. Select the repository of the patch you want to work from (and make a GitHub account if you don't have one)
2.0.1<sup>[1](https://github.com/LungaFermata/emerogue/wiki/Guide-to-Compiling-Emerald-Rogue-with-GitHub-Actions#footnotes)</sup> : <https://github.com/Pokabbie/pokeemerald-rogue/tree/expansion-dev>  
2.0.2 (mocha)<sup>[2](https://github.com/LungaFermata/emerogue/wiki/Guide-to-Compiling-Emerald-Rogue-with-GitHub-Actions#footnotes)</sup> : <https://github.com/DepressoMocha/emerogue>  
The repository not only contains the source code you need, but is already indexed by GitHub, meaning you can use the search bar at the top right to filter through the entire repository to find files and snippets of code of interest to you.
And please check the footnote for your chosen branch.


## 2. Create a fork of the repository (Image 1)
<img alt="1" src="https://github.com/user-attachments/assets/ccc2618f-e758-453e-94ac-3687438c6aaf" />

This will give you your own version of the repository where you can freely make changes without effecting anyone else, though as alluded to earlier, you likely will be unable to search through it in the same way as the repo you just forked from, so keep it open in another tab. Make sure to go to the actions tab (Image 2) and enable them.
<img alt="2" src="https://github.com/user-attachments/assets/f0980fe1-a6aa-4d4c-8f2a-1d7c81368199" />

## 3.  Download GitHub Kraken or GitHub Desktop and a code editor of your choice
This will help managing commits, multiple branches, and avoid running a GitHub action for every file change but if you are making small changes to small files the native GitHub in browser editor may work. If you are comfortable using the command line feel free to do so but this guide assumes minimal familiarity with GitHub.

## 4. Implement the workflow action
Copy [Makefile](https://github.com/LungaFermata/emerogue/blob/main/Makefile) and [.github\workflows\build.yml](https://github.com/LungaFermata/emerogue/blob/main/.github/workflows/build.yml) from repository to your default branch, overwriting the files in the same location. The Makefile changes should be minimal, as it is only done to ensure it produces files of the same name which the GitHub action expects.

## 5. Start making changes
Best practice is to try keep individual commits isolated to one thing, so that you can easily roll them back and others can easily merge the changes into their own repositories. Image 3 shows how you can do this after the fact in GitHub desktop.
<img alt="3" src="https://github.com/user-attachments/assets/4bf00107-4afb-46c8-ba86-2747076b9e4f" />

For those new to GitHub this doesn't necessarily mean each file should be commuted separately, instead changes should be grouped into commits based on what their goal is. e.g. the Makefile and build.yml should ideally be in the same commit, as the goal of both changes is the same, and each change relies on the other. Make sure to push your commits once you are finished, image 4 shows how to do so on GitHub Desktop.
<img alt="4" src="https://github.com/user-attachments/assets/bedf6a81-3854-481d-9470-cf788679686a" />


## 6. Run workflow, wait for it to complete, and download the emerogue artifact (Image 5)
<img alt="5" src="https://github.com/user-attachments/assets/b723779f-2d2f-40c1-a333-868e7c1fc53a" />

Navigate to the "actions" tab of your GitHub and select the "compile" workflow on the right then click the "run workflow" button. This tends to take 4-5 minutes with tests disabled (which they are by default, this can be changed in the build.yml file). Once it finishes you can select the workflow and download your custom version of the hack, ready to run (image 6). The artifacts will expire after 1 day, but to be safe I do recommend deleting them manually after you have downloaded what you need.
<img alt="6" src="https://github.com/user-attachments/assets/695273b0-ae23-470a-a06e-53967d21070e" />



If the workflow fails you can select the failed attempt, then select build on the sidebar under jobs or above the error code to show the logs (image 7).
<img alt="7" src="https://github.com/user-attachments/assets/07f459d9-ba40-4c7a-9155-4c5724e854ea" />

If you search for "error" then look through the results from bottom to top you can quickly locate what went wrong (image 8). If the error is related to quickmaps (as in image 8) view footnote 2.
<img alt="8" src="https://github.com/user-attachments/assets/8ea22fd9-0360-4498-9cd8-5be789dfe8a4" />

## Footnotes
1. The expansion dev branch of Abbie's repo contains the fixes she was working on but had not compiled into a released patch at the time she stepped away from the project, the version number it uses is technically 2.0.2 and will appear as such in game.  

2. The quick maps added by the mocha patch (e.g data/maps/Rogue_Route_QuickMap0) cause the workflow to throw an error and fail. If working from the mocha patch go to the quick map folders and create a copy of the "scripts.json" file in each folder and replace the extension of the copy with .pory ("scripts.pory").