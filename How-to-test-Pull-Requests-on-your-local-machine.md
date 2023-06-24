## How to test new changes before they get merged
1. Create a GitHub account at github.com and log in.
2. Download and install the GitHub desktop app from [github.desktop.com](https://desktop.github.com/).
3. Clone the fa repository from [here](https://github.com/faforever/fa).
   - Click on `Clone or Download` and select `Open in Desktop`.
4. create an init file to run the game from your local repository
   - Download [this file](https://pastebin.com/zt2x1gC6) from pastebin.com and save it in `C:\ProgramData\FAForever\bin\`
   - Open the File with any Text editor app (I recommend using [Visual Studio Code](https://code.visualstudio.com/)) and change [line 177](https://i.imgur.com/38PmR0Q.png) so it will direct to the location of your local fa repository
   - [Create a Shortcut](https://i.imgur.com/6IQ4PZ6.png) to the ForegedAlliance.exe located in `C:\ProgramData\FAForever\bin` and add ` /init init_faf_dev.lua /log dev.log` to the shortcut destination
5. Use the GitHub desktop app to [check out any Pull Request](https://i.imgur.com/9U8wAuz.png) from the fa repo on github.com/faforever/fa and then run the game via the newly created shortcut.