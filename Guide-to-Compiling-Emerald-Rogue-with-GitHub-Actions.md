This post will walk you through using GitHub actions to compile a version of emerald rogue containing your own edits. If you wish to compile locally consult <https://github.com/Pokabbie/pokeemerald-rogue/blob/expansion-dev/INSTALL.md>. If you ever need information not specific to emerald rogue [The Rom Hacking Hideout](https://github.com/rh-hideout/pokeemerald-expansion), [Team Aqua's tutorial series](https://www.pokecommunity.com/threads/announcing-a-gen-iii-romhacking-video-tutorial-series-for-beginners.475900/) and their discords are excellent resources, alongside the [PokeCommunity forums](https://www.pokecommunity.com/forums/decomps-disassemblies.436/). [Pret](https://github.com/pret/pokeemerald/) can be consulted for questions about decomps in general as opposed to rom hacking.

1. Select the repository of the patch you want to work from (and make a GitHub account if you don't have one)
2.0.1*: <https://github.com/Pokabbie/pokeemerald-rogue/tree/expansion-dev>
2.0.2 - mocha**: <https://github.com/DepressoMocha/emerogue>
The repository not only contains the source code you need, but is already indexed by GitHub, meaning you can use the search bar at the top right to filter through the entire repository to find files and snippets of code of interest to you.


2. Create a fork of the repository (Image 1)
<img width="1249" height="257" alt="1" src="https://github.com/user-attachments/assets/ccc2618f-e758-453e-94ac-3687438c6aaf" />
This will give you your own version of the repository where you can freely make changes without effecting anyone else, though as alluded to earlier, you likely will be unable to search through it in the same way as the repo you just forked from, so keep it open in another tab. Make sure to enable actions in your new repository (Image 2).
<img width="639" height="95" alt="2" src="https://github.com/user-attachments/assets/f0980fe1-a6aa-4d4c-8f2a-1d7c81368199" />


3.  Download GitHub Kraken or GitHub Desktop and a code editor of your choice
This will help managing commits, multiple branches, and avoid running a GitHub action for every file change but if you are making small changes to small files the native GitHub in browser editor may work.

4. Implement the workflow action
Copy Makefile and .github\workflows\build.yml from this repository to your default branch <https://github.com/LungaFermata/emerogue/tree/moka-dev>

5. Start making changes
Best practice is to try keep individual commits isolated to one thing, so that you can easily roll them back and others can easily merge the changes into their own repositories. Image 3 shows how you can do this after the fact in GitHub desktop.
<img width="396" height="514" alt="3" src="https://github.com/user-attachments/assets/4bf00107-4afb-46c8-ba86-2747076b9e4f" />

For those new to GitHub this doesn't necessarily mean each file should be commuted separately, instead changes should be grouped into commits based on what their goal is. e.g. in the next step, the Makefile and build.yml should ideally be in the same commit, as the goal of both changes is the same, and each change relies on the other. If you are using GitHub desktop, click the "push origin" button (image 4) when you are done.
<img width="859" height="656" alt="4" src="https://github.com/user-attachments/assets/bedf6a81-3854-481d-9470-cf788679686a" />


6. Run workflow, wait for it to complete, and download the emerogue artifact (Image 5)
<img width="1932" height="537" alt="5" src="https://github.com/user-attachments/assets/5c01a13b-afc4-44f9-a7ad-ca16029a0dd8" />

Navigate to the "actions" tab of your GitHub and select the "compile" workflow on the right then click the "run workflow" button. Once it finishes you can download your custom version of the hack, ready to run (image 6).
<img width="2539" height="763" alt="6" src="https://github.com/user-attachments/assets/9029029d-d678-4ac3-bdc1-3365ef31a130" />

If the workflow fails you can select the failed attempt, then select build on the sidebar under jobs or above the error code to show the logs (image 7).
<img width="1216" height="650" alt="7" src="https://github.com/user-attachments/assets/0a8d0fc7-09bb-4a57-b33c-c31174281dff" />
 If you search for "error" you can quickly locate what went wrong (image 8). If the error is related to quickmaps (as in image 8) view the mocha patch asterisks.
<img width="2506" height="1189" alt="8" src="https://github.com/user-attachments/assets/95f84aa1-e6e5-4ce8-897a-4385d0dc5ba5" />


*the expansion dev branch of Abbie's repo contains the fixes she was working on but had not compiled into a released patch at the time she stepped away from the project, the version number it uses is technically 2.0.2 and will appear as such in game.

**the quick maps added by the mocha patch (e.g data/maps/Rogue_Route_QuickMap0) cause the workflow to throw an error and fail. If working from the mocha patch go to the quick map folders and create a copy of the "scripts.json" file in each folder and replace the extension of the copy with .pory ("scripts.pory").