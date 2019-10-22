# Overview

Coin_Math provides various math functions useful to the library.

# API

### get_bearing()
    get_bearing(vector, reference=coin_enums.Axiz.Z)
Return the bearing from the reference axis to the vector in radians.

* `vector` - Vector to compute bearing in tuple form.
* `reference` - Reference vector from which bearing is computed in tuple form.

### get_rotation_angle()
    get_rotation_angle(from_vector, to_vector)
Get the angle between two vectors.  Returns the angle in radians

* `from_vector` - Vector at which rotation begins in tuple form.
* `to_vector` - Vector at which rotation end in tuple form.

### get_rotation_dir()
    get_rotation_dir(in_vector, out_vector=coin_enums.Axis.Z)
Get the direction of rotation rotating between `from_vector` and `to_vector`.

* `from_vector` - Vector at which rotation begins in tuple form.
* `to_vector` - Vector at which rotation end in tuple form.

Returns:

* -1 = Counterclockwise
* 1 = Clockwise
* 0 = Indeterminate / Error

### normalize_angle()
    normalize_angle(angle)
Normalizes the provided angle within [-pi, pi]

* `angle` - The angle to normalize, in radians.