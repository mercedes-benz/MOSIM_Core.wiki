Defines a path for specific joint of an avatar.


```javascript
struct MJointPathConstraint {
    1: required MJointType JointType;
    2: required MPathConstraint PathConstraint;
}
```

**1 MJointType JointType**: Name of the designated joint of the avatar.

**2 [MPathConstraint](09-MPathConstraint) PathConstraint**: Defined path for the corresponding joint.


----


Examples for constraint values:
```javascript
new joint_path_constraint_1 = MJointPathConstraint(MJointType.RightWrist, path_constraint_1)
```


