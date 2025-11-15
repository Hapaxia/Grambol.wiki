# Introduction
Provides a version of the Symbol Group, Basics, with an added gradient.  
For more information or details about the symbols, please view the [[Basics|PSG:-Basics]] page.

The usage is identical to the standard Basics symbols other than adding Gradient to Basic: e.g. `gr::BasicGradient`.

All are [[Full Symbol|FullSymbol]]s to allow multiple colours.

Each symbol has 2 colours each.  
These are the start and end colours for the gradient.

> All symbols in this group are also **transparency-compatible** - no overlapping triangles.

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
This Provided Symbol Group (gr::BasicGradient) uses templates to specify which symbol to use.  
An enum class (gr::Selection::BasicGradient) is provided to select the exact symbol in the template.  
For example:  
`gr::BasicGradient<gr::Selection::BasicGradient::Rectangle> symbol;` creates a rectangle symbol,  
whereas  
`gr::BasicGradient<gr::Selection::BasicGradient::Star> symbol;` creates a star symbol.


# Gradients
Each symbol in this group can have a gradient type that specifies how the gradient is applied.

There are 3 types: vertical, horizontal and fit.  
Vertical and Horizontal are available for all the symbols in the group whereas Fit can only be used with Frame, RoundedFrame and Parallelogram.

The gradient type is specified using a new enum class (within the grambol namespace) of: Types::BasicGradient::Gradient.  
The values can be `Vertical`, `Horizontal` or `Fit`.

## Vertical
The first colour is used at the far top of the symbol and the second colour is used at the far bottom of the symbol.  
The colour are gradiated from top to bottom.  
All parts of the symbol aligned vertically will have the same exact colour.
> If a symbol does not reach its full extreme of the symbols rectangular shape, it may not reach to solid colour for its extreme (top or bottom) edge.

## Horizontal
The first colour is used at the far left of the symbol and the second colour is used at the far right of the symbol.  
The colour are gradiated from left to right.  
All parts of the symbol aligned horizontall will have the same exact colour.
> If a symbol does not reach its full extreme of the symbols rectangular shape, it may not reach to solid colour for its extreme (left or right) edge.

## Fit
This type fits the shape of the symbol.  
It can only be applied to a select few symbols (Frame, RoundedFrame and Parallelogram) and is applied slightly different, depending on the symbol.

### Frame and RoundedFrame
The first colour is the colour used for the outside edge of the frame and the second colour is the colour used for the inside edge of the frame.  
The colour is gradiated from outside to inside.

### Parallelogram
The first colour is the colour used for the left edge of the shape and the second colour is the colour used for the right edge of the shape.  
Note that we say "edge of the shape" here as the entire edge is the specified colour; this results is an angled gradient with the angle matching the skewed left/right edges.  
The colour is gradiated from left edge to right edge.

# Colours
To set both colours together, you can use:  
`symbol.setColors({ color1, color });`
> Note the plural name (Colors instead of Color).  
> This method takes an std::vector of sf::Colors.

To set just one of the colours, you can use:  
`symbol.setColor(colorIndex, color);`
> Note the singular name (Color instead of Colors).  
> This method takes a colorIndex that specified which colour you are setting (0 for first colour and 1 for second colour) and an sf::Color to specific the colour that should be set for that colour index.

> These symbols are FullSymbols so can accomodate more than 2 colours (and will allow you to set more than 2) but this symbol group only uses the first two; the others are ignored.  
> Important: you must never change the symbol's palette to be smaller than 2 colours; these symbols will attempt to access both of them.

