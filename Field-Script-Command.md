# Field Script Commands

## Entity
All entity commands must be prefixed with the entity they are affecting followed by a colon. Example: self.cloud:set_position( 0.51, 0.25, 0.35 )

| Command Name      | Arguments/Returns    | Description                                             |
| ----------------- |:--------------------:| -------------------------------------------------------:|
| set_position      | float, float, float  | Sets the position of an entity                          |
| get_position      | float, float, float  | Returns 3 values internally (X, Y, Z)                   |
| set_rotation      | float                | Sets the rotation of an entity                          |
| get_rotation      | float                | Returns the rotation of an entity                       |
| set_solid_radius  | float                | Sets the collision radius of an entity (See CTRL+ALT+E) |
| get_solid_radius  | float                | Returns the value of the collision radius of an entity  |
| set_solid         | boolean              | If true then entity can collide with walkmesh/entities  |
| is_solid          | boolean              | Checks if an entity is solid or not                     |
| set_talk_radius   | float                | Sets the talk radius of an entiry (See CTRL+ALT+E)      |
| get_talk_radius   | boolean              | Returns the value of the talk radius of an entity       |
| set_talkable      | boolean              | If true then entity can talk with other entities        |
| is_talkable       | boolean              | Checks if an entity is talkable or not                  |
| N/A               | N/A                  | N/A                                                     |

This list is incomplete and will be updated daily as I document more commands.