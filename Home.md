# Creating a spline

1. Create a new node.
2. Add **spline** component to this node.
3. The spline curve is composed by cubic bezier curves, the cubic bezier curve is created by a start Spline Node and a end Spline Node. You can edit the spline curve by move the Spline Node position/direction gizmo, or edit the value in Spline Node inspector.

![image](https://user-images.githubusercontent.com/1862402/85942723-a9cb6e00-b95d-11ea-848f-a373c0e23b61.png)

![image](https://user-images.githubusercontent.com/1862402/85942900-011e0e00-b95f-11ea-9275-a48c20c2eb01.png)

4. Add a new Spline Node by click **AddSplineNodeAfterSelection** or **AddSplineNodeAtLast** button. 
5. Delete a Spline Node by ckick **DeleteSelectSplineNode** when select a Spline Node.


# The Spline Util Components

There are several components can help you build the curve content. The Spline Util Component will auto search the Spline Component or the Spline Node Component from self node to scene node. If find a Spline Component, the Spline Util Component works with the whole spline curve. If find a Spline Node Component, the Spline Util Component only works with the part of the Spline Curve starts from the Spline Node and end with the next Spline Node.

1. [Sower Component](https://github.com/2youyou2/spline-tool/wiki/Sower-Component)
2. [Mesh Tilling Component](https://github.com/2youyou2/spline-tool/wiki/Mesh-Tilling-Component)
3. [Scatter Component](https://github.com/2youyou2/spline-tool/wiki/Scatter-Component)
4. [Terrain Sculpt Component](https://github.com/2youyou2/spline-tool/wiki/Terrain-Sculpt-Component)




 