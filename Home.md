# Welcome to the cs372-CPS wiki!

This is a domain specific language called cps("C++ to PostScript"). It is an abstraction over postscript which allows the user to ineract with it in simpler terms using C++. Clients can use this library to generate PostScript fragments. These fragments can easily be concatonated and outputed to a file. Refere to the example program for help.

## Build Instructions
In a build directory run `cmake` on CMakeLists.txt.

Compile the project by running `make` in the build directoy.

This compiles two binaries test_cps and example_cps.

# Documentation

The entire project is encapsulated in a namespace named `cps`.

### Namespace Constants

| Name        | Type         | Value |
|:----------- |:------------:|:----- |
| START_FILE  | const string | "%!PS" |
| SHOWPAGE    | const string | "showpage" |
| INCH        | const double | 72.0 |

## Class Heirarchy

+ Shape
  * Circle
  * Rectangle
  * Spacer
  * Polygon
    - Triangle
    - Square
  * CompoundShape
    - LayeredShapes
    - HorizontalShapes
    - VerticalShapes

## Shape

Is an abstract class.

| Public Methods                          |
|:--------------------------------------- |
| virtual ~Shape()                        |
| virtual double get_height() const       |
| virtual double get_width() const        |
| virtual void set_height(double height)  |
| virtual void set_width(double width)    |
| virtual std::stringstream generate()=0  |

Defines a scoped name spcifier

`Shape_ptr = std::unique_ptr<Shape>`

### Circle

Inherits from Shape.

Constructor `explicit Circle(double radius);`

### Rectangle

Inherits from Shape.

Constructor `explicit Rectangle(double width, double height);`

### Spacer

Inherits from Shape.

Constructor `explicit Spacer(double width, double height);`

### Polygon

Inherits from Shape.

Constructor `Polygon(int numSides, double sideLength);`

### Triangle

Inherits from Polygon.

Constructor `Triangle(double sideLength);`

### Square

Inherits from Polygon

Constructor `Square(double sideLength);`

### Rotated

Inherits from Shape.

Constructor `Rotated(Shape_ptr originalShape, int degrees);`

### Scaled

Inherits from shape.

Constructor `Rotated(Shape &originalShape, int degrees);`

### Skyline

Inherits from Shape.

Constructor `Skyline(int numBuildings);`

## CompoundShape

Inherits from Shape.

Is an abstract class.

| Public Methods                                        |
|:------------------------------------------------------|
| explicit CompoundShape(std::vector<Shape_ptr> shapes) |
| virtual ~CompoundShape()                              |
| void pushShape(Shape_ptr shape)                       |
| size_t get_numShapes() const                          |
| iterator begin()                                      |
| iterator end()                                        |
| const_iterator begin() const                          |
| const_iterator end() const                            |

Defines two scoped name specifiers

`iterator = std::vector<Shape_ptr>::iterator`

`const_iterator = std::vector<Shape_ptr>::const_iterator`

Overrides set_height and set_width to do nothing.

Makes get_width and get_height pure virtual functions.

### LayeredShapes

Inherits from CompoundShape

Constructor `explicit LayeredShapes(std::vector<Shape_ptr> shapes = {});`

### HorizontalShapes

Inherits from CompoundShape

Constructor `explicit HorizontalShapes(std::vector<Shape_ptr> shapes = {});`

### VerticalShapes

Inherits from CompoundShape

Constructor `explicit VerticalShapes(std::vector<Shape_ptr> shapes = {});`
