## Basic Instructions:

- Don't edit `src/rover`
- Don't edit `src/mars`
- Do edit `src/rl-agent` items

## src/rl-agent
`src/rl-agent/../environments/mars_env.py` 
- custom gym environment
- where reward function will be created. created in
```python
def reward_function(self)
```
- can add own code, don't change signature or return types
- can add global variables

#### End scenarios
1. Rover collides with an object
2. Power supply is exhausted (2000 steps)

#### Episodic variables
All variables listed here are provided and get reset every episode.

- `steps` - number of time steps associated with current episode. This is an observation-action-reward process (not distance traveled)
- `current_distance_to_checkpoint` - # of meters to checkpoint
- `closer_to_checkpoint` (_bool_) - boolean signifying if last step is closer to checkpoint
- `distance_travelled` (_float_) - total distance traveled (in meters)
- `collision_threshold` (_float_) - LIDAR detection for objects 45° to right/left within 4.5 meters
- `last_collision_threshold` (_float_) - previous `collision_threshold` of previous time step
- `x`, `y` (_float_, _float_) - current coordinates
- `last_position_x`, `last_position_y` (_float_, _float_) - coordinate location in previous time step
- `reward_in_episode` (_int_) - cumulative reward for the current episode. specific to participant (not comparable)
- `power_supply_range` (_int_) - range of the rover in a given episode. decrements by time steps, NOT distance traveled in order to prevent the Rover from getting stuck or if it flips due to fall/collision and cannot respond to commands