# Adding Camera Plugin
With VS Code on Windows PC

- Install ngCordova dependency by running `bower install ngCordova --save`
- Run `ionic plugin add cordova-plugin-camera --save` to install the Camera plugin
- Add `ng-cordova.js` to the `index.html`
```
<script src="lib/ngCordova/dist/ng-cordova.js"></script>
```
- Create footer for the camera in the `index.html`
```
<ion-footer-bar class="bar-transparent bar-larger" align-title="center">
  <i class="title icon ion-aperture icon-larger" ng-click="selfy()"></i>
</ion-footer-bar>
```
- Load ng-cordova dependencies when initializing the angular module in `app.js`
```
angular.module('Selfystic', ['ionic', 'ngCordova', 'ionic.contrib.ui.cards'])
```
- Inject the camera plugin to the controller
```
.controller('Cards', function ($scope, $cordovaCamera, $ionicSwipeCardDelegate) {
```
- Capture a selfy and add to the collection
```
$scope.selfy = onSelfy;

function onSelfy() {
  var options = {
    destinationType: Camera.DestinationType.FILE_URI,
    sourceType: Camera.PictureSourceType.CAMERA,
    cameraDirection: Camera.Direction.FRONT,
    correctOrientation: true
  };

  $cordovaCamera.getPicture(options).then(function (imageURI) {
    $scope.cardDestroyed(0);

    var newCard = cardTypes[Math.floor(Math.random() * cardTypes.length)];
    newCard.image = imageURI;
    newCard.id = Math.random();
    $scope.cards.push(angular.extend({}, newCard));
    $scope.$digest();

  }, function (err) {
    // error.
  }).always(function () {
    $cordovaCamera.cleanup();
  });
}
```