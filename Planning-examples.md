It is challenging to properly test the constrained planning plugin. How do I validate it works as it should, given the probabilistic nature of the planners and the orientation constraints that are difficult to visualize.

This page discusses existing and future planning examples to show the status of the planning plugin in detail.

A quick recap from the readme, running a specific planning examples entails two steps.

1. Launch the robot configuration move group node:
    - `roslaunch elion_examples panda_example.launch`
    - `roslaunch kuka_kr5_moveit_config demo.launch`
    - `roslaunch setup_1_moveit_config demo.launch` (welding examples)
2. Solve the planning problem base on a config file in [elion_examples/config](elion_examples/config), e.g. `rosrun elion_examples elion_run_example welding_example.json`.

# Table

See [this spreadsheet](https://docs.google.com/spreadsheets/d/1stQlRhBhPN7oWiNFP_NP_y2UuipUJ-9rYIfIOLDluFg/edit?usp=sharing), it is not finished yet. (Should I create a table here on the wiki?)

# Images and gifs

## Panda robot simple
Start and goal state are given as joint values. Constraints on x, y and z-position.

![panda example pos con](https://github.com/JeroenDM/elion/blob/devel/doc/panda_example_a.png)

## Panda robot position constraints rotated

![panda position constraints rotated](https://github.com/JeroenDM/elion/blob/devel/doc/panda_example_2.png)

## Kuka KR5

![kuka collision 1](https://github.com/JeroenDM/elion/blob/devel/doc/kuka_collision_1.gif)

![kuka collision 2](https://github.com/JeroenDM/elion/blob/devel/doc/kuka_collision_2.png)

# Orientation constraints

![panda example pos con](https://github.com/JeroenDM/elion/blob/devel/doc/panda_example_b.png)

# Combination position and orientation constraints

![welding_example](https://github.com/JeroenDM/elion/blob/devel/doc/welding_example.gif)

![welding example collision](https://github.com/JeroenDM/elion/blob/devel/doc/welding_example_collision.gif)


