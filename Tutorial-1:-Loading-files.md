Make sure that the file is of a type that is supported. More information on filetype support can be found [here][1].

In this tutorial "Ext" surrounded by underscores should be replaced with the extension of your file. For example, if you are using `.obj` files and the tutorial has the below code sample.
```java
_Ext_Model model;
```
Your code should be
```java
ObjModel model;
```
Furthermore, the file that you want to load will be referred to as `yourfile.ext`.


---

Loading files is fairly simple with J3DIO.
```java
_Ext_Model model = null;
try {
	model = new _Ext_Model(new File("yourfile.ext"));
} catch (IOException e) {
	e.printStackTrace();
}
```
That's it!

---

[<< Prev Tutorial][2] . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . [Next Tutorial >>][3]

 [1]: https://github.com/FracturedRetina/J3DIO/wiki/File-Type-Support
 [2]: #
 [3]: https://github.com/FracturedRetina/J3DIO/wiki/Tutorial-2:-Exporting-Files