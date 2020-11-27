Describes a path to follow, consisting of polygon points.

```javascript
struct MPathConstraint {
    1: required List<MGeometryConstraint> PolygonPoints;
    2: optional double WeightingFactor;
}
```
**1 List<[MGeometryConstraint](06-MGeometryConstraint)> PolygonPoints:** A predefined path, consisting out of [MGeometryConstraints](06-MGeometryConstraint) contained in a list format.

**2 double WeighingFactor:** Linear factor with values of 0 to 1. 1 has to be at exact point, 0 functions as a hint.

----


Examples for constraint values:
```javascript
new path_constraint_1 = MPathConstraint(new List(geo_constr_1, geo_constr_2, geo_constr_3))
```




