# Keep Refreshing
With VS Code on Windows PC
* Create a new ionic project by running `ionic start ionic-refresh tab`
* Run `ionic serve --lab` to view side-by-side on both iOS and Android platforms
* Write a randomize algorithm in the `services.js`
```
all: function() {
  var index = chats.length;
  var rand, temp;
  while (0 !== index) {
    // Pick a remaining element...
    rand = Math.floor(Math.random() * index);
    index -= 1;

    // And swap it with the current element.
    temp = chats[index];
    chats[index] = chats[rand];
    chats[rand] = temp;
  }
  return chats;
}
```
* Add pull-to-refresh component to `templates/tab-chats.html`
```
<ion-refresher pulling-text="Release now ..." on-refresh="refresh()"></ion-refresher>
```
* Write the resort chats list in `controllers.js` and inform `ion-refresher` to hide when done
```
$scope.refresh = function() {
  $scope.chats = Chats.all();
  $scope.$broadcast('scroll.refreshComplete');
};
```