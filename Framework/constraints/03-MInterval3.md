MInterval3 defines min and max boundaries in a three dimensional coordinate system.

```javascript
struct MInterval3 {
    1: required MInterval X;
    2: required MInterval Y;
    3: required MInterval Z;
}
```

**1 [MInterval](02-MInterval) X:** Interval in x-axis direction.  

**2 [MInterval](02-MInterval) Y:** Interval in y-axis direction.

**3 [MInterval](02-MInterval) Z:** Interval in z-axis direction.


---

Examples for constraint values:
```javascript
new interval3_1 = MInterval3(interval_1, interval_2, interval_3)
new interval3_2 = MInterval3(interval_1, interval_1, interval_1)
```