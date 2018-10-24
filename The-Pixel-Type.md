# The Pixel Type

The pixel struct in the game engine represents a color more than a pixel. It can be sent to various drawing routines in the Game class.

## Fields:
1. Empty : Pixel - (0, 0, 0, 0).

## Properties:
1. R : byte - The Red value of the color.
2. G : byte - The Green value of the color.
3. B : byte - The Blue value of the color.
4. A : byte - The Alpha value of the color.
5. PixelPresets (Static) : Pixel[] - The Presets enum as a pixel array.

## Functions:
1. Pixel(byte r, byte g, byte b, byte a = 255) : Constructor - Assigns the values to R, G, B and A respectively.
2. Random() : Pixel - Returns a random color with zero transparency.
3. RandomAlpha() : Pixel - Returns a random color with a random transparency.

## Operations
1. == : Boolean - Compares R, G, B and A values of two pixels to be same.
2. != : Boolean - Compares R, G, B and A values of two pixels to be different.
3. Presets : Pixel - Converts a Preset to a Pixel.

## Subtypes:
1. Mode : Enum - Set the PixelMode of the Game class to one of these for different drawing behaviour.
2. Presets : Enum - These presets are implicitly convertible to Pixel types. Use them as predefined Pixels.