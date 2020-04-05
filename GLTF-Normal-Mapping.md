# Tutorial

i.e https://learnopengl.com/Advanced-Lighting/Normal-Mapping

***

## Sum up
### Aim 
Transform our system of interpolated normals from the surface to a **per-fragment normal**. Perturbing normal of a primitives will lead to a detailled object for a low cost computation. 

### How ?

We will use a Texture 2D for storing this information about **per-fragment normal**. From that we can get the normal to use based on the position of the fragment.


```glsl
// FRAGMENT SHADER
uniform sampler2D normalMap;  

void main()
{           
    // obtain normal from normal map in range [0,1]
    normal = texture(normalMap, fs_in.TexCoords).rgb;
    // transform normal vector to range [-1,1]
    normal = normalize(normal * 2.0 - 1.0);   
  
    [...]
    // proceed with lighting as normal
}  
```
> **NB:** The texture map is in the RGB space ([0;1]) and the normal is in a [-1;1] convention so there will be a transformation to get back in the Normal space. 
>  - `vec3 rgb_normal = normal * 0.5 + 0.5`
>  - `vec3 normal = normalize(rgb_normal * 2.0 - 1.0)`

*** 

> **/!\ OpenGL reads the coordinates of texture with an y coordinate reversed => The green color pointing downwards. That can be seen in the _Testing model_ [NormalTangentMirrorTest](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/NormalTangentMirrorTest/README.md).**

### Tangent space

The computation of the normal from the texture (per-fragment normal) is relative to the fact that the texture is facing Z axis (positive).
When the orientation change, the calculation of the light will fail. We need to use the Tangent space which replace the computation as if the surface was facing in the positive direction of the Z axis. 

For that we need to compute a new matrix called TBN (Tangent, Bitangent, normal) matrix. Tangent space is a local space for the primitive. 

We can compute Tangent and Bitangent from a calculation. In the GLTF specification, we can get the Tangent vector so we don't need to compute it (maybe? what do we do when there is no tangent ?)

# Material Normal texture 

**material.normalTexture**
A tangent space normal map. The texture contains RGB components in linear space. Each texel represents the XYZ components of a normal vector in tangent space. Red [0 to 255] maps to X [-1 to 1]. Green [0 to 255] maps to Y [-1 to 1]. Blue [128 to 255] maps to Z [1/255 to 1]. The normal vectors use OpenGL conventions where +X is right and +Y is up. +Z points toward the viewer. In GLSL, this vector would be unpacked like so: `float3 normalVector = tex2D(normalMap, texCoord) * 2 - 1`. 

_Client implementations should normalize the normal vectors before using them in lighting equations._

(i.e `vec3 normal = normalize(rgb_normal * 2.0 - 1.0)`)
Type: object
**Required: No**

# Primitives
## Retrieve Tangent information

Need to get the TANGENT attribute of the primitive.

```cpp
{
    "meshes": [
        {
            "primitives": [
                {
                    "attributes": {
                        "NORMAL": 23,
                        "POSITION": 22,
                        "TANGENT": 24,
                        "TEXCOORD_0": 25
                    },
                    "indices": 21,
                    "material": 3,
                    "mode": 4
                }
            ]
        }
    ]
}
```

--> Modify the VAO 

## `TANGENT` specification

i.e. https://github.com/KhronosGroup/glTF/blob/master/specification/2.0/README.md#tangent-space-definition

***

> VEC4 FLOAT
> XYZW vertex tangents where the w component is a sign value (-1 or +1) indicating handedness of the tangent basis


# Testing models

i.e https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/NormalTangentMirrorTest/README.md

***