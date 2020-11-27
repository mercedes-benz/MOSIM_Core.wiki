Defines a joint of an avatar, which then will be affected by different constraint types.

```javascript
struct MJointConstraint {
    1: required MJointType JointType;
    2: optional MGeometryConstraint GeometryConstraint;
    3: optional MVelocityConstraint VelocityConstraint;
    4: optional MAccelerationConstraint AccelerationConstraint;
}
```

**1 MJointType JointType**: Name of the designated joint of the avatar.

**2 [MGeometryConstraint](06-MGeometryConstraint) GeometryConstraint**: 

**3 [MVelocityConstraint](07-VelocityConstraint) VelocityConstraint**: 

**4 [MAccelerationConstraint](08-AccelerationConstraint) AccelerationConstraint**: 


----


Examples for constraint values:
```javascript
new joint_constraint_1 = MJointConstraint(MJointType.RightWrist, GeometryConstraint=geo_constr_2)
new joint_constraint_2 = MJointConstraint(MJointType.RightWrist, GeometryConstraint=geo_constr_2, VelocityConstraint=v_constr_1)

```


