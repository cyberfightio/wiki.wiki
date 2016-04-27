# Object Tree

## General model

The game has an ObjectTree

![](https://camo.githubusercontent.com/0df04d31c1d8be483ca46490e3a5aef8e76e01e0/687474703a2f2f733031392e726164696b616c2e72752f693632382f313630342f30352f3864663031626434333965322e706e67)

Each game cell can contain an information object. All the objects form the Object Tree. The root node of the tree is a **cluster**. Its internal node is a **factory**. The **factory** is a parent of the following objects:

1. **Shooter**<br />
2. **Improver**<br />
3. **Detector**<br />
4. **Defender**<br />
5. **Disabler**<br />
6. **Generator**<br />

## Types of the information objects

### Cluster
* **Description**: A basic information object. It has no abilities. The cluster is formed when there is at least 1 byte of the player in the cell.

### Factory
* **Description**: An extractive information object.
* **Passive action**: _mine_
  * **effect**: produces one byte in 3 seconds.
* **Cost of creating**: 10 bytes.

### Shooter
* **Description**: An attacking information object, capable of inflicting increased damage.
* **Activities**: _to attack_
  * **recharge time**: 10 seconds;
  * **cost**: any cost;
  * **effect**: adds to outgoing bytes 20%. The ability has peculiarities:
    * In case of a miss all the launched bytes are lost;
    * Does not create a cluster when the number of bytes transmitted to the cell is greater than the number of the enemy’s bytes.
  * **method of application**: 
```javascript 
CyberFight.API.invoke(myPosition, ".shoot", [enemyPosition, count]);
```
* **Cost of creating**: 12 bytes.

### Improver
* **Description**: A support information object. It increases the damage done to the enemy or decreases the damage done to you.
* **Activities**:
  * _to increase_
    * **recharge time**: 10 seconds;
    * **cost**: 0 bytes;
    * **effect**: puts on the cell status ‘vulnerable’, which adds to the incoming bytes 20%. The effect can be applied to opponent's cell;
    * **method of application**:
```javascript
CyberFight.API.invoke(myPosition, ".increase", [enemyPosition]);
```

    * **duration of the effect** is 10 seconds.
  * _to defend_
    * **recharge time**: 10 seconds;
    * **cost**: 0 bytes;
    * **effect**: put on the cell status ‘protected’ , which take away from the incoming bytes of enemy 20%. The effect can be applied to your cell only;
    * **method of application**:
```javascript
CyberFight.API.invoke(myPosition, ".decrease", [anotherMyPosition]);
```

    * **duration of the effect** is 10 seconds.
* **Cost of creating**: 18 bytes.