UI elements (controls, widgets) are objects of TUIControl class and its descendants. These classes are declared in the UIClasses unit.

Let’s start with differences between the Engine UI system and  VCL (and similar UI libraries):

Any element can be nested into any other element.
All coordinates are floating point values.
The pivot point (the point you use to specify elements position) doesn’t have to be the top-left corner: you can use any point and use different points for different elements.
Any element can be scaled
UI rendering is separated from UI behaviour and layout. You can use different rendering procedures (UI styles) for different elements.

### The key UI units are:

* **UIClasses** - declaration of the UI controls, their layout and behavior

* **UIRender** - the UI rendering system which implements the default UI style and supports additional (pluggable) UI styles

* **UIScene** - “glues” everything together: it implements a scene class with a fullscreen root UI element, transfers user input from the game object to the UI elements and displays its UI.

UI elements are organized as a tree or forest: there are 1 or more root elements and children elements are located within parent elements.


### Main properties:

* **position** - 2d vector specifying position of the elements pivot point relative to its parent elements client area

* **size** - 2d vector specifying elements dimension (width, height) in parents element coordinates

* **pivot** - 2d vector specifying relative position of the elements pivot point (hot point). (0,0) means top-left corner, (0.5, 0.5) - center.

* **scale** - 2d vector specifying child elements coordinate system transformation

* **paddingXXX** - width of the padding area (borders) which is deducted from (width, height) to make (clientWidth, clientHeight) area for children elements

* **scroll** - 2d vector which is subtracted from children position to make scrolling. This usually means that children elements should be clipped by the client area rect

* **anchorXXX** - controls how the element reacts on the parent element resize. Each value controls one side of the element. For example, anchorLeft impacts only on the left side of the element. 0.0 means no impact, 1.0 means 100% impact, i.e. if the parent element width increases by 10, then the left side of the element moves right by 10. Can be outside 0.0-1.0 range to achieve fancy behavior.

* **order** - controls z-order of elements and their overlapping. Important for the root elements, usually the topmost root element receives user input.

![](https://docs.google.com/drawings/d/sNhby1ct8vO3hSaizR7zs9Q/image?parent=e/2PACX-1vSUNy24VN7VEVLr_Rl1y9E-qfwv-kt0tkwKMq48EfOo8Y8YqK8J8JjPtdgEHL-_XQtyNMB8D3URYjSE&rev=240&h=430&w=532&ac=1)

* **enabled** - if the element is not enabled - it doesn’t react on the user input and usually displayed as grayed out. Child elements inherit this.

* **visible** - if the element is not visible - it's not displayed at all. Child elements aren’t displayed too.

* **transpMode** - controls if the element can receive mouse/tap events or these events should be passed to the underlying elements.

* **style** - numerical ID of an UI style that should be used to draw this element. 0 means default style, implemented in UIRender unit.

* **styleInfo** - string property with additional info for the UI style (implementation dependent). For example, it can contain color values or texture image which should be used to draw the element

* **parentClip** - should element be clipped by its parent client rect area (default - yes). Disable this for child elements if you want to place them outside the client area (this also disables scrolling of this element!)

* **clipChildren** - should children elements be clipped by the elements client area rect (default - yes). You can disable this if you don’t need scrolling for better performance.
layout - here you can assign a specific Layouter object to control how child elements should be positioned, or how the element should behave.

### UI Styles
Different games may need very different approaches for the UI drawing, that’s why there is no universal UI rendering. Instead, the Engine supports pluggable UI rendering styles. There is a default UI style (style=0) which is convenient for prototyping. Sometimes it can be also used for the production stage, but if you want a more sophisticated UI look and feel - you can use other built-in styles or create your own. Don’t worry, it doesn’t mean that you should write drawing routines for all the UI controls: you can arbitrarily mix UI styles and implement your own style just for the elements you need, for example - for menu buttons.


There are 2 additional styles in units:

* **CustomStyle** - this UI style is designed to decorate UI elements with images, it is highly oriented on customizing the UI via scripts, not the code.

* **BitmapStyle** - this UI style is based on the concept of building bitmap images “on fly” and using them for the UI decoration.