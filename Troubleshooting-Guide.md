# Troubleshooting #
Here we will cover the common issues some users may encounter when installing the dependencies or running Master-Bot.
### Getting Started ###
> Many users copy commands from this bot to their existing bots and get the classic "Cannot read property 'xyz of undefined" or something else is undefined. This happens because this bot uses the master branch of discord.js which has new voice changes. Before opening an issue about the said error please try these 2 solutions:
>
> 1. Do not open an issue if you simply "copied" code over from this repository to your bot/existing bot. This is absolutely not recommended and will not work as expected. If you did so, the next steps won't assist you.
>
> 2. Did you install discord.js-commando and discord.js#master correctly? When running `npm view discord.js version` you should get **12.5.1**, and you should get **0.11.0-dev** from running `npm view discord.js-commando version`.
>
> 3. Go to your dependencies section in your package.json, you should see discord.js and discord.js-commando listed like this:
> `"discord.js": "github:discordjs/discord.js#master",`
> `"discord.js-commando": "github:discordjs/Commando"`
> If there are numbers instead of "GitHub....", replace them with the "GitHub" versions and hit `npm install`.
>
> 4. Make sure you have installed [Python 2.7](https://www.python.org/download/releases/2.7/) and [FFmpeg](https://www.ffmpeg.org/download.htm) correctly.

### Error Installing Dependencies ###
> There is a couple of dependencies like Canvas, Quick.db that need a compiler other than Python 2.7 in order to install them
>
> #### Windows (Local Host) ####
> 1. You can install just the bare essentails by running `npm install --global windows-build-tools` in terminal
> 2. Grab [Visual Code Studio](https://code.visualstudio.com/download) if you want have an Editor
>
> #### Linux (Local Host) ####
> 1. You can install just the bare essentails `sudo apt-get install -y build-essential` in terminal
>
> #### Web Hosts ####
> Web hosts like [Heroku](https://www.heroku.com/), [Glitch.com](https://glitch.com/), and [repl.it](https://repl.it/) do not give you the ability to install to root folders or allow the use of `sudo` commands.






