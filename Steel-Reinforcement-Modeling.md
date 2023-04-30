# Reinforcement

Created: February 20, 2023 9:03 AM
Deprecated: No

# Basic footing example schema
![Untitled](https://user-images.githubusercontent.com/27536621/235346510-5192b7d9-6d1e-4f8c-80a1-211129df4af0.png)


# Elements::Reinforcement::StraightLongitudinal

## Constructor

In a bending element, it’s essential to know if the reinforcement is at the top (above_middle = true) or at the bottom (above_middle = false) of the element; this is for geometry interests.

![Untitled 1](https://user-images.githubusercontent.com/27536621/235346527-4826bdfd-8db5-4ad2-aa65-c299a8758b02.png)


A longitudinal reinforcement should have a direction of distribution:
![Untitled 2](https://user-images.githubusercontent.com/27536621/235346533-034b16b9-435f-4a4f-9bf7-8875ad3af11a.png)


![Untitled 3](https://user-images.githubusercontent.com/27536621/235346534-db595933-e0b9-460b-9da6-923abe6c074d.png)



So, for instantiating purposes, the constructor of this class will need these two parameters.

## Layer of rebar

Take a look at this schema, of a section of a beam:

![Untitled 4](https://user-images.githubusercontent.com/27536621/235346541-a1e339a0-e11b-404e-8bfd-d16cca692880.png)


A layer of reinforcement is each configuration of a number_of_rebars of any rebar covering a zone contained by a start_location and end_location, giving us the length of the layer and distribution of the number_of_rebars

So following the example on a footing and looking at the bottom reinforcement.

For a bottom reinforcement with distribution_direction = :length_1 what is `Elements::Reinforcement::StraightLongitudinal.new(distribution_direction: :length_1, above_middle: false)`

![Untitled 5](https://user-images.githubusercontent.com/27536621/235346544-a076dd5c-badd-4db5-b492-8bcc8ecca46e.png)

each color represents a zone of a layer.

For a bottom reinforcement with distribution_direction = :length_2 what is `Elements::Reinforcement::StraightLongitudinal.new(distribution_direction: :length_2, above_middle: false)`

![Untitled 6](https://user-images.githubusercontent.com/27536621/235346549-3583e904-9565-4032-8b16-c088e7849f32.png)

each color represents a zone of a layer.

## Elements::Reinforcement::StraightLongitudinal #add_layer

start_location and end_location contain coordinates relative to the centroid of the structural element. Adding a layer assumes the layer will be at the offset from a face (bottom or top) of the element.

![Untitled 7](https://user-images.githubusercontent.com/27536621/235346613-2eb2ff06-3d43-46cd-8e04-a5b0f49b9e5a.png)

With this example, take a direction_length_2 at the next image. Once locations are seted-up, they must be corrected depending on the rebar diameter:

![Untitled 8](https://user-images.githubusercontent.com/27536621/235346618-743ebf1a-e231-4ff9-a5f0-09d0a1088dbc.png)

## Elements::Reinforcement::StraightLongitudinal #centroid_height

![Untitled 9](https://user-images.githubusercontent.com/27536621/235346626-69ca58f6-e00c-4091-b976-1e0595f07a68.png)

## Elements::Reinforcement::StraightLongitudinal #change_layer_rebar_configuration

The design process could require the capacity to change the amount o number of longitudinal rebar. When changing the layer’s rebar configuration, value_3 of start and end locations should be updated:

By this sustentation, z is the value_3 of each mentioned location.

For top reinforcement:

![Untitled 10](https://user-images.githubusercontent.com/27536621/235346632-79447a9c-2f13-47b6-aec9-79d2722b42b9.png)

for bottom reinforcement:

![Untitled 11](https://user-images.githubusercontent.com/27536621/235346641-eb6ef061-9af3-4ce5-af06-01a3d928573b.png)

### concluded formula:

![Untitled 12](https://user-images.githubusercontent.com/27536621/235346643-65da5cf5-9693-4c8f-881b-0f1027ba78b6.png)
