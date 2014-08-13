For most file types use the code below.
```java
Exportable model = null;

try {
	model.export("yourfile.ext");
} catch (IOException e) {
	e.printStackTrace();
}
```
When dealing with `.mtl` files however, there is another option. A single `.mtl` file can store multiple `MtlMaterial`s. To account for this, J3DIO allows you to export a `Collection` of `MtlMaterial`s to a single file.

```java
Collection<MtlMaterial> materials = new Collection<MtlMaterial>;

try {
	MtlMaterial.exportGroup("yourfile.mtl", materials);
} catch (FileNotFoundException e) {
	e.printStackTrace();
}
```

---

[<< Prev Tutorial][2] . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . [Next Tutorial >>][3]

 [1]: https://github.com/FracturedRetina/J3DIO/wiki/File-Type-Support
 [2]: https://github.com/FracturedRetina/J3DIO/wiki/Tutorial-1:-Loading-files
 [3]: #