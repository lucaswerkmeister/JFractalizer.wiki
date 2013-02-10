In this guide, I will attempt to teach you how to write your own plugins for the JFractalizer. I will assume you know Java and are using Eclipse.

#Preparation
[Fork this repository](https://github.com/lucaswerkmeister/JFractalizer/fork) and check it out. Import the projects (Core and Default Plugin) into Eclipse. Run `de.lucaswerkmeister.jfractalizer.Core.main(String[] args)` to see if everything works so far.

##Setting up the Core and Default Plugin
If the test didn't run, then you have to set up the build path of the projects: Add the Default Plugin as Required Project to the Core and the Core/bin as library to the Default Plugin. If this didn't fix your problem, contact me.

##Creating your own plugin project
Create a new Java Project. Add it as Required Project to the Core's build path and add Core/bin as library to your project's build path. Add a folder <code>META-INF</code> to your src folder. Add a folder <code>services</code> to the <code>META-INF</code> folder. Inside that folder, add two files:

* `de.lucaswerkmeister.jfractalizer.FractalProvider` (that's the filename) contains the fully qualified names of the fractal classes you wish to add.
* `de.lucaswerkmeister.jfractalizer.ColorPalette` (dito) contains the fully qualified names of the Color Palette classes you wish to add.

If you only want to add a Fractal, you can omit the second file (and vice versa).

#Coding

##Adding a fractal
Override the class  [FractalProvider](https://github.com/lucaswerkmeister/JFractalizer/blob/master/JFractalizer%20-%20Core/src/de/lucaswerkmeister/jfractalizer/FractalProvider.java "de.lucaswerkmeister.jfractalizer.FractalProvider") to add a new fractal.

###FractalProvider methods
Below follow the descriptions of the FractalProvider methods:

* `getCanvas()` The `java.awt.Canvas` that you return in this method is the main UI element that you contribute to the JFractalizer. It displays the fractal, and the JFractalizer Core adds a context menu to it (to which you can add own entries, see `initContextMenu()` below). You can also capture additional user input (for example, in the default plugin, you can zoom in by selecting an area by dragging the mouse).
* `getImage()` Here you return whatever image you currently have. If you're currently calculating, return the intermediate state of the image.
* `saveFractXml(TransformerHandler handler)` Save your current state to a (SAX) XML stream. The methods you are most likely to need are `handler.startElement(...)`, `handler.characters(...)` and `handler.endElement(...)`, in this order.
* `getFractXmlLoader()` This method returns a [FractXmlLoader](https://github.com/lucaswerkmeister/JFractalizer/blob/master/JFractalizer%20-%20Core/src/de/lucaswerkmeister/jfractalizer/FractXmlLoader.java "de.lucaswerkmeister.jfractazer.FractXmlLoader"), which will read a (SAX) XML stream and construct an instance of your provider class accordingly.
* `stopCalculation()` Cancel all calculation. (If no calculation is currently running, this method has no effect.)
* `setColorPalette(ColorPalette palette)` This changes the current color palette. You may safely assume that this method will never be called while the calculation is running.
* `startCalculation()` Starts the calculation. You may safely assume that this method will never be called while the calculation is running.
* `initMenu(Menu menu)` This allows you to add entries to the "Fractal" menu in the JFractalizer's menu bar.
* `initContextMenu(PopupMenu popupMenu)` This allows you to add entries to the context menu of your canvas.
* `zoom(int x, int y, double factor)` The JFractalizer adds a "zoom" menu to your canvas' context menu. If the user clicked "zoom", this method is called. You are asked to zoom in on the point `(x|y)` by the specified factor, which is interpreted as "width of new area" / "width of old area" -- thus, a value of 1 just asks you to center the image on the given point, a value less than 1 means that you should zoom in, and a value greater than 1 means that you should zoom out.
* `onProviderChange(Object... args)` Any Fractal Provider can request a Provider Change (`Core.changeProvider(Class<? extends FractalProvider> newProviderClass, Object... args)`), and the arguments that it specified are passed on to you, the new provider. How you handle them is your business.
* `handleCommandLineOption(String option)` When the JFractalizer is started from the command line, it is possible to specify arguments that will be passed to the fractal (you). They are handed to you, one by one, through this method. Handle them as you like.
* `awaitCalculation()` Blocks until calculation is finished.
* `addCalculationFinishedListener(ActionListener listener)` The specified ActionListener is to be notified when calculation finishes. This code template achieves this through a new thread:
```
@Override
public void addCalculationFinishedListener(final ActionListener listener) {
	new Thread() {
		public void run() {
			awaitCalculation();
			listener.actionPerformed(null);
		}
	}.start();
}
```

###Interaction with the JFractalizer
You can also call methods of [Core](https://github.com/lucaswerkmeister/JFractalizer/blob/master/JFractalizer%20-%20Core/src/de/lucaswerkmeister/jfractalizer/Core.java "de.lucaswerkmeister.jfractalizer.Core"). The following are useful to FractalProvider authors:

* `setStatus(String message)` Sets the text of the JFractalizer's status bar, using the Color black.
* `setStatus(String message, Color color)` Sets the text of the JFractalizer's status bar, and sets its color.
* `changeProvider(Class<? extends FractalProvider> newProviderClass, Object... args)` Changes the fractal provider. Via the `args` parameter, you can provide parameters to the new provider.

##Adding a Color Palette
Override the class [ColorPalette](https://github.com/lucaswerkmeister/JFractalizer/blob/master/JFractalizer%20-%20Core/src/de/lucaswerkmeister/jfractalizer/ColorPalette.java "de.lucaswerkmeister.jfractalizer.ColorPalette") to add a new type of color palette.

###ColorPalette methods
Below follow the descriptions of the ColorPalette methods:

* `getColor(int passes)` This is the main purpose of a color palette: Mapping a numerical value (typically through a modulus) to a color. **Important:** This method may be called from multiple (calculating) threads at the same time; no external synchronization is performed. The preferred *modus operandi* is that this method just accesses a fast storage (see below), which should be thread-safe.
* `saveFractXml(TransformerHandler handler)` Save your current state to a (SAX) XML stream. The methods you are most likely to need are `handler.startElement(...)`, `handler.characters(...)` and `handler.endElement(...)`, in this order.
* `getFractXmlLoader()` This method returns a [FractXmlLoader](https://github.com/lucaswerkmeister/JFractalizer/blob/master/JFractalizer%20-%20Core/src/de/lucaswerkmeister/jfractalizer/FractXmlLoader.java "de.lucaswerkmeister.jfractazer.FractXmlLoader"), which will read a (SAX) XML stream and construct an instance of your palette class accordingly.
* `makeFastStorage()` Pre-calculate all colors and store them in a way where you can random-access them quickly. It is strongly advised that you do this.
* `initMenu(Menu menu, FractalProvider provider, Frame owner)` This allows you to add entries to the JFractalizer's "Color Palette" menu on the menu bar. The `owner` parameter can be given to dialogs, if you want to open any.
* `handleCommandLineOption(String option)` When the JFractalizer is started from the command line, it is possible to specify arguments that will be passed to the palette (you). They are handed to you, one by one, through this method. Handle them as you like.

###Interaction with the JFractalizer
You can also call methods of [Core](https://github.com/lucaswerkmeister/JFractalizer/blob/master/JFractalizer%20-%20Core/src/de/lucaswerkmeister/jfractalizer/Core.java "de.lucaswerkmeister.jfractalizer.Core"). The following is useful to ColorPalette authors:

*`getGlobalColorChooser()` The JFractalizer maintains a global [JColorChooser](http://docs.oracle.com/javase/7/docs/api/javax/swing/JColorChooser.html "javax.swing.JColorChooser") and it is recommended that all ColorPalettes use this whenever the user has to select a color, so that the list of recently used colors is maintained.