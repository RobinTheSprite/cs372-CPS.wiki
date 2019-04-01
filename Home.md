# Welcome to the cs372-CPS wiki!

The shapes generate a stringstream that the user is responsible for piping into a file. The user is also responsible for adding the "%!" as the first line and "showpage" where the user wants a new page.

## Build Instructions
In a build directory run `cmake` on CMakeLists.txt.

Compile the project by running `make` in the build directoy.

This compiles two binaries test_cps and example_cps.

## Documentation

The entire project is encapsulated in a namespace named `cps`

### Namespace Constants

| Name        | Type   | Value |
|:----------- |:------:|:----- |
| START_FILE  | string | "%!PS" |
| SHOWPAGE    | string | "showpage" |
| INCH        | double | 72.0 |

### Shape

| Public Methods                          | Description | 
|:--------------------------------------- |:----------- |
| virtual ~Shape()                        | stuff       |
| virtual double get_height() const       |             |
| virtual double get_width() const        |             |
| virtual void set_height(double height)  |             |
| virtual void set_width(double width)    |             |
| virtual std::stringstream generate()=0  |             |

### Circle

Inherits from Shape.

Constructor takes a radius.

Overrides all of Shape's member functions.

### Rectangle and Spacer

Inherits from Shape.

Constructors take a width and a height.

### Polygon

Inherits from Shape.

Constructor takes number of sides and side length.

### Triangle and Square

Inherits from Polygon.

### CompoundShape

Inherits from Shape

| Public Methods                                        | Description | 
|:------------------------------------------------------|:----------- |
| explicit CompoundShape(std::vector<Shape_ptr> shapes) | stuff       |
| virtual ~CompoundShape()                              |             |
| void pushShape(Shape_ptr shape)                       |             |
| size_t get_numShapes() const                          |             |
| iterator begin()                                      |             |
| iterator end()                                        |             |
| const_iterator begin() const                          |             |
| const_iterator end() const                            |             |