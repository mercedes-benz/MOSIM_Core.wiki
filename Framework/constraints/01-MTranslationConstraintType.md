## MTranslationConstraintType

Enumerate type for choosing a translation constraint type. (see [MTranslationConstraint](04-MTranslationConstraint))

BOX: Box that is orientated along the xyz-axes.

![cube](uploads/81fdee845094a28cc670819f75d68376/cube.png)

ELLIPSOID: Ellipsoid that is orientated along the xyz-axes.

![ellipsoid02](uploads/b6d1364b9babb0c485af741ccea6cba5/ellipsoid02.gif)

```javascript
enum MTranslationConstraintType {
    BOX,
    ELLIPSOID
}