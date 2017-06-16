## Fullscreen Height
``` javascript
  // Module Name: Fullscreen Height
  // Description: make element height to window height
  // Dependencies: calcWinSizes
  var fullscreenHeight = {
    _elems: {
      $target: null,
      $head: null
    },
    init: function(elemSel, headSel) {
      /**
       * @param  {String} elemSel Element that need to be fullscreen
       * @param  {String} headSel Element that height need to be deducted from elemen height
       */
      this._elems.$target = $(elemSel);
      this._elems.$head = $(headSel);
      this._makeFullscreen();
    },
    reInit: function() {
      this._makeFullscreen();
    },
    _makeFullscreen: function() {
      if (!this._elems.$target.length) { return; }
      var newHeight = 0;
      if (this._elems.$head.length) {
        newHeight = winH - this._elems.$head.height();
      } else {
        newHeight = winH;
      }
      this._elems.$target.height(newHeight);
    }
  }
```