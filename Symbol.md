# Symbol
The main base class that is the heart of Grambol.

Everything can be done with just this class - although using **PlainSymbol** and **FullSymbol** makes it easier to do specific things and should generally be used instead of using Symbol directly (they both derive from **Symbol** but add specific features). However, using **Symbol** directly would be required to have access to textures.

The **Symbol** class is similar in approach to [SFML]'s own shape class: symbols are created by deriving from the base class and then provides (overrides) "getters" for the number of vertices and the position for each vertex.  
Two main differences are:  
- a Symbol has a stored 2D "size" and all vertex positions are ratios (0-1) of this size rather than absolute positions, and
- the Symbol only updates its actual display vertices when requested by the derived classes rather than automatically and immediately, allowing for more efficient modifications (i.e. waiting until all modifications to the symbol have been made before updating all vertices).

# Usage
**Symbol**, **PlainSymbol** and **FullSymbol** are all base classes and _must_ be derived before an instance can be created.  

## Deriving
Creating a new symbol that derives from Symbol:  
```c++
class NewSymbol : public gr::Symbol
{
public:
    NewSymbol() : Symbol(sf::PrimitiveType::TriangleStrip) { }
private:
    virtual std::size_t priv_getNumberOfVertices() const final override { return 4u; }
    virtual sf::Vertex priv_getVertex(std::size_t vertexIndex) const final override
    {
        return sf::Vertex({ static_cast<float>(vertexIndex % 2u), static_cast<float>(vertexIndex / 2u) });
    }
}
```
Here, the NewSymbol class derives publicly from gr::Symbol.  
Its public constructor calls Symbol's constructor with an sf::PrimitiveType as a parameter (this is required), which sets the primitive type for this symbol.  
There are two private virtual methods that must be overridden:  
- priv_getNumberOfVertices - must return the number of vertices required for this symbol,
- priv_getVertex - must return an [sf::Vertex] for the requested index.

In the example above, the symbol is four vertices and they zig-zag in a 'Z' shape across the entire 2D symbol with a default colour (white) - although this can be altered ([sf::Color]) before returning it (or within sf::Vertex's constructor) - the [sf::Vertex] can technically be any [sf::Vertex]. If the primitive type was a LineStrip, it would draw a Z shape. However, since the primitive type is a TriangleStrip, this draws a quad/rectangle.

## Instance
First, create an instance of the final derived class:  
(in our examples, we will use the NewSymbol class described above)  
`NewSymbol newSymbol;`

Then we should set its initial size (for example, 100x100):  
`newSymbol.setSize({ 100.f, 100.f });`

And then, since **Symbol** is derived from SFML's [sf::Transformable] class, we can perform any usual SFML transformations (for example, playing its top-left corner at (50, 50):  
`newSymbol.setPosition({ 50.f, 50.f });`

The only thing left to do is to draw it. Since **Symbol** is also derived from SFML's [sf::Drawable] class, this is simple and is done in the usual SFML way:  
`window.draw(newSymbol);`  
presuming that "window" is an [sf::RenderWindow] (or any [sf::RenderTarget]).

You can also "get" its current size:  
`newSymbol.getSize()`

## Modifications
If anything you add to the derived class changes what the vertices would be, you should call priv_update() afterwards.

For example, if you stored a colour as a private member and added setters and getters for that colour, the setter should change the colour member and the call the update. Remember that priv_getVertex would need to change the colour of the vertex to match that colour member.  
This is exactly what **PlainSymbol** does!

# Simple Example 1a
```c++
#include <Grambol/Symbol.hpp>
#include <SFML/Graphics.hpp>
class NewSymbol : public gr::Symbol
{
public:
    NewSymbol() : Symbol(sf::PrimitiveType::TriangleStrip) { }
private:
    virtual std::size_t priv_getNumberOfVertices() const final override { return 4u; }
    virtual sf::Vertex priv_getVertex(std::size_t vertexIndex) const final override
    {
        return sf::Vertex({ static_cast<float>(vertexIndex % 2u), static_cast<float>(vertexIndex / 2u) });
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
![Simple Example 1a](https://i.imgur.com/SKZdZes.png)

# Simple Example 1b
```c++
#include <Grambol/Symbol.hpp>
#include <SFML/Graphics.hpp>
class NewSymbol : public gr::Symbol
{
public:
    NewSymbol() : Symbol(sf::PrimitiveType::LineStrip) { }
private:
    virtual std::size_t priv_getNumberOfVertices() const final override { return 4u; }
    virtual sf::Vertex priv_getVertex(std::size_t vertexIndex) const final override
    {
        return sf::Vertex({ static_cast<float>(vertexIndex % 2u), static_cast<float>(vertexIndex / 2u) });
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
![Simple Example 1b](https://i.imgur.com/OcDEhpR.png)











[SFML]: https://www.sfml-dev.org
[sf::Drawable]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Drawable.php
[sf::Transformable]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Transformable.php
[sf::RenderWindow]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1RenderWindow.php
[sf::RenderTarget]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1RenderTarget.php
[sf::Color]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Color.php
[sf::Vertex]: https://www.sfml-dev.org/documentation/2.5.1/classsf_1_1Vertex.php
