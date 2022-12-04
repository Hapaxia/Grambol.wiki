# Introduction
The **PlainSymbol** is the base class to use for single-colour symbols.

In fact, the main difference between **PlainSymbol** and [Symbol] is that PlainSymbol adds ability to _set_ and _get_ its colour. One thing to note is that, unlike an uninitialised [sf::Color] (which defaults to white), PlainSymbol's colour defaults to black. This is important to remember if you are trying to display it on a black background!

NOTE: **PlainSymbol** derives from [Symbol] therefore has all the same features while adding colour features so it would help to read and understand the page on [Symbol] first.

# Usage
**PlainSymbol** _must_ be derived before an instance can be created.

## Deriving
This is _very_ similar to deriving from [Symbol].  
The main difference is that priv_getVertex is now priv_getVertexPosition and only returns the position of that vertex, ignoring the rest of the [sf::Vertex] (i.e. colour and texture co-ordinates).

```c++
class NewSymbol : public gr::PlainSymbol
{
public:
    NewSymbol() : PlainSymbol(sf::PrimitiveType::LineStrip) { }
private:
    virtual std::size_t priv_getNumberOfVertices() const final override { return 4u; }
    virtual sf::Vector2f priv_getVertexPosition(std::size_t vertexIndex) const final override
    {
        return{ static_cast<float>(vertexIndex % 2u), static_cast<float>(vertexIndex / 2u) };
    }
};
```
Here, the NewSymbol class derives publicly from gr::PlainSymbol.  
Its public constructor calls PlainSymbol's constructor with an sf::PrimitiveType as a parameter (this is required), which sets the primitive type for this symbol.  
There are two private virtual methods that must be overridden:  
- priv_getNumberOfVertices - must return the number of vertices required for this symbol,
- priv_getVertexPosition - must return an [sf::Vector2f] that represents the position for the requested index.

In the example above, the symbol is four vertices and they zig-zag in a 'Z' shape across the entire 2D symbol. If the primitive type was a LineStrip, it would draw a Z shape. However, since the primitive type is a TriangleStrip, this draws a quad/rectangle.

## Instance
First, create an instance of the final derived class:  
(in our examples, we will use the NewSymbol class described above)  
`NewSymbol newSymbol;`

Then we should set its initial size (for example, 100x100):  
`newSymbol.setSize({ 100.f, 100.f });`

Then, we should probably set its colour (which takes an [sf::Color]) unless we want it to stay its default black colour (for example, to cyan):  
`newSymbol.setColor(sf::Color::Cyan);`

And then, since **PlainSymbol** is derived from **Symbol** and that is derived from SFML's [sf::Transformable] class, we can perform any usual SFML transformations (for example, placing its top-left corner at (50, 50):  
`newSymbol.setPosition({ 50.f, 50.f });`

The only thing left to do is to draw it. Since **PlainSymbol** is derived from **Symbol** and that is also derived from SFML's [sf::Drawable] class, this is simple and is done in the usual SFML way:  
`window.draw(newSymbol);`  
presuming that "window" is an [sf::RenderWindow] (or any [sf::RenderTarget]).

You can "get" its current size:  
`newSymbol.getSize()`

And you can also "get" its current colour:  
`newSymbol.getColor()`

## Modifications
If anything you add to the derived class changes what the vertices would be, you should call priv_update() afterwards.

For examples, if you wanted to add a method to change the number of vertices or a method to change the form of the symbol (different vertices' positions), you should update it after it is modified.

# Simple Example 1
```c++
#include <Grambol/PlainSymbol.hpp>
#include <SFML/Graphics.hpp>
class NewSymbol : public gr::PlainSymbol
{
public:
    NewSymbol() : PlainSymbol(sf::PrimitiveType::LineStrip) { }
private:
    virtual std::size_t priv_getNumberOfVertices() const final override { return 4u; }
    virtual sf::Vector2f priv_getVertexPosition(std::size_t vertexIndex) const final override
    {
        return{ static_cast<float>(vertexIndex % 2u), static_cast<float>(vertexIndex / 2u) };
    }
};
int main()
{
    sf::RenderWindow window(sf::VideoMode(200u, 200u), "");
    NewSymbol newSymbol;
    newSymbol.setSize({ 100.f, 100.f });
    newSymbol.setColor(sf::Color::Cyan);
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
![Simple Example 1](https://i.imgur.com/J8knMSy.png)

# Advanced Example
For a more advanced example, see [[Example-Custom-PlainSymbol|Example-Custom-PlainSymbol]]



























[Symbol]: Symbol
[SFML]: https://www.sfml-dev.org
[sf::Drawable]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Drawable.php
[sf::Transformable]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Transformable.php
[sf::RenderWindow]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1RenderWindow.php
[sf::RenderTarget]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1RenderTarget.php
[sf::Color]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Color.php
[sf::Vertex]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Vertex.php
[sf::Vector2f]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Vector2.php
