# Push Updates Directly
With VS Code on Windows PC
* Run `npm install -g code-push-cli` to install the Code Push CLI
* Run `code-push register` to sign up with Code Push
* Copy-Paste the Key provided in the browser
* Create an app by running command `code-push app add io.selfystic.<platform name>`

Write continuous silent updates using the code-push plugin
* Add Code Push plugin by running the command `cordova plugin add cordova-plugin-code-push@latest`
* Allow access to cloud resources by configuring in `config.xml`
```
<access origin="*" />
```
* Add the Deployment Key to `config.xml` under respective `platform` section
```
<platform name="android">
    <preference name="CodePushDeploymentKey" value="io.selfystic.android KEY" />
</platform>
<platform name="ios">
    <preference name="CodePushDeploymentKey" value="io.selfystic.ios KEY" />
</platform>
```
* Write the logic in `app.js` to silently update the app from cloud 
```
if (window.codePush) {
  window.codePush.sync();
}
```
* Build and run the app on emulator by running command `ionic run <platform name>` or `ionic emulate <platform name>`
* Change the welcome screen text in the `index.html` to following
```
<swipe-card on-card-swipe="cardSwiped()" id="start-card">
  Swipe down for a new v2 card
</swipe-card>
```
* Release to code push by running command `code-push release-cordova io.selfystic.<platform name> <platform name>`
* Kill the app on the device or emulator and open again to see the updated version