# The Game Type

The Game class lies at the heart of the engine. It represents a pixel engine game, which can render to screen, display text or play audio.

Subclass this abstract type and create an instance of it, construct it and start it to get the game window up and running.

## Properties:
1. AppName : string - The text displayed on the window's title bar, defaulted to the name of the class.
2. DrawTarget : Sprite - The render target of the window.
3. Focus : bool - Is the window currently focused?
4. FrameCount : long - The number of frames that have passed since the start of the application/
5. FrameRate : int - The fixed framerate of the application.
6. MouseX : int - The X coordinate of the mouse.
7. MouseY : int - The Y coordinate of the mouse.
8. MouseScroll : int - The scroll of the mouse.
9. PixelMode : Pixel.Mode - The pixel display mode, normal, mask or alpha.
10. PixelBlend : float - The alpha blending coefficient.
11. StartTime : DateTime - The starting time of the app.
12. TotalTime : float - The number of milliseconds passed since the start of the app.
13. Volume : float - The volume of the internal audio engine.

## Functions:
1. Start() : void - Starts the game loop.
2. Construct(int width = 100, int height = 100, int pixWidth = 5, int pixHeight = 5, int frameRate = -1) : void - Constructs the game window.
3. Draw(int x, int y, Pixel col) : void - Sets the color of a single pixel.