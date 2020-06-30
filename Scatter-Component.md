**Scatter Component** can scatter the objects to the Terrain or other objects by raycast tests.
![image](https://user-images.githubusercontent.com/1862402/85509193-1d9d0c00-b628-11ea-8f1b-c87344456a89.png)

- **CacheToMesh** - Whether generate the data to mesh. If so, the scatter will load the generated mesh directly.
- **CacheVirtualMesh** - The cache mesh. Every Scatter Item has its own mesh, Scatter will auto merge the meshes to a virtual mesh when store the mesh datas.
- **DataType** - The generated data type. 
  - **Mesh** - Auto merge the Scatter Item to a mesh and generate a ModelComponent.
  - **Instance** - Generate Scatter Items by clone instance.
- **GenerateCountPerFrame** - The Generate Count every frame.
- **ItemCount** - The total items count.
- **Items** - The Scatter Items.
  - **MaxCount** - The computed max count.
  - **Prefab** - The prefab to scatter.
  - **Volume** - Scatter will use **Volume** and **ItemCount** to calculate the **MaxCount**. The formula is like:
```js
let totalVolume = 0;
for (let i = 0; i < items.length; i++) {
  totalVolume += items[i].volume;
}
for (let i = 0; i < items.length; i++) {
  items[i].maxCount = items[i].volume / totalVolume * itemCount;
}
```
- **RaycastLayer** - Scatter will find the nodes with the same Layer of the specified node to do raycast tests.
- **RotationY** and **RotationRange** - The Scatter Item rotation value.
- **Scale** and **ScaleRange** - The Scatter Item scale value.
- **Type** - The scatter type.
  - **Area** - Scatter the items in the area surrounded by the spline curve.
  - **Line** - Scatter the items on both sides of the spline curve lines.
- **ScatterLineOffset** - The Scatter line start offset, only worked when **Type** is **Line**.
- **ScatterLineWidth** - The Scatter line width range, only worked when **Type** is **Line**.
- **Volumes** - The Scatter Volumes can let you specified how many count generated in an area. 
