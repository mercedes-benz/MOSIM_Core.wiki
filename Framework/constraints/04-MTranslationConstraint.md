Positive and negative extent of the box or ellipsoid along the coordinate axes. 
Translation is defined along the coordinate system axes using right hand rule. Unit = [mm]. May take values of 0 to +-inf. 
If not given intervals [0,0] are assumed.

```javascript
struct MTranslationConstraint {
    1: required MTranslationConstraintType Type;
    2: required MInterval3 Limits; //
}
```

**1 [MTranslationConstraintType](01-MTranslationConstraintType) Type:** Geometric type of translation. (Box or Ellipsoid)

**2 [MInterval3](03-MInterval3) Limits:** Translation limits along the coordinate system.

---

Examples for constraint values:
```javascript
new trl_constr_1 = new MTranslationConstraint(MTranslationConstraintType.BOX, interval3_1)
```