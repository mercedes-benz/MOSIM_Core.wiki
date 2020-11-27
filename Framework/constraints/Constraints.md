# Constraint Interface Proposal for Thrift

```javascript
enum MTranslationConstraintType {
    BOX,
    ELLIPSOID
}

struct MInterval {
    1: required double Min;
    2: required double Max;
}

struct MInterval3 {
    1: required MInterval X;
    2: required MInterval Y;
    3: required MInterval Z;
}

struct MTranslationConstraint {
    1: required MTranslationConstraintType Type;
    2: required MInterval3 Limits; //Positive and negative extent of the box or ellipsoid along the coordinate axes. May take values of 0 to +-inf.
}

struct MRotationConstraint {
    2: required MInterval3 Limits;
}

struct MGeometryConstraint {
    1: required string ParentObjectID; //ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition. 
    2: optional MTransform ParentToConstraint; //Transformation from parent base coordinate system to constraint base coordinate system. This coordinate system represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed.
    3: optional MTranslationConstraint TranslationConstraint;
    4: optional MRotationConstraint RotationConstraint; //Rotation is defined along the coordinate system axes using right hand rule. Unit = [rad]. If not given intervals [-inf,inf] are assumed. 
    5: optional double WeightingFactor; //Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint. 
}

struct MVelocityConstraint {
    1: required string ParentObjectID; //ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition. 
    2: optional MTransform ParentToConstraint; //Transformation from parent base coordinate system to constraint base coordinate system. This coordinate system represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed.    
    3: optional MVector3 TranslationalVelocity; // Unit = [m/s]
    4: optional MVector3 RotationalVelocity; // Unit = [rad/s]
    5: optional double WeightingFactor;
}

struct MAccelerationConstraint {
    1: required string ParentObjectID; //ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition. 
    2: optional MTransform ParentToConstraint; //Transformation from parent base coordinate system to constraint base coordinate system. This coordinate system represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed.    
    3: optional MVector3 TranslationalAcceleration; // Unit = [m/s^2]
    4: optional MVector3 RotationalAcceleration; // Unit = [rad/s^2]
    5: optional double WeightingFactor;
}

struct MPathConstraint {
    1: required List<MGeometryConstraint> PolygonPoints;
    2: optional double WeightingFactor;
}

struct MJointConstraint {
    1: required MJointType JointType;
    2: optional MGeometryConstraint GeometryConstraint;
    3: optional MVelocityConstraint VelocityConstraint;
    4: optional MAccelerationConstraint AccelerationConstraint;
}

struct MJointPathConstraint {
    1: required MJointType JointType;
    2: required MPathConstraint PathConstraint;
}

struct MPostureConstraint {
    1: required MAvatarPostureValues posture;
    2: optional List<MJointConstraint> JointConstraints;
}

```
