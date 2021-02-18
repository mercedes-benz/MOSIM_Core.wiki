# Math

The following datatypes are representing mathematical structures used in linear algebra. 

## Vector

Representing an n-dimensional Vector. 

| MVector |
| ------ |
| +Values: list<double> |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| Values          |     yes    |             List of values                   |

## Vector3

Representing a three-dimensional vector in Cartesian space. 

| MVector3 |
| ------ |
| +X: double <br /> +Y: double <br /> +Z: double |

<ins> Detailed description of available parameters:

| Parameter Name | Required | Description                 |
|----------------|----------|-----------------------------|
| X              | x        | The Cartesian X coordinate (Right axis).  |
| Y              | x        | The Cartesian Y coordinate (Forward axis). |
| Z              | x        | The Cartesian Z coordinate (Up axis). |

## Vector 2

Representing a two-dimensional vector in Cartesian space. Usually considered to be in right and forward direction, but this is no necessary requirement. 

| MVector2 |
| ------ |
| +X: double <br /> +Y: double <br /> +Z: double |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                 |
|----------------|----------|-----------------------------|
| X              | x        | The Cartesian X coordinate (Right axis).  |
| Y              | x        | The Cartesian Y coordinate (Forward axis). |

## Quaternion

A data structure representing a Quaternion. It is used to describe rotational information in three-dimensional Cartesian space. 

| MQuaternion |
| ------ |
| +X: double <br /> +Y: double <br /> +Z: double <br /> +W: double |

<ins> Detailed description of available parameters:
| Parameter Name | Required | Description                        |
|----------------|----------|------------------------------------|
| X              | x        | The X component of the quaternion. |
| Y              | x        | The Y component of the quaternion. |
| Z              | x        | The Z component of the quaternion. |
| W              | x        | The W component of the quaternion. |

## Transform

The MTransform class is relevant for describing the absolute location and hierarchy of a specific object. The overall concept is strongly inspired by the Computer Graphics domain and is widely used in Gaming Engines such as Unity or Unreal. It is representing an affine transformation in cartesian space relative to a parent transform. 

| MTransform |
| ------ |
| +ID: string <br /> +Position: MVector3 <br /> +Rotation: MQuaternion <br /> +Parent: string |

<ins> Detailed description of available parameters:
| Parameter Name | Required | Description                                                                            |
|----------------|----------|----------------------------------------------------------------------------------------|
| ID             | x        | The id of the transform (linked to the MSceneObject)                                   |
| Position       | x        | The specified position (Cartesian) represented as MVector3 to simplify the usage.      |
| Rotation       | x        | The specified rotation (Quaternion), represented as MQuaternion to simplify the usage. |
| Parent         |          | The id of the parent transform/object.                                                 |

## Coordinate System Definition


| MCoordinateSystemType |
| ------ |
| +Global <br /> +Local |

<ins> Detailed description of available parameters/functions:
| Parameter Name | Required | Description                                             |
|----------------|----------|---------------------------------------------------------|
| Global          |         |                                |
| Local          |         |                                |


