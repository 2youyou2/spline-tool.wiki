**Mesh Tilling Component** helps bend the mesh along the spline curve.

![image](https://user-images.githubusercontent.com/1862402/85944251-e734f900-b967-11ea-8339-f3ed7ddd9cdd.png)

- **AlignOffset** and **AlignType** - Aligns the vertices to the **AlignOffset**
  - **Bottom** type - Aligns the min pos to the **AlignOffset**
  - **Top** type - Aligns the max pos to the **AlignOffset**
- **HeightCurve** - The height(y axis) value curve.
- **HeightRange** - The height(y axis) value(0 - 1) range.
- **Material** - The Material used for the generated ModelComponent.
- **Mesh** - The Mesh used for the generated ModelComponent.
- **Mirror** - Creates the mirror vertices along the x axis.
- **Mode** - Tilling Mode.
  - Once - Only creates mesh once.
  - Repeat - Repeat the specified mesh along the spline curve.
  - Stretch - Stretch the mesh to the whole curve.
- **Offset** - The offset along the x axis.
- **offsetValueType** - **Absolue** or **Percent**
- **Rotation** - The vertices rotation value.
- **Scale** - The vertices scale value.
- **Translation** - The vertices position value.

