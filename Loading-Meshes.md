# Loading Meshes
When loading a mesh the function will automatically derive the file type. However this means that the given filename should contain a correct and supported file extension.

Deleting a mesh is as simple as calling **sd_FreeMesh();**. This will deallocate all memory contained by the mesh as well as the mesh block it's self.



## Supported Formats
Stardust only supports a few formats currently

Formats
- Wavefront OBJ

To check whether a format is supported at runtime use the function
```C
STARDUST_FUNC int sd_isFormatSupported(const char* format);
```

This function takes in an extension (without the period) and will check whether it is supported or not. If a format is supported the function will return a 1, otherwise it will return a 0.



## Syntax
The function prototype for loading meshes look like this 
```C
STARUDST_FUNC StardustErrorCode sd_LoadMesh(const char* filename, StardustMeshFlags flags, StardustMesh** meshes, size_t* meshCount);
```
The function takes in:
- Filename to the object
- Flags for loading/post processing the object
- A pointer to a **StardustMesh*** for the mesh array
- A pointer to a **size_t** to hold the amount of loaded objects

The function returns a StardustErrorCode which will contain the result of the function call. If this error code is equal to **STARDUST_ERROR_SUCCESS** (which is defined as 0) then the load function executed succesfully.

For deleting meshes use
```C
STARDUST_FUNC void sd_FreeMesh(StardustMesh* mesh);
```
This function accepts a pointer to a mesh and then deallocates it. This function will not deallocate an arary of meshes as this is trusted upon the user. See the bellow example



## Example Progarm
An example program that loads a mesh, checks it's status and deletes it

```C
#include "stardust.h"

int main(int argc, char* argv[])
{
    StardustMesh* meshes = 0; //Mesh array
    size_t meshCount = 0; //Array size

    StardustMeshFlags flags = STARUDST_MESH_TRIANGULATE | STARDUST_MESH_SMOOTH_NORMALS;

    StardustErrorCode returnCode = sd_LoadMesh(
        "Path/To/Mesh/cube.obj",    //File path
        flags,                      // Flags
        &meshes,                    // Mesh array
        &meshCount                  // Array size
        );

    //Check error code
    if (returnCode != STARDUST_ERROR_SUCCESS)
    {
        //In the event of an error any loaded meshes get deleted so none of the data is usable.
        return 1; //Failed to load mesh
    }

    //Decant mesh data into program...

    //Clean up meshes
    for (size_t i = 0; i < meshCount; i++) 
        sd_FreeMesh(&meshes[i]); //Free any loaded meshes

    return 0;
}
```