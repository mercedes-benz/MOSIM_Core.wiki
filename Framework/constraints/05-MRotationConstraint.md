Rotation is defined along the coordinate system axes using right hand rule. Unit = [rad]. If not given intervals [-inf,inf] are assumed.

```javascript
struct MRotationConstraint {
    1: required MInterval3 Limits;
}
```
**1 [MInterval3](03-MInterval3) Limits:** Rotational limits along the coordinate system

---

Examples for constraint values:
```javascript
new rot_constr_1 = new MRotationConstraint(interval3_1)
```