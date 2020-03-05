### Key units:

* **EngineAPI** - contains declaration of interface classes, types and constants.

* **GameApp** - a framework unit with TGameApplication class implementing typical game initialization / main loop / finalization code.

* **EngineTools** - contains a library of useful common functions such as image loading. Also contains global references to the key engine objects: Game, Painter and TexMan. So it’s probably the most used unit of the engine.

### Units implementing the Game Object:

* **BasicGame** - contains TBasicGame class which is a base for the platform-specific game classes. You probably won’t use this unit directly.

* **GLGame** - contains TGLGame class which implements Game object for OpenGL under Windows (other desktop platforms may be added later).

* **DxGame8** - contains TDXGame8 class which implements Game object for Direct3D-8  under Windows (mostly deprecated).

* **IOSGame** - contains TIOSGame class which implements Game object for GLES API under iOS.

* **AndroidGame** - contains TAndroidGame class which implements Game object for GLES API under Android.

### Graphics:

* **BasicPainter** - contains base class for the Painter object.

* **PainterGL** - Painter class implementation for the OpenGL 1.4+ and GLES 1.0, fixed rendering pipeline is used, but custom shaders are also supported.

* **PainterGL2** - Painter class implementation for the OpenGL 2.0+ (and probably GLES 1.1), uses shaders for everything.

* **Painter8** - Painter class implementation for the Direct3D8 API (Windows only). Deprecated.

* **GLImages** - implements TexMan object for the OpenGL/GLES API. No dynamic atlases support.

* **DxImages8** - implements TexMan object for the Direct3D8 API (Windows only). Supports dynamic atlases (useful for systems with low VideoRAM).

### UI System units:

* **UIClasses** - declaration of UI controls (widgets) and their behaviour.

* **UIRender** - UI drawing system with default UI style and support for additional pluggable UI styles

* **UIScene** - contains TUIScene class which is used to “glue” the Game object with the UI system. It transmits user input events to the UI controls and draws the UI within the scene.

### Extended UI Styles:

* **CustomStyle** - a style which draws the UI decorated with images. This style is made to allow UI configuration and styling through the scripts, so you can configure UI layout without touching the code. This style is mostly designed for the fixed screen resolution mode, so it may be tricky to use with floating or flexible layout.

* **BitmapStyle** - a style which draws the UI using textures created  “on-demand”. Doesn’t support scripts and requires much coding.

### Console and Scripting:

* **cmdProc** - command processor for script execution. Scripts can be used to configure or control different properties or objects: UI layout, game settings etc. You can plug your own objects or variables so they can be accessible from scripts.

* **Console** - implements the Console system for gathering and logging console messages.

* **ConScene** - a Scene class used to display the Console content and allow user to interact with the command processor.

### Networking:

* **Networking2** - implements bi-directional messaging via reliable UDP-based protocol.

* **Networking3** - implements bi-directional messaging via HTTP-based protocol.

### Sound system:

* **Sound** - implementation based on iMixer sound library (by Igor Lobanchikov), Windows-only.

* **SoundB** - implementation based on the Bass sound library.

* **SoundI** - simplified implementation for the iOS, based on the native AVAudioPlayer class.

### 3D models:

* **Model3D** - declares class for 3D mesh model with animation support.

* **IQMLoader** - load IQM file format: 3D models with rigged animations.

* **OBJLoader** - load OBJ file format: simple ASCII format for 3D models.

### Other systems and utility units:

* **GameObjects** - Game Objects (sprites) system: supports different kinds of sprites (like SpriteKit library).

* **UDict** - realtime localization system.

* **TweakScene** - utility scene for realtime visual tweaking of any variables.

* **stdEffects** - library of built-in visual transition effects for scenes.

* **ComplexText** - some functions for SML text markup used by Painter for complex text drawing.

* **ImgLoadQueue** - image preloading system used to speed-up game loading.

* **SpritePacker** - sprite atlas builder

* **steamAPI** - wrapper for the Steam API.

* **EAGLViewU** - iOS specific glue unit.
