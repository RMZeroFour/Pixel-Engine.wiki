# The Sprite Type

The sprite class in the game engine is a bitmap like structure. It can be used to render content and load images.

## Properties:
1. Width : int - The width of the sprite.
2. Height : int - The height of the sprite.
3. this[int x, int y] (Read-Write) : Pixel - Gets or sets the pixel at the specified location

## Functions:
1. Sprite(int w, int h) : Constructor - Creates an empty sprite of the desired width and height.
2. Sprite(System.Drawing.Bitmap bmp) : Constructor - Creates an sprite from the given bitmap.
3. Load(string path) (Static) : Sprite - Loads up a sprite from the disk.
4. Save(Sprite spr, string path) (Static) : void - Saves the given sprite to the disk.
5. Copy(Sprite src, Sprite dest) (Static) : void - Copies the pixel data from one sprite to another.