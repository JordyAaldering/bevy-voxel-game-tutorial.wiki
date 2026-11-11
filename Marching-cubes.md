A terrain of voxels is not very pretty.
We can smooth it out by changing the way we generate meshes.
One way to do this is with *marching cubes*.
Internally it follows a similar representation, we still have a 3D grid of voxels, but instead of making perfect cubes, the shape of the mesh is determined by the *density* of the voxel and its neighbours.

We don't want to apply this to everything; otherwise structures like houses would look very strange and wobbly.
Instead, we follow an approach similar to *7 Days to Die*: we only use marching cubes for terrain, and keep the original voxel representation for other objects.

Before we can implement the secondary mesh generation, we need to make some extensions to the internal representation.
A voxel is no longer just *on* or *off*, but has a *density* value.
The density determines how solid the voxel is, and is a float between 0 and 1.
As you might remember, we typically want to group data by type (*SoA* vs *AoS*); so we add a new array of floats to the `Chunk` class, which stores the density of each voxel.
For each voxel type, we then define with which method it should be rendered: either as a cube or with marching cubes.
