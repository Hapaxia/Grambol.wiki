# Introduction
Provides symbols for some common icons.

All are [[Plain Symbol|PlainSymbol]]s so they have a single-colour that can be changed.

"Symbol Area" is the 2D rectangle that is defined by Symbol. The symbol may or may not reach the boundaries or even pass them.

> All symbols in this group are **transparency-compatible** - no overlapping triangles.

# List of Symbols
- [Pin](#pin)  
"Location pin" shape.
- [Home](#home)  
Home/house/building shape.
- [Download](#download)  
Download/upload shape (vertical arrow with horizontal line).
- [Bluetooth](#bluetooth)  
Bluetooth logo shape.
- [Cog](#cog)  
Customisable cog shape.
- [Clock](#clock)  
Customisable clock icon shape.

# Usage
This Provided Symbol Group (gr::Icon) uses templates to specify which symbol to use.  
An enum class (gr::Selection::Icon) is provided to select the exact symbol in the template.  
For example:  
`gr::Icon<gr::Selection::Icon::Download> symbol;` creates a download symbol,  
whereas  
`gr::Icon<gr::Selection::Icon::Cog> symbol;` creates a cog symbol.

# Symbols
## Pin
A curved location pin shape.  
`triangle strip`
> The amount of "stretch" can be customised. This is how "long" the pin looks; the more stretch, the thinner (and longer-looking) the pin.  
> The pin's hole can be set as a ratio of the radius used for the pin's head. The pin head's radius changes based on its stretch; the hole is proportionate.

## Home
A simple, solid home/house/building shape with a visible roof and cut-out doorway.  
`triangle strip`
> The roof height, door height, door width and wall width can all be customised by specifying them as ratios.  
> The roof height is a ratio of the symbol's height, the door height is a ratio from the bottom of the symbol to the bottom of the roof.  
> The wall width is a ratio of the symbol's width (the roof is always full width), the door's width is a ratio of the the wall's width.

## Bluetooth
A Bluetooth logo icon shape.  
`triangle strip`
> The "width multiplier" can be customised. However, it's likely that any other value than the default will cause it to no longer look like the correct logo.

## Download
A download/upload icon shape (a vertical arrow aiming towards - or away from - a horizontal line).  
`triangles`
> The arrow can be easily flipped (upwards).  
> The arrow can be customised, including its height, mid, width and thickness.  
> The height of the "bar" can also be adjusted.

## Cog
A customisable cog shape.  
`triangle strip`
> The number of "teeth" can be customised.  
> The "root" is the lowest point (around the circle) of the teeth. The radius of the root can be adjusted, also altering the teeth's height (a larger root radius reduces teeth height).  
> The hole can also be customised; its radius is specified as a ratio of the root radius. A hole "multiplier" of 0 removes the hole.  
> The width of the teeth and the root "valleys" inbetween the teeth can be customised. This can affect the angle of the sides of the teeth.  
> The width of the teeth _or_ the root can be automatically set from the other to give a natural looking tooth angle.

## Clock
A customisable clock icon shape.  
`triangles`
> The time can be set manually by specifying hour, minute and second values or giving the entire time-of-day in seconds. Each value can be specified using floats so fractional values can be used. This allows smooth motions of all hands or you can purposefully keep the hands locked to make them "tick" on their specific values. Each hand's time can be treated separately.  
> Each hand can be shown or hidden. The default shows the hour and minute hands - not the second hand.  
> The number of "outer" edges can be customised. This is the number of edges around the outside of the clock's circle.  
> The inner radius of the clock's circle can be specified as a ratio of the outer radius; this is effectively the "hole" where the hands are.  
> Each hand can have its length and width customised: length is a ratio of the inner radius (the hole/face), the width is also specified as a ratio to the inner radius.  
> The width of each hand's tip _cannot_ be customised; the hour and minute hands are equal width along their lengths whereas the second hand will taper (to half width) towards its tip.



# "PSG: Icons" simple example:
```CPP
#include <Grambol.hpp>

#include <SFML/Graphics.hpp>

int main()
{
	gr::Icon<gr::Selection::Icon::Home> home;
	gr::Icon<gr::Selection::Icon::Pin> pin;
	gr::Icon<gr::Selection::Icon::Download> download;
	gr::Icon<gr::Selection::Icon::Download> upload;
	gr::Icon<gr::Selection::Icon::Bluetooth> bluetooth;
	gr::Icon<gr::Selection::Icon::Cog> cog;
	gr::Icon<gr::Selection::Icon::Cog> cog2;
	gr::Icon<gr::Selection::Icon::Clock> clock;
	gr::Icon<gr::Selection::Icon::Clock> clock2;

	home.setSize({ 150.f, 150.f });
	home.setPosition({ 50.f, 50.f });

	pin.setSize({ 150.f, 150.f });
	pin.setOrigin(pin.getSize() / 2.f); // centre origin
	pin.setPosition({ 325.f, 125.f }); // position of centre (instead of top-left)
	pin.setStretchAmount(2.5f);
	pin.autoSetScaleX(); // automatically scale the width to keep proportions correct

	upload.setSize({ 150.f, 150.f });
	upload.setPosition({ 450.f, 50.f });
	upload.setFlipArrowDirection(true); // flip arrow to represent upload instead of download

	cog.setSize({ 150.f, 150.f });
	cog.setPosition({ 50.f, 250.f });

	bluetooth.setSize({ 150.f, 150.f });
	bluetooth.setPosition({ 250.f, 250.f });
	bluetooth.setColor(sf::Color::Blue);

	download.setSize({ 150.f, 150.f });
	download.setPosition({ 450.f, 250.f });

	cog2.setSize({ 150.f, 150.f });
	cog2.setPosition({ 50.f, 450.f });
	cog2.setNumberOfTeeth(20u); // increase number of teeth
	cog2.setRootRadiusMultiplier(0.9f); // raise base radius (less height for teeth)
	cog2.setHoleRadiusMultiplier(0.f); // solid (no hole)

	clock.setSize({ 150.f, 150.f });
	clock.setPosition({ 250.f, 450.f });

	clock2.setSize({ 150.f, 150.f });
	clock2.setPosition({ 450.f, 450.f });
	clock2.setTime(3u, 35u, 55u); // set custom time
	clock2.setShowSecond(true); // show second hand
	
	sf::RenderWindow window(sf::VideoMode({ 650u, 650u }), "Grambol Simple Example - Icons", sf::Style::Default, sf::State::Windowed);
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();
		window.clear();

		window.draw(home);
		window.draw(pin);
		window.draw(download);
		window.draw(upload);
		window.draw(bluetooth);
		window.draw(cog);
		window.draw(cog2);
		window.draw(clock);
		window.draw(clock2);

		window.display();
	}
}
```
The code above displays:  
![Simple Example](https://images2.imgbox.com/4c/db/GzRDn7pi_o.png)  
Adding anti-alias displays:  
![Simple Example](https://images2.imgbox.com/48/b3/m1yeFWYv_o.png)



