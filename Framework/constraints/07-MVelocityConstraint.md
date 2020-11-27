Constraining the velocity of an object.

```javascript
struct MVelocityConstraint {
    1: required string ParentObjectID; 
    2: optional MTransform ParentToConstraint; 
    3: optional MVector3 TranslationalVelocity; 
    4: optional MVector3 RotationalVelocity; 
    5: optional double WeightingFactor;
}
```

**1 string ParentObjectID:** ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition. 

**2 MTransform ParentToConstraint:** Transformation from parent base coordinate system to constraint base coordinate system (cs_C). This coordinate system (cs_C) represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed.

**3 MVector3 TranslationVelocity:** Vector for translation constraint with cs_C as base. Unit = [m/s]

**4 MVector3 RotationVelocity:** Vector for rotation constraint with cs_C as base. Unit = [rad/s]

**5 double WeighingFactor:** Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint.

----


Examples for constraint values:
```javascript
new v_constr_1 = MVelocityConstraint("<ObjID>")
new v_constr_2 = MVelocityConstraint("<ObjID>", ParentToConstraint=trafo_1)
new v_constr_2 = MVelocityConstraint("<ObjID>", TranslationalVelocity=new MVector3(1.0, 3.0, 0.0))
new v_constr_2 = MVelocityConstraint("<ObjID>", TranslationalVelocity=new MVector3(1.0, 3.0, 0.0), RotationalVelocity = new MVector3(0.0, 0.0, 0.0))

```


