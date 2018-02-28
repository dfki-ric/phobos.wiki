With the upcoming release of Phobos 1.0 (date of writing: 1.2.2018) this addon will include a graphical node editor for mars shaders based on the existing blender node editor. The feature list contains:
+ node based creation of vertex and fragment shaders
+ creation and use of custom nodes
+ Checking and fixing of false node connections (different data types between connected output and input sockets)
+ graph export to a shader graph file that can be imported by MARS
+ automatic shader entry for exported materials

# Create shader graph
![shader_graph](img/shader_graph.png)

Phobos shader graphs can be created just like any Cycles material. Open the node editor and select either the vertex or fragment shader graph type in the options bar. After creating a new graph object you can add and connect nodes with your familiar controls. Depending on whether you create a vertex or fragment shader you will have different types of nodes available. Most of the functionality though will be provided via the Custom Node where you can choose the desired function this node should represent.

It is important to note that some nodes, like the uniform or varying node offer to change the data type for a subset of its sockets. If you do so all connections from that sockets are deleted and you have to reconnect the sockets manually. The same is true for the Custom Node whenever you switch the function type.

# Validate and fix shader graph
In the node editors T-Bar you will find a new Panel labeled Phobos Tools containing two operators to validate and fix the currently active graph. The validation checks for mismatching data types between connected sockets and lists the found errors as warnings in the log.

The other operator tries to fix any found mismatches by trying to put a custom node in between the mismatching sockets to convert the given data type to the needed one. That is only possible if phobos is provided with a custom node with the function fromDataType_to_toDataType. If we have a mismatch from vec2 to vec3 for example the fixing only works when there is a function called vec2_to_vec3 that gets a vec2 to and writes to a vec3.

# Export shader graph
To export shaders from phobos they have to be attached to a exported material in your blender file. For that the *Export Shaders* option of the material has to be activated and the shader graph objects have to be assigned to the *Vertex Shader* or *Fragment Shader* custom property. Please note that due to a bug in the current release of blender 2.79 this fields get erased every time you load the blender file. If this bug is not fixed in the near future that mechanism might be revised and reverted to the old name string method for shader identification.

After that is done the exported materials definition will be expanded by a shader section defining type and location of the corresponding shader. To actually export the shader to file though you also have to activate the *Shader option* in the Models section of the phobos export settings.

![shader_graph](img/shader_export.png)
</br>(If Cycles is chosen as the renderer, this options can be found under the Custom Properties tab of the material)

# Create Custom Nodes
To create a Custom node you just have to add a *.yaml* file to the *shader_nodes* folder of your phobos installation. The content defines the configuration of the function the Custom Node will offer.
```yaml
name: envMap
source: envMap.c
type: BOTH
params:
  in:
    texCoord: {index: 0, type: vec2}
    envMapCol: {index: 1, type: sampler2D}
    RCol: {index: 2, type: sampler2D}
    GCol: {index: 3, type: sampler2D}
    BCol: {index: 4, type: sampler2D}
    ACol: {index: 5, type: sampler2D}
  out:
    color: {index: 6, type: vec4}
uniforms:
  vec4:
    - {name: envMapScale}
```

This definition contains more information than phobos would need to create the Custom Node since it will be the same file that MARS will parse to create the GLSL shader code. Most important for phobos are the following fields:

+ name: The name of the function
+ type: Has to be one of *BOTH*, *VERTEX* or *FRAGMENT*. This provides a distinction between functions for vertex and fragment shaders. BOTH makes the function available in vertex and fragment shaders, VERTEX only in vertex shaders and FRAGMENT only in fragment shaders.
+ params: Here you define the input and output sockets for the function. The index is important for mars to determine which parameter is at which position in the function call when exporting to GLSL.

The other fields are information for MARS on which varyings and uniforms that particular function needs to work correctly. The source field is optional and defines the name of the functions source file. If none is provided MARS will assume the name plus the *.c* suffix as file name.

Of course you have to provide the source file in the *shader_nodes* folder which defines a GLSL function named like the shader and accepting the here defined configuration of parameters.
