This post will walk you through using github actions to compile a version of emerald rogue containing your own edits. If you wish to compile locally consult <https://github.com/Pokabbie/pokeemerald-rogue/blob/expansion-dev/INSTALL.md>. If you ever need information not specific to emerald rogue [The Rom Hacking Hideout](https://github.com/rh-hideout/pokeemerald-expansion), [Team Aqua's tutorial series](https://www.pokecommunity.com/threads/announcing-a-gen-iii-romhacking-video-tutorial-series-for-beginners.475900/) and their discords are excelent resorces, alongside the pokecommunity forums <https://www.pokecommunity.com/forums/decomps-disassemblies.436/>. Pret <https://github.com/pret/pokeemerald/> can be consulted for questions about decomps in general as opposed to rom hacking.

1. Select the repository of the patch you want to work from (and make a github account if you don't have one)
2.0.1*: <https://github.com/Pokabbie/pokeemerald-rogue/tree/expansion-dev>
2.0.2 - mocha**: <https://github.com/DepressoMocha/emerogue>
The repository not only contains the source code you need, but is already indexed by github, meaning you can use the search bar at the top right to filter through the entire repository to find files and snipits of code of interest to you.

2. Create a fork of the repository (Image 1)
This will give you your own version of the repository where you can freely make changes without effecting anyone else, though as alluded to earlier, you likely will be unable to search through it in the same way as the repo you just forked from, so keep it open in another tab. Make sure to enable actions in your new repository (Image 2).

3.  Download GitHub Kraken or GitHub Desktop and a code editor of your choice
This will help managing commits, multiple branches, and avoid running a github action for every file change but if you are making small changes to small files the native github in browser editor may work.

4. Implement the workflow action
Copy Makefile and .github\workflows\build.yml from this repository to your default branch <https://github.com/LungaFermata/emerogue/tree/moka-dev>

5. Start making changes
Best practice is to try keep individual commits isolated to one thing, so that you can easily roll them back and others can easily merge the changes into their own repositories. Image 3 shows how you can do this after the fact in github desktop. For those new to GitHub this doesn't nessicarily mean each file should be commited seperately, instead changes should be grouped into commits based on what thir goal is. e.g. in the next step, the Makefile and build.yml should ideally be in the same commit, as the goal of both changes is the same, and each change relies on the other. If you are using github desktop, click the "push origin" button (image 4) when you are done.

6. Run workflow, wait for it to complete, and download the emerogue artifact (Image 5)
Navigate to the "actions" tab of your github and select the "compile" workflow on the right then click the "run workflow" button. Once it finishes you can download your custom version of the hack, ready to run (image 6).
If the workflow fails you can select the failed attempt, then select build on the sidebar under jobs or above the error code to show the logs (image 7). If you search for "error" you can quickly locate what went wrong (image 8). If the error is related to quickmaps (as in image 8) view the mocha patch asterisks.

*the expansion dev branch of abbie's repo contains the fixes she was working on but had not compiled into a released patch at the time she stepped away from the project, the version number it uses is techincally 2.0.2 and will appear as such in game.

**the quick maps added by the mocha patch (e.g data/maps/Rogue_Route_QuickMap0) cause the workflow to throw an error and fail. If working from the mocha patch go to the quick map folders and create a copy of the "scripts.json" file in each folder and replace the extention of the copy with .pory ("scripts.pory").