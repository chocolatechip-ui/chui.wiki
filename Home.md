Chui is the command line tool for ChocolateChip-UI. You can learn how to use ChocolateChip-UI visit [the site](https://chocolatechip-ui.github.io).

To install `chui`, open your terminal and run the following:

`npm i -g chui`

If you're on a Mac or Linux computer, you may need to run that with `sudo`, which will ask you for your user password:

`sudo npm i -g chui`

Once the installation is finished, you're ready to start using `chui`.

### Examples

If you're new to ChocolateChip-UI probably the first thing you want to do is check out the examples. You can get them by running the following command in your terminal:

`chui -e`

This will create a folder on your desktop named `Chui Examples`. Inside the folder you find layouts and widgets. Open them to see how to they are put together. You can learn more about layouts in general at the [documentation](https://chocolatechip-ui.github.io/v4/docs/layouts/layouts-use.html). You can also learn how to set up the [widgets](https://chocolatechip-ui.github.io/v4/docs/widgets/widgets-intro.html).

### Reference Apps

If you're curious how you would actually build an app with ChocolateChip-UI, you can get four reference apps. These are great because they show how to accomplish typical app patterns, as well as how we customized some layouts and widgets to get a special look and feel. To get the reference apps, just run the following in your terminal:

`chui -r`

This will create a folder on your desktop called `Chui Reference Apps`. Inside you will find two folder: `basic` and `jspm`. Inside `basic` are Fragranž, SFCoffee, TodoMVC and Vino. The are written using plain JavaScript. You can launch these apps in your browser by double click their `index.html` files.

Inside `basic` you'll also find the four apps, Fragranž, SFCoffee, TodoMVC and Vino. However, these are written with ES6. They use ES6 modules as well. As such they require a build step to run in current browsers. The build will transpile the ES6 code into ES5 and bundle it into a single file for the app to load. Before you can build the apps, you need to set them up. To do so, open your terminal and `cd` to an app's folder. Then run the following in your terminal:

`npm I`

When that finishes, run:

`jspm I`

When that finishes you can build and run the app:

`gulp`

This will build the app and start a server instance running on port 4040 and open your app in your default browser.

To see how the `jspm` version of the apps are build, open the project's `dev` folder. 

### Start a New Project

To start a new project, open your terminal and run `chui` with some flags. The most important flag is `-n` followed by a name for your project. Doing so will create a folder with your project's name on your desktop, along with the resources to start building your app. Please note that if you want to have a project of several words with spaces, you'll need to quote the project name:

`chui -n "My App"`

This will create a very simple project with a view that renders a list.

### Project Types

You can tell `chui` to set up a project of a particular type. There are four types: `basic`, `navigation`, `slideout` and `tabbar`. If no type is provided, it defaults to `basic`. To specify a type, you use the `-t` flag:

`chui -n MyApp -t navigation`
`chui -n MyApp -t slideout`
`chui -n MyApp -t tabbar`

### Setting the OS

By default when you create a project, `chui` sets the theme to iOS. You can tell `chui` to create a project for Android with the `-o` flag followed by `android`:

`chui -n MyApp -t navigation -o android`

or

`chui -n MyApp -t navigation -o ios`

ES6
---

By default `chui` create a project that uses standard ES5, which works on all current browsers. If you would like to take advantage of all the advanced features in ES6, especially modules, you can tell `chui` to create your project with support for those with the `-j` flag:

`chui -n MyApp -t navigation -o android -j`
`chui -n MyApp -t navigation -o ios -j`

After creating your project, you'll need to open the terminal and `cd` to it, then run:

`npm i`

When that finished, run:

`jspm i`

Open the project in your text editor. You'll be working and creating all your JavaScript files inside the project's `dev` folder. When you ready to launch your app, just run `gulp` from the terminal:

`gulp`

This will run Babel to transpile your ES6 code into ES5. Then it will use JSPM to bundle up all the ES6 models into on bundles. It will minify it and put it in your project's `js` folder as app.js. You project's `index.html` file is already setup to load that file. After creating your `app.js` file, `gulp` starts a Node server instance on port 4040 and opens your project in your default browser. By default the build script also watches the files in your `dev` folder. However, if after building you create new JavaScript files in the `dev` folder, you'll need to stop the server and run `gulp` again so that those are watched as well. 

Custom Build
------------

You can create a project with a minimal build of ChocolateChip-UI. This allows you to import only the widgets you are going to use in your project. The base includes support for navigation lists, everything else will have to be imported.

To create a custom build, use the `-c` flag when creating your project:

    chui -n MyProject -j -c

This will give you a `src` folder inside your project's `dev` folder. You can import whatever modules you need from there. Some modules have dependencies, so they import them automatically when you import them:

* Box imports promises
* Fetch imports promises
* Android-ripple imports color-contrast
* Form imports validators

When importing widget modules, no need to use the name. Just import the path:

    import './src/range';
    import './src/switches';
    import './src/popup';
    import './src/sheets';

Check out the JSPM versions of the reference apps. Look at the code in their `dev` folders to see how they import ChocolateChip-UI modules.

Here are all the importable modules in the `src` folder:

* android-ripple
* box
* color-contrast
* editable
* fetch
* form
* formatters
* multi-select-list
* paging
* popover
* popup
* promises
* range
* segmented
* select-list
* serialize
* sheets
* slideout
* stepper
* switches
* tabbar
* validators