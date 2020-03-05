### Compiling

Conditional symbols:

* **DELPHI** - you must define this symbol if you’re using Delphi
* **OPENGL** - add support for the OpenGL API
* **DIRECTX** - add support for the DirectX API
* **FREETYPE** - add support for vector fonts via the FreeType library

Symbols inherited from the Base Library:

* **TXTIMAGES** - enables support for the fake image file format “.txt” used for quick prototyping

Project settings for Delphi:

![](https://lh3.googleusercontent.com/4uCohSt6MVtPjnPlgpIppsnyRxyX2rIBeG-K7BYoTzWvlgQJVqbz3RxYRuwgjahQZWLjF3mo5qOCqn0k3TQ9bcY88Y7XO0kCbsNd2TIhKXPBh_fXk6yoFM2u5aCG4Rh78ygB6UyN)



### Demos / Tests
There are some demo programs:

* **SimpleDemo** - a simple program using GameApp framework unit. Use the right mouse buttons to emit particles.

![](https://lh4.googleusercontent.com/ZPZzh9qnPUyVcx69OFS2GrVYQhgfM40XLFavuHD5RJOc59phB7XQgljBM-BOaAIZanypzzOjPhNi63Zh356Aq74eD4RMCuFlpLwhq9Vxhmget-KqDN0BEnmdt-StGF13SlNlC_oc)

* **EngineDemo** - this demo works as a collection of tests. Run with “test=N” command line option (or alter testNum variable) to choose a test to run.

![](https://lh5.googleusercontent.com/FHOZbgckbcr-zzE8qq41zL4h9jROq3JOL9W8lHcaC-7vIqwItJyhEB0csRg_NYtn77T6MkFk9NXSvzLfBVqDwXQyld11TTQg2CMZEMO9VOcGnnaNq5lt_DuV1bxO9Um8LfqZBZfn)



### Key objects
There are 3 key objects:

* **game** - an instance of the TBasicGame-compatible class. It is responsible for dealing with OS, graphics API, user input etc.

* **painter** - an instance of the TPainter-compatible class. It is responsible for drawing primitives: lines, images, text, meshes, particles. It also supports clipping, camera settings and so on. You usually use this object to draw anything via GPU.

* **texman** - an instance of the TTextureMan-compatible class. It is responsible for allocation of texture images and video memory management.

To be completed...