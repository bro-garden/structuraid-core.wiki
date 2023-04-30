## Egineering::Locations::Absolute

This is an abstraction of global (x, y, z) coordinates. it exposes value_x, value_y and value_z attributes.

### Getting an Engineering::Array from an absolute location

This is done by #to_a method, which returns an object instance of Engineering::Array, of [[value_x], [value_y], [value_z]] structure.

## Engineering::Locations::Relative

This is an abstraction of relative (1, 2, 3) coordinates. it exposes value_1, value_2, value_3, and angle attributes.

### Rules

#### instantiating

In order to create an object of this class, there are n ways:

- Basic form: in this case, is needed an origin (can be absolute or relative), and the values value_1, value_2, value_3.
    
    ```ruby
    relative = Engineering::Locations::Relative.new(value_1:, value_2:, value_3:, origin:)
    ```
    
    ![Untitled](https://user-images.githubusercontent.com/27536621/235346387-e4e87f9f-044a-4c54-883a-1b1fc689352f.png)
    
- from_location_to_location: in this case, is needed an origin (:from)  and a target  (:to),  can be absolute or relative
    
    ```ruby
    relative = Engineering::Locations::Relative.from_location_to_location(from:, to:)
    ```
    

### Methods

#### #to_a

I used to return the coordinates of the location into an object instance of Engineering::Array [[value_1], [value_2], [value_3]]

#### #to_vector

I used to return the coordinates of the location into an object instance of Engineering::Vector value_i = value_1, value_j = value_2, value_k = value_3

#### #align_axis_1_with(vector:)

Each object of Engineering::Locations::Relative has by default an angle of 0, of the relative axes 1, 2, 3; in terms of global axes X, Y, Z. this angle is measured between X axis and the point:

![Untitled 1](https://user-images.githubusercontent.com/27536621/235346396-acb0e92c-9297-4642-8abb-c4f09b3a35e5.png)