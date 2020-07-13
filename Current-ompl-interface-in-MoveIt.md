My notes from going through the code of [the current ompl interface](https://github.com/ros-planning/moveit/tree/master/moveit_planners/ompl) in MoveIt.

## State space selection
The correct state space is created using state space factories and additional methods to select the correct factory. The planning context manager has a map with state-space factories. Based on the planning request, each factory gets a priority. For a specific request, the factory with the highest priority is selected, unless `enforce_joint_model_state_space` is `true`.

The priority is calculated based on

- Is there an IK solver? (for all groups?? is this necessary?)
- Are there joint or visibility constraints?
- Are there path constraints?

The priority values and selection process is shown below:
![state space priority](https://docs.google.com/drawings/d/e/2PACX-1vRz0ttXFM2U1ef3WedCRPWVQGbyu2WbEHA3VnzGu-N6TJsR9XYn0aMn3nlv3MUuQdOR-a0Nv644S6Mg/pub?w=576&h=245)

The priorities lead to the following state-space selection process:

![state space selection](https://docs.google.com/drawings/d/e/2PACX-1vQuLVVlHq7yeqGBehsiYpE3spPuYkTTSajS_rChITmUQ3W9EL7kVXngDpPSHJcTjgI-TOdBpbxQK0CZ/pub?w=1364&h=1048)

## PlannerManager::getPlanningContext

A call to this method goes through quite some layers.

- `PlannerManager::getPlanningContext` calls `OMPLInterface::getPlanningContext`.
- Which calls `PlanningContextManager::getPlanningContext`.
- Which does some work and calls another version of `PlanningContextManager::getPlanningContext`, after which some work work is done on this context.

## General notes
The long standing pose model issue is mentioned in [planning_context_manager.cpp](https://github.com/ros-planning/moveit/blob/d6666a9aee734acd1891a43657cf162c9ca4e9b7/moveit_planners/ompl/ompl_interface/src/planning_context_manager.cpp#L477).

Start state and state validity checker set at line 117 of [model_based_planning_context.cpp](https://github.com/ros-planning/moveit/blob/d6666a9aee734acd1891a43657cf162c9ca4e9b7/moveit_planners/ompl/ompl_interface/src/model_based_planning_context.cpp#L117), but possibly changed later on because the context is cleared?

It should be possible to use the same simple setup pointer for constrained planning. But the state space is used a lot. The constrained state space cannot be saved in the same member of `ModelBasedPlanningContextSpecification`. The simple setup is created in [planning_context_manager.cpp](https://github.com/ros-planning/moveit/blob/d6666a9aee734acd1891a43657cf162c9ca4e9b7/moveit_planners/ompl/ompl_interface/src/planning_context_manager.cpp#L347) at line 347.

What is the state tag used for (related to the `tag_snap_to_segment_`).

Why not inherit from `RealVectorStateSpace` instead of `StateSpace` to avoid code duplication?

All of the above could be replaced by a simpler if-else statement. Do we really need the flexibility of this priority?