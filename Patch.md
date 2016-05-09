# version 0.5.1 alpha

## API

`move` method has been removed from `CyberFight.API`

## ObjectTree

A new information object added.

**Loader**

* **Description**: A transportation information object that moves bytes between clusters. Inherited from the factory.
* **Activities**: _to move_
  * **recharge time**: 5 seconds;
  * **cost**: 0 bytes;
  * **effect**: moves bytes from one cell into another. The ability has peculiarities:
    * If all the bytes from the cell are moved, the cell will be destroyed and become neutral with 0 bytes.
  * **method of application**: ```CyberFight.API.invoke(myPosition, ".move", [from, to, count]);```
* **Cost of creating**: 5 bytes.