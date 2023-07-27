# Mesh Flags
When loading a mesh a series of StardustMeshFlags can be provided to customize the resultant mesh. These flags can be combined using the | operator.

## Flags
- ### STARUDST_MESH_IGNORE_NORMALS
    Providing this flag will forego loading normals from the file format. The returned meshes will not contain any normal data and will not have the **STARDUST_NORMAL_DATA** flag in their dataTypes attribute.
- ### STARDUST_MESH_GENERATE_NORMALS
    Providing this flag will generate normals for a mesh. The mesh normals will be recalculated regardless of whether they were loaded or not. These normals are face normals. Calling this post processing function will triangulate the mesh.
- ### STARDUST_MESH_HARDEN_NORMALS
    Providing this flag will perform the exact same function as **STARDUST_MESH_GENERATE_NORMALS**, it is only here to make some syntax look nicer.
- ### STARDUST_MESH_SMOOTH_NORMALS
    Providing this flag will smooth any normals, if there are no normals it will generate them. The function works by taking all vertices that are at a simillar point and averaging their normals. This may reduce vertex counts.
- ### STARDUST_MESH_IGNORE_TEXCOORDS
    Providing this flag will force the loader to ignore any texture coordinates provided by the file. The returned mesh will not contain any u, v or w attributes and will not contain the **STARDUST_TEXTURE_DATA** flag.
- ### STARDUST_MESH_TRIANGULATE
    Providing this flag will triangulate all loaded meshes. This is done using an Ear Clipping algorithm. This will increase the amount of indices in a mesh and make the vertexStride equal to 3. This function is safe to be called on a already triangulated mesh as it will skip over it rather than recalculating everything.
- ### STARDUST_MESH_USE_FIRST_MESH
    Most object files can carry multiple meshes, providing this flag will force the loader to only load a single mesh, that mesh being the first one it finds in the file. This is useful if you are only expecting a single mesh.
