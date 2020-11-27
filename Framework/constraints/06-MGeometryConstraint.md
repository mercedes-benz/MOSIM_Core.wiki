Defines a target area in relation to an object, which will be constrained.

![Bild1](uploads/bc0502991a2a8bd6ac82deab14a65536/Bild1.png)


```javascript
struct MGeometryConstraint {
    1: required string ParentObjectID; 
    2: optional MTransform ParentToConstraint; 
    3: optional MTranslationConstraint TranslationConstraint;
    4: optional MRotationConstraint RotationConstraint;  
    5: optional double WeightingFactor; 
}
```
**1 string ParentObjectID:** ID of an object in the scene graph. The object's base coordinate system serves as base for the constraint definition. 

**2 MTransform ParentToConstraint:** Transformation from parent base coordinate system to constraint base coordinate system (cs_C). This coordinate system (cs_C) represents the centroid of the TranslationConstraint or RotationConstraint. If not given -> identity matrix is assumed.

**3 [MTranslationConstraint](04-MTranslationConstraint) TranslationConstraint:**  TranslationConstraint with cs_C as base.

**4 [MRotationConstraint](05-MRotationConstraint) RotationConstraint:**  RotationConstraint with cs_C as base.

**5 double WeightingFactor:** Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint. 


---

Examples for constraint values:
```javascript
new geo_constr_1 = MGeometryConstraint("<ObjID>")
new geo_constr_2 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1)
new geo_constr_3 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1, TranslationConstraint=trl_constr_1)
new geo_constr_4 = MGeometryConstraint("<ObjID>", ParentToConstraint=trafo_1, RotationConstraint=interval3_2, WeightingFactor=0.9)
```



