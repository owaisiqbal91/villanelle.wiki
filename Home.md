Welcome to the villanelle wiki!

Villanelle is a story authoring tool that uses behavior trees. To get started with this project, you must read up on behavior trees and typescript. For behavior trees, we are using sequence nodes, selector nodes, guard nodes and action nodes(these are the leaf nodes). With typescript, keep in mind the notations that are used (return types denoted with a colon, lambda expressions like () => {} , etc.)

### Setup
#### Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

#### Installing

You will need to install nodejs and npm on your machine first

##### Linux Computers

```
apt-get install nodejs
apt-get install npm
```

##### Windows Computers 
npm is bundled with node. Install [the .msi version](https://nodejs.org/en/download/) of node. npm is in it. 

##### Mac Computers 
npm is bundled with node. Install [the .pkg version](https://nodejs.org/en/download/) of node. npm is in it. 



After cloning the project, you will need to install all the module dependencies via npm. Navigate to the project folder (make sure you're in it, there should be a package.json file) and run the command:

```
npm install
```

This will install typescript, gulp and other dependencies. You will see a node_modules folder appear in the directory.

Install gulp-cli globally in order to run gulp from the command line:

```
npm install -g gulp-cli
```

Run gulp:
```
gulp
```

This will recompile the files in the src directory and republish them in the dist folder. You can run the index.html in the dist folder. If you make any changes to scripting.ts or isolation.ts, you dont have to recompile (as long as you have the gulp process open), just refresh index.html.
gulp is used to streamline our build process which is specified in gulpfile.js. We use browserify to bundle all the files together (and it is this bundle.js which is used in index.html) and we use watchify to monitor for changes in the source files to compile them again.

#### Running typescript individually on files

If you want to run typescript individually on files in order to check the exact compiler errors, you would first have to install typescript globally:

```
npm install -g typescript
```

You can then enter the source folder and run the tsc command on any typescript file:

```
tsc scripting.ts
```
#### Running your own game
Create your own typescript file with the import statements copied from the `isolation.ts` file. Let's say you name your file `game.ts`. Replace `isolation.ts` with `game.ts` in the following files:
* tsconfig.json
* gulpfile.js
