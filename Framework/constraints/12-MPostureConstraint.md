Describes a predefined avatar posture.

```javascript
struct MPostureConstraint {
    1: required MAvatarPostureValues posture;
    2: optional List<MJointConstraint> JointConstraints;
}
```

**1 MAvatarPostureValues Posture:** Specific posture of an avatar.

**2 List<[MJointConstraints](10-MJointConstraint)> JointConstraints:** Required avatar joints for creating the posture. 
