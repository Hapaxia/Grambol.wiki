# Introduction
The **FullSymbol** class is the base class to use for multi-colour symbols.

In fact, the main difference between **FullSymbol** and [PlainSymbol] is that FullSymbol adds ability to _set_ and _get_ multiples colours, allowing a palette of different colours to be available to each vertex.

NOTE: **FullSymbol** derives from [Symbol] therefore has all the same features while adding multi-colour palette features so it would help to read and understand the page on [Symbol] first. It's also worth reading [PlainSymbol] first too as that is a simpler class although this is not much more complicated!

# Usage
**FullSymbol** _must_ be derived before an instance can be created.

## Deriving
This is _very_ similar to deriving from [Symbol].  
The main difference is that a palette of colours can be stored and referenced per vertex.  
The number of colours must be set at construction but the colours themselves may be changed freely; initial colours can also be set within the constructor.

```c++
class NewSymbol : public gr::FullSymbol
{
public:
    NewSymbol() : FullSymbol(sf::PrimitiveType::Triangles, { sf::Color::Red, sf::Color::Yellow }) { }
private:
    virtual std::size_t priv_getNumberOfVertices() const final override { return 6u; }
    virtual sf::Vertex priv_getVertex(std::size_t vertexIndex) const final override
    {
        return sf::Vertex({ static_cast<float>(vertexIndex % 2u), vertexIndex == 2u ? 1.f : static_cast<float>(vertexIndex / 4u) }, vertexIndex < 3u ? getColor(0u) : getColor(1u));
    }
};
```
Here, the NewSymbol class derives publicly from gr::FullSymbol.  
Its public constructor calls FullSymbol's constructor with an sf::PrimitiveType as a parameter, which sets the primitive type for this symbol. It also passes an initializer list of [sf::Color]s that sets the palette (including its number of colours). Note that you can simply just pass the number of colours here instead of the initializer list and then set the colours later.    
There are two private virtual methods that must be overridden:  
- priv_getNumberOfVertices - must return the number of vertices required for this symbol,
- priv_getVertex - must return an [sf::Vertex] for the requested index. This can access the palette of colours.

In the example above, the symbol is six vertices and they form two triangles: one that covers the top-left half of the symbol with the first colour, the other that covers the bottom-left half of the symbol with the second colour. The primitive in this example is Triangles as they need to be separated to allow them to be assigned separate colours.

## Instance
First, create an instance of the final derived class:  
(in our examples, we will use the NewSymbol class described above)  
`NewSymbol newSymbol;`

Then we should set its initial size (for example, 100x100):  
`newSymbol.setSize({ 100.f, 100.f });`

And then, since **FullSymbol** is derived from [Symbol] and that is derived from SFML's [sf::Transformable] class, we can perform any usual [SFML] transformations (for example, playing its top-left corner at (50, 50):  
`newSymbol.setPosition({ 50.f, 50.f });`

The only thing left to do is to draw it. Since **FullSymbol** is derived from [Symbol] and that is also derived from SFML's [sf::Drawable] class, this is simple and is done in the usual [SFML] way:  
`window.draw(newSymbol);`  
presuming that "window" is an [sf::RenderWindow] (or any [sf::RenderTarget]).

You can "get" its current size:  
`newSymbol.getSize()`

You can get info about the palette:  
- `newSymbol.getColor(colorIndex)` - to get an [sf::Vertex] representing the colour in the palette at the specified index.
- `newSymbol.getNumberOfColors()` - to get the number of colours in the palette.

You can also change the colours stored in the palette:  
- `newSymbol.setColor(colorIndex, color)` - to set the colour at the specified index to color (an [sf::Color]).
- `newSymbol.setColors(colors)` - to set multiple colours by passing an std::vector of [sf::Color]s, starting from the first colour.

## Modifications
If anything you add to the derived class changes what the vertices would be, you should call priv_update() afterwards.

For examples, if you wanted to add a method to change the number of vertices or a method to change the form of the symbol (different vertices' positions) or even to change the size of the palette, you should update it after it is modified.

# Simple Example 1
```c++
#include <Grambol/FullSymbol.hpp>
#include <SFML/Graphics.hpp>
class NewSymbol : public gr::FullSymbol
{
public:
    NewSymbol() : FullSymbol(sf::PrimitiveType::Triangles, { sf::Color::Red, sf::Color::Yellow }) { }
private:
    virtual std::size_t priv_getNumberOfVertices() const final override { return 6u; }
    virtual sf::Vertex priv_getVertex(std::size_t vertexIndex) const final override
    {
        return sf::Vertex({ static_cast<float>(vertexIndex % 2u), vertexIndex == 2u ? 1.f : static_cast<float>(vertexIndex / 4u) }, vertexIndex < 3u ? getColor(0u) : getColor(1u));
    }
};
int main()
{
    sf::RenderWindow window(sf::VideoMode(200u, 200u), "");
    NewSymbol newSymbol;
    newSymbol.setSize({ 100.f, 100.f });
    newSymbol.setPosition({ 50.f, 50.f });
    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }
        window.clear();
        window.draw(newSymbol);
        window.display();
    }
}

```
The code above displays:  
![Simple Example 1](https://i.imgur.com/aPntMMe.png)




















[Symbol]: Symbol
[PlainSymbol]: PlainSymbol
[SFML]: https://www.sfml-dev.org
[sf::Drawable]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Drawable.php
[sf::Transformable]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Transformable.php
[sf::RenderWindow]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1RenderWindow.php
[sf::RenderTarget]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1RenderTarget.php
[sf::Color]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Color.php
[sf::Vertex]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Vertex.php
