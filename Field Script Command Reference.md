# Field Script Commands

## Entity
All entity commands must be prefixed with the entity they are affecting followed by a colon. Example: self.cloud:set_position( 0.51, 0.25, 0.35 )

| Command Name       | Arguments/Returns    | Description                                                   |
| ------------------- |:--------------------:| ------------------------------------------------------------:|
| set_position        | float, float, float  |Sets the position of an entity                                |
| get_position        | float, float, float  |Returns 3 values internally (X, Y, Z)                         |
| set_rotation        | float                |Sets the rotation of an entity                                |
| get_rotation        | float                |Returns the rotation of an entity                             |
| set_solid_radius    | float                |Sets the collision radius of an entity (See CTRL+ALT+E)       |
| get_solid_radius    | float                |Returns the value of the collision radius of an entity        |
| set_solid           | boolean              |Sets if an entity can collide with walkmesh/entities          |
| is_solid            | boolean              |Checks if an entity is solid or not                           |
| set_talk_radius     | float                |Sets the talk radius of an entiry (See CTRL+ALT+E)            |
| get_talk_radius     | boolean              |Returns the value of the talk radius of an entity             |
| set_talkable        | boolean              |Sets if an entity can talk with other entities                |
| is_talkable         | boolean              |Checks if an entity is talkable or not                        |
| set_visible         | boolean              |Sets if  an entity's model is rendered                        |
| is_visible          | boolean              |Checks if an entity is visible or not                         |
| set_move_auto_speed | float                |Sets the speed of an entity when move_to_position is used     |
| get_move_auto_speed | float                |Returns the value of the automatic move speed of an entity    |
| get_move_triangle_id| N/A                  |N/A                                                           |
| move_auto_rotation  | boolean              |Sets if an entity will auto turn in the direction its heading |
| move_auto_animation | boolean              |Sets if an entity will use moving animation when moving       |
| move_to_position    | float, float         |Moves an entity to the specified X and Y on the walkmesh      |
| move_to_entity      | ENTITY NAME          |Makes an entity move towards another entity                   |
| move_sync           | N/A                  |Wait to finish movement then continue script execution        |
| linear_to_position  | float, float, float, CONST, string |Move in a direct line to the coordinates specified (Used for ladders) and uses the animation specified in [string]. CONST determines the movement type|
| linear_sync         | N/A                  |Wait to finish linear movement then continue script execution  |
| jump_to_position    | float, float, float, float|Jumps to the XYZ position specified in the first 3 floats with a jump height specified in the last float|
| jump_sync           | N/A                  | Wait to finish jump then continue script execution            |
| offset_to_position  | float, float, float, CONST, float|Offsets a entity model from its collision frame with a XYZ location given in the first 3 floats, in a instruction declared in CONST and with a speed defined in the last float (Only applies if the offset instruction is SMOOTH)|
| offset_sync         | N/A |Wait to finish offset movement then continue script execution (Only applies if the offset instruction is SMOOTH)|
| turn_to_entity      | String, CONST, float | Turn towards the entity specified in string with an instruction specified in CONST and with a speed of float|
| turn_to_direction   | N/A                  | N/A                                                           |
| N/A                 | N/A                  | N/A                                                           |

This list is incomplete and will be updated daily as I document more commands.