<p align="center">
  <img  src="https://github.com/REALziez/DriftR/blob/main/assets/images/UI/Logo_Test.png" alt="DriftR logo">
</p>

# How We Made DriftR

### First We Created A Main Body And Called All Dependencies
```html
<body>
  <div id="DriftR"></div>
  <script src="//cdn.jsdelivr.net/npm/phaser@3.55.2/dist/phaser.js"></script>
  <script type="text/javascript" src="js/loading.js"></script>
  <script type="text/javascript" src="js/menu.js"></script>
  <script type="text/javascript" src="js/options.js"></script>
  <script type="text/javascript" src="js/map1.js"></script>
  <script type="text/javascript" src="js/map2.js"></script>
  <script type="text/javascript" src="js/map3.js"></script>
  <script type="text/javascript" src="js/mapSelect.js"></script>
  <script type="text/javascript" src="js/garage.js"></script>
  <script type="text/javascript" src="js/pauseMenu.js"></script>
  <script type="text/javascript" src="js/lapsComplete.js"></script>
  <script type="text/javascript" src="js/LeaderBoardEnter.js"></script>
  <script type="text/javascript" src="js/config.js"></script>
</body>
```
### Then We Loaded All Of Our Scenes And Created A Phaser Game
```javascript
var config = {
    type: Phaser.AUTO,
    scale: {
        mode: Phaser.Scale.FIT,
        autoCenter: Phaser.Scale.CENTER_BOTH,
        parent: "DriftR",
        width: 800,
        height: 800
    },
    scene: [loading, menu, mapSelect, map3, map2, map1, garage, lapsComplete, LeaderBoardEnter, pauseMenu, options],
    physics: {
        default: 'arcade',
        arcade: {
            debug: false
        }
    },
};

var DriftR = new Phaser.Game(config);
```





