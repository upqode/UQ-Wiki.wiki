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

## Sticky Header 
#### :heavy_exclamation_mark: [deprecated, use `position: sticky` with [polyfill](https://github.com/wilddeer/stickyfill)]
``` javascript
  // --== STICKY HEADER ==--
  // Module Name: Sticky Header
  // Description: make header sticky on scroll
  // Dependencies: $WIN

  var stickyHeader = {
    _elems: {
      $stickyHeader: $('.js-sticky-header'),
      $stickyHeaderOffset: null
    },
    _isHeaderStatic: true,
    init: function() {
      if (!this._elems.$stickyHeader.length) { return; }
      this._checkHeaderPositionPropery();

      if (this._isHeaderStatic) {
        // create offset element for static header
        var stickyHeaderOffset = document.createElement('div');
        stickyHeaderOffset.className = 'js-sticky-header-wrap';
        // wrap header to new container
        this._elems.$stickyHeaderOffset = this._elems.$stickyHeader.wrap(stickyHeaderOffset).parent();
        this._setHeaderOffset();
      }
      this._elems.$stickyHeader.addClass('main-header--sticky');
      if (this._isHeaderStatic) {
        this._onScroll(null, 200);
      } else {
        this._onScroll('main-header--solid', 200);
      }
    },
    update: function() {
      this._setHeaderOffset();
    },
    _setHeaderOffset: function() {
      if (this._isHeaderStatic) {
        this._elems.$stickyHeaderOffset.height(this._elems.$stickyHeader.height() + 'px');
      }
    },
    _checkHeaderPositionPropery: function() {
      var _posProp = this._elems.$stickyHeader.css('position');
      if (_posProp === 'absolute' || _posProp === 'fixed') {
        this._isHeaderStatic = false;
      };
    },
    _onScroll: function(addClasses, topOffset) {
      /**
       * adding class to header on scroll
       * @param  {String} addClasses  [Addition classes that need to be added to header (default is 'scrolled')]
       * @param  {Number} topOffset   [Offset from top to add class (default is 0)]
       */
      var _this = this;
      var classes = 'scrolled ' + addClasses;
      var topOffset = topOffset || 0;
      function _scrollFunction() {
        var headerTopOffset = _this._elems.$stickyHeader.offset().top;
        if ($WIN.scrollTop() >= headerTopOffset && $WIN.scrollTop() >= topOffset) {
          _this._elems.$stickyHeader.addClass(classes);
        } else {
          _this._elems.$stickyHeader.removeClass(classes);
        }
      }
      _scrollFunction();
      $WIN.on('scroll', function() {
        _scrollFunction();
      });
    }
  };
```

## Set image to background 
#### :heavy_exclamation_mark: [deprecated, use `object-fit` property with [polyfill](https://github.com/bfred-it/object-fit-images)]
``` javascript
  // --== IMAGE TO BACKGROUND ==--
  // Module Name: Sticky Header
  // Description: set src from <img> tag to parent background-image css property

  function changeImgToBg(imgSel, parentSel) {
    if (!imgSel) {
      console.info('no img selector');
      return;
    }

    var $parent;
    var _this;

    $(imgSel).each(function () {
      _this = $(this);
      $parent = _this.closest( parentSel );
      $parent = $parent.length ? $parent : _this.parent();
      $parent.css( 'background-image', 'url(' + this.src + ')' );
      _this.hide();
    });
  }

  changeImgToBg('.js-bg');
```