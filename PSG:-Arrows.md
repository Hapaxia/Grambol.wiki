# Introduction
Provides common arrow types that can be customised.

All are [[Plain Symbol|PlainSymbol]]s so they have a single-colour that can be changed.

"Symbol Area" is the 2D rectangle that is defined by Symbol. The symbol may or may not reach the boundaries or even pass them.

> _Not all_ symbols in this group are **transparency-compatible** (no overlapping triangles).

# List of Symbols
- [Dart](#dart)  
Simple dart arrow shape (triangle with cutaway triangle).  
- [Standard](#standard)  
Standard arrow shape.  
- [Standard Double Ended](#standard-double-ended)  
Standard arrow shape with arrow head at both ends.  

# Usage
This Provided Symbol Group (gr::Arrow) uses templates to specify which symbol to use.  
An enum class (gr::Selection::Arrow) is provided to select the exact symbol in the template.  
For example:  
`gr::Arrow<gr::Selection::Arrow::Dart> symbol;` creates a dart arrow symbol,  
whereas  
`gr::Basic<gr::Selection::Arrow::Standard> symbol;` creates a standard arrow symbol.

An arrow is considered to be travelling from the centre-left of the Symbol Area to the centre-right of the Symbol Area: ->  
Those two points are known as the arrow "control points".

All Arrow shapes take some common controls:  
- setLength(length):  
this sets the width of the Symbol Area, and therefore the absolute length of the arrow.  
- setWidth(width):  
this sets the height of the Symbol Area, and therefore the absolute width of the arrow. Note that this is required for the arrow to be visible.  
- setControlPoints(startPoint, endPoint):  
this sets the control points of the arrow. This is effectively where the arrow starts and ends. Setting control points automatically adjusts the width of the Symbol Area, its position and its rotation.  
- setStartControlPoint(startPoint):  
allows you to set just the start control point and keep the end control point at the same position.  
- setEndControlPoint(endPoint):  
allows you to set just the end control point and keep the start control point at the same position.  
- updateFromControlPoints():  
this automatically transforms the Symbol Area to match the current control points. This should be called (usually immediately) after changing control points.  
- updateControlPoints():  
this automatically refreshes where the control points should be. This is needed when the Symbol Area is modified without the use of control points. e.g. setting the arrow length or setting the symbol's size, position or rotation.

You can also retrieve the length and width of the arrow as well as its current control points:  
- getLength():  
gets the absolute length of the arrow - between its two control points. This is the width of the Symbol Area.  
- getWidth():  
gets the absolute width of the arrow. This is the height of the Symbol Area.  
- getStartControlPoint():  
gets the position of the start control point.  
- getEndControlPoint():  
gets the position of the end control point.  

# Symbols
## Dart
A dart arrow shape that is effectively a triangle with a cutaway triangle from one of the edges.  
The dart point is at the end control point. The cutaway triangle is on the edge at the start control point.  
`triangle strip`
- the inner distance multiplier can be specified. This is the offset of the cutaway point from its edge, towards the dart point. _(ratio)_ `default: 0.25`  

## Standard
A customisable, standard single-headed arrow. The head is at (points towards) the end control point.  
The width of the arrow is the width of the entire symbol (includes width of the head).  
`triangle strip`
- The thickness of the 'bar' (the line between the control points) can be set differently for both control points. _(absolute)_ (both default: 10)  
- The size of the head is how far away from the arrow point (on the 'bar') that the head returns to the bar. _(absolute)_ (default: 10)  
- The overshoot of the head is how much further from the arrow point (on the 'bar') than the head size that the 'head wings' (the widest point) are. _(absolute)_ (default: 0)

## Standard Double Ended
A Standard Arrow with a head at both ends of the arrow.  
All controls for Standard Arrow apply but any reference to 'head' is now replaced by both 'start head' and 'end head' as they can be set separately.  
`triangle strip`
- The width of each head as a ratio (multiplier) of the width of the entire arrow symbol can now be set individually, allowing each head to have different widths. _(ratio)_ (default: 1)

# "PSG: Arrows" simple example:
```CPP
#include <Grambol.hpp>

#include <SFML/Graphics.hpp>

int main()
{
	gr::Arrow<gr::Selection::Arrow::Dart> dartTop;
	gr::Arrow<gr::Selection::Arrow::Dart> dartBottom;
	gr::Arrow<gr::Selection::Arrow::Standard> standardStock;
	gr::Arrow<gr::Selection::Arrow::Standard> standardAdjusted;
	gr::Arrow<gr::Selection::Arrow::StandardDoubleEnded> standardDoubleEndedStock;
	gr::Arrow<gr::Selection::Arrow::StandardDoubleEnded> standardDoubleEndedAdjusted1;
	gr::Arrow<gr::Selection::Arrow::StandardDoubleEnded> standardDoubleEndedAdjusted2;



	dartTop.setColor(sf::Color::Yellow);
	dartTop.setWidth(50.f);
	dartTop.setInnerDistanceMultiplier(0.5f);
	dartTop.setControlPoints({ 100.f, 50.f }, { 300.f, 100.f }); // from (100, 50) to (300, 100)
	dartTop.updateFromControlPoints();

	dartBottom.setColor(sf::Color::Red);
	dartBottom.setWidth(50.f);
	dartBottom.setInnerDistanceMultiplier(0.1f); // 0 is solid triangle dart
	dartBottom.setControlPoints({ 300.f, 130.f }, { 100.f, 80.f }); // from (300, 130) to (100, 80)
	dartBottom.updateFromControlPoints();



	standardStock.setColor(sf::Color::Magenta);
	standardStock.setWidth(50.f);
	standardStock.setControlPoints({ 100.f, 150.f }, { 300.f, 200.f }); // from (100, 150) to (300, 200)
	standardStock.updateFromControlPoints();

	standardAdjusted.setColor(sf::Color::Blue);
	standardAdjusted.setWidth(50.f);
	standardAdjusted.setHeadSize(50.f);
	standardAdjusted.setHeadOvershootSize(50.f);
	standardAdjusted.setStartThickness(30.f);
	standardAdjusted.setEndThickness(10.f);
	standardAdjusted.setControlPoints({ 100.f, 200.f }, { 300.f, 250.f }); // from (100, 200) to (300, 250)
	standardAdjusted.updateFromControlPoints();



	standardDoubleEndedStock.setColor(sf::Color::Green);
	standardDoubleEndedStock.setWidth(50.f);
	standardDoubleEndedStock.setControlPoints({ 100.f, 300.f }, { 500.f, 350.f }); // from (100, 300) to (500, 350)
	standardDoubleEndedStock.updateFromControlPoints();

	standardDoubleEndedAdjusted1.setColor(sf::Color::Cyan);
	standardDoubleEndedAdjusted1.setWidth(50.f);
	standardDoubleEndedAdjusted1.setEndHeadSize(50.f);
	standardDoubleEndedAdjusted1.setStartHeadSize(20.f);
	standardDoubleEndedAdjusted1.setEndHeadOvershootSize(10.f);
	standardDoubleEndedAdjusted1.setStartHeadOvershootSize(35.f);
	standardDoubleEndedAdjusted1.setStartHeadWidthMultiplier(0.5f);
	standardDoubleEndedAdjusted1.setStartThickness(5.f);
	standardDoubleEndedAdjusted1.setEndThickness(15.f);
	standardDoubleEndedAdjusted1.setControlPoints({ 100.f, 350.f }, { 500.f, 400.f }); // from (100, 350) to (500, 400)
	standardDoubleEndedAdjusted1.updateFromControlPoints();

	standardDoubleEndedAdjusted2.setColor(sf::Color::White);
	standardDoubleEndedAdjusted2.setWidth(50.f);
	standardDoubleEndedAdjusted2.setEndHeadSize(50.f);
	standardDoubleEndedAdjusted2.setStartHeadSize(0.f);
	standardDoubleEndedAdjusted2.setEndHeadOvershootSize(0.f);
	standardDoubleEndedAdjusted2.setStartHeadOvershootSize(-35.f);
	standardDoubleEndedAdjusted2.setStartHeadWidthMultiplier(0.5f);
	standardDoubleEndedAdjusted2.setStartThickness(25.f);
	standardDoubleEndedAdjusted2.setEndThickness(10.f);
	standardDoubleEndedAdjusted2.setControlPoints({ 100.f, 400.f }, { 500.f, 450.f }); // from (100, 400) to (500, 450)
	standardDoubleEndedAdjusted2.updateFromControlPoints();



	sf::RenderWindow window(sf::VideoMode(600u, 540u), "Grambol Simple Example - Arrows", sf::Style::Default);
	while (window.isOpen())
	{
		sf::Event event;
		while (window.pollEvent(event)) if (event.type == sf::Event::Closed) window.close();

		window.clear();

		window.draw(dartBottom);
		window.draw(dartTop);
		window.draw(standardStock);
		window.draw(standardAdjusted);
		window.draw(standardDoubleEndedStock);
		window.draw(standardDoubleEndedAdjusted1);
		window.draw(standardDoubleEndedAdjusted2);

		window.display();
	}
}
```
The code above displays:  
![Simple Example](https://i.imgur.com/h9TkhhK.png)  
Adding anti-alias displays:  
![Simple Example](https://i.imgur.com/JJRkJSM.png)




