**IO Support Since:** 1.0  
**Render Support Since:** 2.1  
**Format:** ASCII

`.obj` files only store the information about a model's structure. Information about materials is stored by [`.mtl` files](https://github.com/FracturedRetina/J3DIO/wiki/File-Type:-.MTL) that accompany the `.obj`s.

###Structure###
Faces reference vertices, texture coordinates, and parameter space vertices by the order they were defined earlier in the file.

###Sample File###
```

```

###Keywords###
| Keyword |         Meaning         |      Arguments      |
|---------|-------------------------|---------------------|
| v       | Vertex definition       | `float float float` |
| vt      |                         | `float float float` |
| vp      |                         | `float float float` |
| mtllib  | Reference material file | path                |

###See Also###
 * [File Type Resources](https://github.com/FracturedRetina/J3DIO/wiki/File-Type-Resources#obj)