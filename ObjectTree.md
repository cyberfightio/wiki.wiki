# Object Tree

## General model

The game has an ObjectTree

![](https://camo.githubusercontent.com/0df04d31c1d8be483ca46490e3a5aef8e76e01e0/687474703a2f2f733031392e726164696b616c2e72752f693632382f313630342f30352f3864663031626434333965322e706e67)

Each game cell can contain an information object. All the objects form the Object Tree. The root node of the tree is a **cluster**. Its internal node is a **factory**. The **factory** is a parent of the following objects:
1. **Shooter**
2. **Improver**
3. **Detector**
4. **Defender**
5. **Disabler**
6. **Generator**

