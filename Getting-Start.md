# Getting Start
With VS Code on Windows PC

- Clone this repository `git clone https://github.com/kosalanuwan/ionic-selfystic-starter`
- Change directory to `cd ionic-selfystic-starter`

Setting up the environment
- Run `npm install` to install dev dependencies and initialize the app
- Run `bower install` to install app dependencies
- Add android / iOS / windows platform to your project by running `ionic platform add <platform name>@latest --save`
- Build the project by running `ionic build <platform name>`

Running the app
- To run the app on the browser type `ionic serve` or run `ionic serve --lab` to view side-by-side
- Deploy to device or emulator by running `ionic run <platform name>` or `ionic emulate <platform name>`

If you come across errors related hooks;

- Delete the `hooks` folder.
- Continue setting up the environment.

If you come across errors related node modules;

- Run `npm rebuild` to recompile node modules.
- Continue setting up the environment.

