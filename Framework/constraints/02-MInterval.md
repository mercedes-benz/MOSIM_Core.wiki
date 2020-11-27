MInterval defines min and max boundaries.


```javascript
struct MInterval {
    1: required double Min;
    2: required double Max;
}
```

**1 double Min:** Value for min boundary.

**2 double Max:** Value for max boundary.

Possible values: (-Infinity;Infinity)

---
Examples for constraint values:
```javascript
new interval_1 = MInterval(0.0, 0.0)
new interval_2 = MInterval(0.0, Infinity)
new interval_3 = MInterval(-Infinity, -4.0)
```