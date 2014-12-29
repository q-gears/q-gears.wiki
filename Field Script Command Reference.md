# Field Script Commands

## Entity
All entity commands must be prefixed with the entity they are affecting followed by a colon. Example: self.cloud:set_position( 0.51, 0.25, 0.35 )

| Command Name       | Arguments/Returns    | Description                                               |
| ------------------ |:--------------------:| --------------------------------------------------------------:|
| set_position       | float, float, float  | Sets the position of an entity                                 |
| get_position       | float, float, float  | Returns 3 values internally (X, Y, Z)                          |
| set_rotation       | float                | Sets the rotation of an entity                                 |
| get_rotation       | float                | Returns the rotation of an entity                              |
| set_solid_radius   | float                | Sets the collision radius of an entity (See CTRL+ALT+E)        |
| get_solid_radius   | float                | Returns the value of the collision radius of an entity         |
| set_solid          | boolean              | If true then entity can collide with walkmesh/entities         |
| is_solid           | boolean              | Checks if an entity is solid or not                            |
| set_talk_radius    | float                | Sets the talk radius of an entiry (See CTRL+ALT+E)             |
| get_talk_radius    | boolean              | Returns the value of the talk radius of an entity              |
| set_talkable       | boolean              | If true then entity can talk with other entities               |
| is_talkable        | boolean              | Checks if an entity is talkable or not                         |
| set_visible        | boolean              | If true then an entity's model is rendered                     |
| is_visible         | boolean              | Checks if an entity is visible or not                          |
| set_move_auto_speed| float                | Sets the speed of an entity when move_to_position is used      |
| get_move_auto_speed| float                | Returns the value of the automatic move speed of an entity     |
| move_to_position   | float, float         | Moves an entity to the specified X and Y on the walkmesh       |
| move_to_entity     | ENTITY NAME          | Makes an entity move towards another entity                    |
| move_sync          | N/A                  | Wait to finish movement then continue script execution         |
| linear_to_position | float, float, float, CONST, string |Move linear with the animation stated in [string] |
| linear_sync        | N/A                  | Wait to finish linear movement then continue script execution  |
| N/A                | N/A                  | N/A                                                            |
| N/A                | N/A                  | N/A                                                            |
| N/A                | N/A                  | N/A                                                            |
| N/A                | N/A                  | N/A                                                            |

This list is incomplete and will be updated daily as I document more commands.