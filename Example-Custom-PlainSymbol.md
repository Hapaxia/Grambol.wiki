# Introduction
This is an example of a custom symbol that derives from [PlainSymbol] (it's a single colour symbol) and its form can be modified.

The symbol will be a sort of spiral - following the edges of the 2D shape, giving it a square (or rectangle) overall shape. It will look a little bit like a snake game (or a "light cycle" type of image) that continues inwards from one corner after travelling around its edge and the travelling around inside that previous edge.

It will have the ability to specify how many times it travels all the way around before stopping as well as the "step" - the distance between each turn (a smaller step places them closer). Note that the step is a multiplier of the overall size in the direction so would be different for x and y if the symbol is not square.

The symbol will be drawn using the line primitive (actually, the line strip) so we will draw it offset by (0.5, 0.5) to place those corners right in the centre of the pixel (on the non-rotated one, anyway).

It will need to store two things: the step size (multiplier) and the number of layers (number of turns). Methods will be added to set those values but default values will be initialised in the constructor.

Here's the symbol class:  
```c++
class CustomSymbol : public gr::PlainSymbol
{
public:
    CustomSymbol() : PlainSymbol(sf::PrimitiveType::LineStrip), m_layers{ 3u }, m_step{ 0.2f } { }

    void setNumberOfLayers(const std::size_t numberOfLayers) { m_layers = numberOfLayers; priv_update(); }
    void setLayerStep(const float layerStep) { m_step = layerStep; priv_update(); }

private:
    std::size_t m_layers;
    float m_step;

    virtual std::size_t priv_getNumberOfVertices() const final override { return m_layers * 4u; }
    virtual sf::Vector2f priv_getVertexPosition(std::size_t vertexIndex) const final override
    {
        const std::size_t corner{ vertexIndex % 4u };
        const std::size_t layer{ vertexIndex / 4u };

        const float layerPosition{ 1.f - (m_step * layer) };
        sf::Vector2f position{ layerPosition, layerPosition };

        switch (corner)
        {
        case 0u:
            position.x += m_step;
            if (position.x > 1.f)
                position.x = 1.f;
            position.y = 1.f - position.y;
            break;
        case 1u:
            position.y = 1.f - position.y;
            // no break
        case 2u:
            position.x = 1.f - position.x;
            break;
        case 3u:
        default:
            ;
        }

        return position;
    }
};
```

You will notice that we can do more complicated code inside priv_getVertexPosition than is shown in the simple examples. This example is still a relatively simple one. Much more complex calculations can be done. If you think that the calculations are too much to be done for each vertex (for very slow calculations and for many many vertices!), you can do some "pre-calculations" and store them and then use those inside priv_getVertexPosition.

Here's a full example that displays that symbol in three ways; it also includes the code above so this can be run as-is:  
```c++
#include <Grambol/PlainSymbol.hpp>
#include <SFML/Graphics.hpp>

class CustomSymbol : public gr::PlainSymbol
{
public:
    CustomSymbol() : PlainSymbol(sf::PrimitiveType::LineStrip), m_layers{ 3u }, m_step{ 0.2f } { }

    void setNumberOfLayers(const std::size_t numberOfLayers) { m_layers = numberOfLayers; priv_update(); }
    void setLayerStep(const float layerStep) { m_step = layerStep; priv_update(); }

private:
    std::size_t m_layers;
    float m_step;

    virtual std::size_t priv_getNumberOfVertices() const final override { return m_layers * 4u; }
    virtual sf::Vector2f priv_getVertexPosition(std::size_t vertexIndex) const final override
    {
        const std::size_t corner{ vertexIndex % 4u };
        const std::size_t layer{ vertexIndex / 4u };

        const float layerPosition{ 1.f - (m_step * layer) };
        sf::Vector2f position{ layerPosition, layerPosition };

        switch (corner)
        {
        case 0u:
            position.x += m_step;
            if (position.x > 1.f)
                position.x = 1.f;
            position.y = 1.f - position.y;
            break;
        case 1u:
            position.y = 1.f - position.y;
            // no break
        case 2u:
            position.x = 1.f - position.x;
            break;
        case 3u:
        default:
            ;
        }

        return position;
    }
};

int main()
{
    sf::RenderWindow window(sf::VideoMode(700u, 250u), "");
    window.setFramerateLimit(12u);

    CustomSymbol customSymbol1;
    customSymbol1.setColor(sf::Color::Yellow);
    customSymbol1.setSize({ 200.f, 200.f });
    customSymbol1.setOrigin(customSymbol1.getSize() / 2.f);
    customSymbol1.setPosition({ 125.5f, 125.5f });

    CustomSymbol customSymbol2{ customSymbol1 };
    customSymbol2.setColor(sf::Color::Blue);
    customSymbol2.setSize({ 150.f, 150.f });
    customSymbol2.setOrigin(customSymbol2.getSize() / 2.f);
    customSymbol2.setPosition({ 350.f, 125.f });
    customSymbol2.setRotation(20.f);

    customSymbol1.setNumberOfLayers(21u);
    customSymbol1.setLayerStep(0.025f);

    CustomSymbol customSymbol3 = customSymbol1;
    customSymbol3.setNumberOfLayers(11u);
    customSymbol3.setPosition({ 575.5f, 125.5f });

    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }

        window.clear(sf::Color(24, 48, 32));
        window.draw(customSymbol3);
        window.draw(customSymbol2);
        window.draw(customSymbol1);
        window.display();
    }
}
```
The code above displays:  
![Example Custom PlainSymbol](https://i.imgur.com/feiQk4e.png)





[PlainSymbol]: PlainSymbol