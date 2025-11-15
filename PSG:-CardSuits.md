# Introduction
Provides symbols for the suits of a standard pack of cards.

All are [[Plain Symbol|PlainSymbol]]s so they have a single-colour that can be changed.

"Symbol Area" is the 2D rectangle that is defined by Symbol. The symbol may or may not reach the boundaries or even pass them.

> All symbols in this group are **transparency-compatible** - no overlapping triangles.

# List of Symbols
All symbols are solid (filled).

- [Heart](#heart)  
Calculated curved heart shape.
- [Diamond](#diamond)  
Very simple diamond shape.
- [Spade](#spade)  
Calculated curved spade shape.
- [Club](#club)  
Calculated curved club shape.

# Usage
This Provided Symbol Group (gr::CardSuit) uses templates to specify which symbol to use.  
An enum class (gr::Selection::CardSuit) is provided to select the exact symbol in the template.  
For example:  
`gr::CardSuit<gr::Selection::CardSuit::Heart> symbol;` creates a heart symbol,  
whereas  
`gr::CardSuit<gr::Selection::CardSuit::Diamond> symbol;` creates a diamond symbol.


# Symbols
All symbols - except Club - reach the extreme edge of the symbol. Club reaches the bottom edge but not the top, left or right edges.

## Heart
A mathematic curve-based solid shape.  
`triangle fan`
> The new of edges can be customised with a minimum of 3; anything less is rounded up to 3.  
> Note that the likelyhood of (first) a recognisable shape and (second) smooth curvature increases with a greater number of edges. An acceptable minimum amount for a "low-poly" might be 13.

## Diamond
A simple solid shape.  
`triangle fan`
> This shape is always 4 edges so the number of edges cannot be changed for this symbol.

## Spade
A mathematic curve-based solid shape (similar to an upside version of the heart).  
`triangle fan`
> The new of edges can be customised with a minimum of 3; anything less is rounded up to 3.  
> Note that the likelyhood of (first) a recognisable shape and (second) smooth curvature increases with a greater number of edges. An acceptable minimum amount for a "low-poly" might be 40. For a similar shape to the highest quality version, you might need at least 60.

## Club
A mathematic curve-based solid shape.  
`triangle fan`
> The new of edges can be customised with a minimum of 13; anything less is rounded up to 13.  
> Note that the likelyhood of a recognisable shape and smooth curvature increases with a greater number of edges. An acceptable minimum amount for a "low-poly" might be 30. For a similar shape to the highest quality version, you might be able to get away with less, such as 22 or 25.



# "PSG: CardSuits" simple example:
```CPP
#include <Grambol.hpp>

#include <SFML/Graphics.hpp>

int main()
{
	gr::CardSuit<gr::Selection::CardSuit::Heart> heart;
	gr::CardSuit<gr::Selection::CardSuit::Diamond> diamond;
	gr::CardSuit<gr::Selection::CardSuit::Spade> spade;
	gr::CardSuit<gr::Selection::CardSuit::Club> club;

	spade.setSize({ 150.f, 150.f });
	spade.setPosition({ 50.f, 50.f });
	spade.setColor(sf::Color::Black);

	heart.setSize({ 150.f, 150.f });
	heart.setPosition({ 250.f, 50.f });
	heart.setColor(sf::Color::Red);

	diamond.setSize({ 150.f, 150.f });
	diamond.setPosition({ 50.f, 250.f });
	diamond.setColor(sf::Color::Red);

	club.setSize({ 150.f, 150.f });
	club.setPosition({ 250.f, 250.f });
	club.setColor(sf::Color::Black);
	
	sf::RenderWindow window(sf::VideoMode({ 450u, 450u }), "Grambol Simple Example - CardSuits", sf::Style::Default, sf::State::Windowed);
	while (window.isOpen())
	{
		while (const auto event{ window.pollEvent() }) if (event->is<sf::Event::Closed>()) window.close();
		window.clear();

		window.draw(heart);
		window.draw(diamond);
		window.draw(spade);
		window.draw(club);

		window.display();
	}
}
```
The code above displays:  
![Simple Example](https://images2.imgbox.com/3d/78/ldQAVKuP_o.png)  
Adding anti-alias displays:  
![Simple Example](https://images2.imgbox.com/13/bd/SjAY3Mly_o.png)



