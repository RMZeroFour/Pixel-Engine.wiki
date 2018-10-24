### Here is the sample code to use the engine -

```C#
// Inherit your class from the abstract Game class
public class MyGame : Game
{

	// Implement the Main method
	static void Main(string[] args)
	{
		// Instantiate your class
		MyGame p = new MyGame();

		// Call the construct function
		// It has optional parameters for Screen Width, Screen Height, Pixel Width and Pixel Height
		p.Construct(500, 500, 1, 1);
		
		// Call the start function to run your game
		p.Start();
	}

	// Optionally use the constructor to set a value to the AppName property
	// AppName is the text of the window
	// If you don't assign it, it is defaulted to the class name
	public MyGame() => AppName = "Hello World!";

	// Override the OnUpdate function to handle the update frame logic
	public override void OnUpdate(TimeSpan elapsed)
	{
		// Use the clear function with a color to clear the screen
		Clear(Pixel.Yellow);
	}
}
```

Please Note - The Engine has to be used in x86 or x64 compilation mode, instead of AnyCPU, since DirectX does not support it.