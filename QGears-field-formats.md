Anatomy of a QGears field.

data\maps.xml

Contains a list of map elements which tell the engine where to find each field via the file_name attribute.

One of the xml files linked in maps.xml contains the following elements:

* **script** - points to the lua script for this field.
* **background2d** - tell the engine how to render the 2d background layers and animations
* **walkmesh** - the collision mesh
* **movement_rotation** - the angle the player moves when the up key is pressed
* **entity_script** - names a script in the lua file
* **entity_model** - names a script in the lua file that is linked to a model. Also contains the model file name and its initial position/rotation. These can also be set in script data (as the FF7 engine does it). For the player * entity_model this usually has position set to any entity_point so that if the field is loaded via the console the player starts in a sane location.
* **entity_trigger** - defines a line on the walk mesh, the script is called on collision with this and is usually used to to implement doors to other maps.
* **entity_point** - when the field is loaded the name of an entity_point can be passed, this sets the position of the player model. Usually script calls this via load_field_map_request( "ffvii_nrthmk", "Spawn_md1_2" ) for example.

TODO: Describe other data formats