# "PSG: BasicsGradient" simple example:
```CPP
#include <Grambol.hpp>

#include <SFML/Graphics.hpp>

int main()
{
	gr::BasicGradient<gr::Selection::BasicGradient::Rectangle> rectangle;
	gr::BasicGradient<gr::Selection::BasicGradient::Frame> frame;
	gr::BasicGradient<gr::Selection::BasicGradient::RoundedRectangle> roundedRectangle;
	gr::BasicGradient<gr::Selection::BasicGradient::RoundedFrame> roundedFrame;
	gr::BasicGradient<gr::Selection::BasicGradient::Ellipse> ellipse;
	gr::BasicGradient<gr::Selection::BasicGradient::Star> star;
	gr::BasicGradient<gr::Selection::BasicGradient::RegularPolygon> regularPolygon;
	gr::BasicGradient<gr::Selection::BasicGradient::Parallelogram> parallelogram;

	rectangle.setGradientType(gr::Types::BasicGradient::Gradient::Horizontal);
	rectangle.setColors({ sf::Color::White, sf::Color::Blue });
	rectangle.setSize({ 200.f, 150.f });
	rectangle.setPosition({ 50.f, 50.f });

	frame.setGradientType(gr::Types::BasicGradient::Gradient::Horizontal);
	frame.setColors({ sf::Color::Magenta, sf::Color::Yellow });
	frame.setSize({ 50.f, 100.f });
	frame.setPosition({ 300.f, 50.f });
	frame.setThickness(3.f);

	roundedRectangle.setGradientType(gr::Types::BasicGradient::Gradient::Vertical);
	roundedRectangle.setColors({ sf::Color::Yellow, sf::Color::Cyan });
	roundedRectangle.setSize({ 150.f, 200.f });
	roundedRectangle.setPosition({ 50.f, 300.f });
	roundedRectangle.setCornerRadius({ 60.f, 30.f });

	roundedFrame.setGradientType(gr::Types::BasicGradient::Gradient::Fit);
	roundedFrame.setColors({ sf::Color::Green, sf::Color::Red });
	roundedFrame.setSize({ 100.f, 50.f });
	roundedFrame.setPosition({ 250.f, 300.f });
	roundedFrame.setOuterCornerRadius({ 20.f, 20.f });
	roundedFrame.setInnerCornerRadius({ 10.f, 10.f });

	// "Fit" only works with Frame, RoundedFrame and Parallelogram so this is ignored and Ellipse's default (Vertical) is used instead
	ellipse.setGradientType(gr::Types::BasicGradient::Gradient::Fit);
	ellipse.setColors({ sf::Color::Red, sf::Color::Cyan });
	ellipse.setSize({ 150.f, 200.f });
	ellipse.setPosition({ 400.f, 50.f });

	star.setGradientType(gr::Types::BasicGradient::Gradient::Horizontal);
	star.setColors({ sf::Color::Cyan, sf::Color::Magenta });
	star.setSize({ 200.f, 200.f });
	star.setPosition({ 475.f, 400.f });
	star.setOrigin(star.getSize() / 2.f);
	star.setNumberOfSpikes(9u);
	star.setInnerDistanceMultiplier(0.5f);
	star.setRotation(sf::degrees(15.f));

	// this gradient is set to Horizontal but "looks" Vertical because it is rotated by 90 degrees
	regularPolygon.setGradientType(gr::Types::BasicGradient::Gradient::Horizontal);
	regularPolygon.setColors({ sf::Color::Blue, sf::Color::Yellow });
	regularPolygon.setSize({ 100.f, 100.f });
	regularPolygon.setPosition({ 125.f, 300.f });
	regularPolygon.setRotation(sf::degrees(-90.f));
	regularPolygon.setNumberOfEdges(3u);
	regularPolygon.setOrigin(regularPolygon.getLocalAltFlatSide());
	regularPolygon.setScale({ regularPolygon.getAltScaleMultiplier(), regularPolygon.getAltScaleMultiplier() });

	parallelogram.setGradientType(gr::Types::BasicGradient::Gradient::Vertical);
	parallelogram.setColors({ sf::Color::Red, sf::Color::Yellow });
	parallelogram.setSize({ 200.f, 150.f });
	parallelogram.setPosition({ 50.f, 50.f });
	parallelogram.setSkew(-0.5f);
	
	sf::RenderWindow window(sf::VideoMode({ 600u, 540u }), "Grambol Simple Example - BasicsGradient", sf::Style::Default, sf::State::Windowed);
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();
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
<!--
The code above displays:  
![Simple Example](https://images2.imgbox.com/1f/5d/E58x6TD3_o.png)  
Adding anti-alias displays:  
![Simple Example](https://images2.imgbox.com/bc/e9/QyBeQVmo_o.png)
-->



