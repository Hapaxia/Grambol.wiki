# Introduction
Provides the most basic and common symbols and shapes.

All are [[Plain Symbol|PlainSymbol]]s so they have a single-colour that can be changed.

"Symbol Area" is the 2D rectangle that is defined by Symbol. The symbol may or may not reach the boundaries or even pass them.

> All symbols in this group are **transparency-compatible** - no overlapping triangles.

# List of Symbols
- [Rectangle](#rectangle)  
Simple solid rectangle.
- [Frame](#frame)  
Simple hollow rectangle.
- [Ellipse](#ellipse)  
Simple solid ellipse.
- [Star](#star)  
Customisable solid star shape.
- [Rounded Rectangle](#rounded-rectangle)  
Solid rectangle with rounded corners.
- [Rounded Frame](#rounded-frame)  
Hollow rectangle with rounded corners.
- [Regular Polygon](#regular-polygon)  
Simple regular polygon.
- [Parallelogram](#parellelogram)  
Customisable solid parallelogram (sheared rectangle).

# Usage
This Provided Symbol Group (gr::Basic) uses templates to specify which symbol to use.  
An enum class (gr::Selection::Basic) is provided to select the exact symbol in the template.  
For example:  
`gr::Basic<gr::Selection::Basic::Rectangle> symbol;` creates a rectangle symbol,  
whereas  
`gr::Basic<gr::Selection::Basic::Star> symbol;` creates a star symbol.


# Symbols
## Rectangle
A single quad that covers the entire symbol area with a single colour.  
`triangle strip`
> There are no extra controls for this symbol; it simply fills the symbol area with a colour. To modify the shape of the rectangle, you simply modify the symbol's shape (size, orientation etc.).

## Frame
An 8-triangle shape that forms a hollow rectangle.  
`triangle strip`
- The thickness of the frame can be specified. _(absolute)_ `default: 10`
> This is a 'rectangle with a hole' so does not function as a rectangle 'outline'.  
That said, negative thickness causes the frame to expand outside of the symbol area instead and would then function as a rectangle outline.  
Specify thickness as a single measurement (not a ratio) and it will apply to the entire frame. Note that this does not scale when the symbol scales; the thickness will always be the measurement given.

## Ellipse
An ellipse that reaches the boundaries of the symbol area.  
`triangle fan`
- The number of edges can be specified. `default: 36`
> This is a simple, solid ellipse shape. To create a circle, simply make the symbol area into a square (equal height and width).  
If number of edges are too low, they may be noticeable and the edge of the ellipse may no longer look 'smooth' or 'round'.

## Star
A customisable solid star shape.  
`triangle fan`
- The number of spikes can be specified. `default: 5`
- The depth between the spikes can be specified. _(ratio)_ `default: auto (for 5 spikes)`
> The 'inner distance multiplier' is a ratio of the length of a spike (from the star's centre to the spike's tip) and determines how far from the centre the gaps between the spikes are.  
Larger inner distance multipliers give shallow depths (and thicker spike bases) and smaller inner distance multipliers give very deep 'grooves' (and thinner, more pointy spikes)  
Note that a value of 0 (or very low value near to zero) would cause it to fail (be invisible) and a value of 1 would cause it be a circle/ellipse.
The inner distance multiplier can also be set automatically to form a star where a spike's edge matches the spike's edge of the point 2 spikes away.  
This must be called _after_ setting the inner distance multiplier.

## Rounded Rectangle
A solid rectangle with rounded corners.  
`triangle strip`
- The number of edges used for each corner can be specified. `default: 16`
- The radii used for the corner can be specified. _(absolute)_ `default: 10 x 10`
> The minimum number of edges is 1. A value of 1 creates a sharp bevelled corner.  
The radius is technically a 2D radius value: width and height. This allows elliptical corners as well as circular corners.  
If a single radius is specified, that value is applied to both radii.

## Rounded Frame
A hollow rectangle with rounded corners.  
`triangle strip`
- The number of edges used for each corner can be specified. This applies to both the outside edge and the inside edge of the corner. `default: 16`
- The thickness of the frame can be specified. _(absolute)_ `default: 10`
- The radii used for the outside edge of the corner and the inside edge of the corner can be specified separately. `outer default: 10 x 10` `inner default: 5 x 5`
> The minimum number of edges is 1. A value of 1 creates a sharp bevelled corner.  
Each radius (outer and inner) is technically a 2D radius value: width and height. This allows elliptical corners as well as circular corners.  
If a single radius is specified, that value is applied to both radii.  
This is a 'rounded rectangle with a hole' so does not function as a rounded rectangle 'outline'.  
That said, negative thickness causes the frame to expand outside of the symbol area instead and would then function as a rectangle outline.  
Specify thickness as a single measurement (not a ratio) and it will apply to the entire frame. Note that this does not scale when the symbol scales; the thickness will always be the measurement given.  
Note that if a negative thickness is used, the inner edge (and the inner radii) will now be used for the outer edge.

## Regular Polygon
A simple solid regular polygon.  
`triangle fan`  
This is derived from the Ellipse symbol so it has all the same controls.  
However, this adds some extra information that can be retrieved:
- The local centre is the centre of the symbol area and the centre point of which all corners are equidistant.
- The alternate local centre is the actual centre, taking into account that if there is a flat side crossing the y axis at the centre, the centre will be slightly more towards the point (halfway between the left side and the right side).
- The alternate flat side is the position of the centre of the flat side mentioned in the point above (the vertical edge on the left side).
> Note that these are offsets from the top-left corner and are absolute values (not ratios).  
The reason that the 'alternate' information is important becomes more clear when you create a regular polygon with very few edges - for example, a triangle - and you can then notice that the left edge doesn't reach the symbol area boundary so the normal centre isn't what you might consider the actual centre of the shape itself (as a 2D shape).

## Parallelogram
A solid parallelogram/sheared rectangle.  
`triangle strip`
- The skew amount can be specified. _(ratio)_ `default: 0.1`
> The parallelogram is always (if skew is a 'correct' positive value) contained within the symbol area so applying a skew modifies the length of the top and bottom edges.  
Since the skew is a ratio, the value scales with the size. So, if you change the size of the symbol, the shape of the parallelogram is maintained, presuming the size's proportions are maintained.

# "PSG: Basics" simple example:
```CPP
#include <Grambol.hpp>

#include <SFML/Graphics.hpp>

int main()
{
	gr::Basic<gr::Selection::Basic::Rectangle> rectangle;
	gr::Basic<gr::Selection::Basic::Frame> frame;
	gr::Basic<gr::Selection::Basic::RoundedRectangle> roundedRectangle;
	gr::Basic<gr::Selection::Basic::RoundedFrame> roundedFrame;
	gr::Basic<gr::Selection::Basic::Ellipse> ellipse;
	gr::Basic<gr::Selection::Basic::Star> star;
	gr::Basic<gr::Selection::Basic::RegularPolygon> regularPolygon;
	gr::Basic<gr::Selection::Basic::Parallelogram> parallelogram;

	rectangle.setSize({ 200.f, 150.f });
	rectangle.setColor(sf::Color::White);
	rectangle.setPosition({ 50.f, 50.f });

	frame.setSize({ 50.f, 100.f });
	frame.setColor(sf::Color::Magenta);
	frame.setPosition({ 300.f, 50.f });
	frame.setThickness(3.f);

	roundedRectangle.setSize({ 150.f, 200.f });
	roundedRectangle.setColor(sf::Color::Yellow);
	roundedRectangle.setPosition({ 50.f, 300.f });
	roundedRectangle.setCornerRadius({ 60.f, 30.f });

	roundedFrame.setSize({ 100.f, 50.f });
	roundedFrame.setColor(sf::Color::Green);
	roundedFrame.setPosition({ 250.f, 300.f });
	roundedFrame.setOuterCornerRadius({ 20.f, 20.f });
	roundedFrame.setInnerCornerRadius({ 10.f, 10.f });

	ellipse.setSize({ 150.f, 200.f });
	ellipse.setColor(sf::Color::Red);
	ellipse.setPosition({ 400.f, 50.f });

	star.setSize({ 200.f, 200.f });
	star.setColor(sf::Color::Cyan);
	star.setPosition({ 475.f, 400.f });
	star.setOrigin(star.getSize() / 2.f);
	star.setNumberOfSpikes(9u);
	star.setInnerDistanceMultiplier(0.5f);
	star.setRotation(15.f);

	regularPolygon.setSize({ 100.f, 100.f });
	regularPolygon.setColor(sf::Color::Blue);
	regularPolygon.setPosition({ 125.f, 300.f });
	regularPolygon.setRotation(-90.f);
	regularPolygon.setNumberOfEdges(3u);
	regularPolygon.setOrigin(regularPolygon.getLocalAltFlatSide());
	regularPolygon.setScale({ regularPolygon.getAltScaleMultiplier(), regularPolygon.getAltScaleMultiplier() });

	parallelogram.setSize({ 200.f, 150.f });
	parallelogram.setColor(sf::Color::Red);
	parallelogram.setPosition({ 50.f, 50.f });
	parallelogram.setSkew(-0.5f);
	
	sf::RenderWindow window(sf::VideoMode(600u, 540u), "Grambol Simple Example - Basics", sf::Style::Default);
	while (window.isOpen())
	{
		sf::Event event;
		while (window.pollEvent(event))
		{
			if (event.type == sf::Event::Closed)
				window.close();
			else if (event.type == sf::Event::KeyPressed && event.key.code == sf::Keyboard::Escape)
				window.close();
		}
		window.clear();

		window.draw(rectangle);
		window.draw(frame);
		window.draw(roundedRectangle);
		window.draw(roundedFrame);
		window.draw(ellipse);
		window.draw(star);
		window.draw(regularPolygon);
		window.draw(parallelogram);

		window.display();
	}
}
```
The code above displays:  
![Simple Example](https://i.imgur.com/1ZO6y9O.png)  
Adding anti-alias displays:  
![Simple Example](https://i.imgur.com/8sQuGfI.png)




