If you need to test how some scene features work in the Explorer, you need to setup the following tools:

## Install NodeJS

1. Download the installer from here: [https://nodejs.org/en](https://nodejs.org/en)

2. Press next in all steps. If it asks you whether to "install tools for native modules", install it too.

3. Open a console (cmd or powershell) and type `node -v` to check that it is correctly installed.

## Get the SDK7 scene template

This is the source code of the scene you will modify and execute.

1. Download it from [https://github.com/decentraland/sdk7-scene-template](https://github.com/decentraland/sdk7-scene-template)

Put it wherever you want.

## Setup the scene with NodeJS

1. Open a console (cmd or powershell) and go to the folder of the scene.

2. Execute the command: `npm install`

## Run the scene and connect from Unity

1. If everything went ok, in the console, at the folder of the scene, execute: `npm run start —- —-explorer-alpha`

If it opens a tab in the browser, just close it.

2. In Unity, in the `main` scene, there is an object called `EntryPoint`. Select it and change the value of the `Initial Realm` field to `Localhost.`

If you play the Unity scene, it should automatically load the local scene after you log in.

Keep the console open.

## Modifying the scene

You can work with the scene using an editor like VSCode as explained here: [https://docs.decentraland.org/creator/development-guide/sdk7/sdk-101/](https://docs.decentraland.org/creator/development-guide/sdk7/sdk-101/)

If you change the source code of the scene (subfolder src, index.ts for example) you should see how those changes are replicated in Unity after some seconds.

If you want to change other data, like the parcels of the scene, you would modify the scene.json file and then stop the scene in the console (Control+C), and run it again.

## Updating Decentraland NodeJS libraries:

Go to the folder of the scene and type: `npm i @dcl/sdk@latest`