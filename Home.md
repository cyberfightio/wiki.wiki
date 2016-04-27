# How to start play CyberFight ?
### Stage 1. Sign up
#### Image 1. Sign up
![](https://camo.githubusercontent.com/c78dee6352a2e341a40f25542bf167c6a0769420/687474703a2f2f733031392e726164696b616c2e72752f693632382f313630322f37352f3535366434623863653338342e706e67)
#### Image 2. User agreement
![](https://camo.githubusercontent.com/7ef537ead3bc6a8d725e839c5db4db429e711ecf/687474703a2f2f733031362e726164696b616c2e72752f693333342f313630322f61612f6538383039646237346134352e706e67)
#### Image 3. Personal info
![](https://camo.githubusercontent.com/9520f6ebd0fdc6b6be7cbd22e4135cb868835914/687474703a2f2f733031352e726164696b616c2e72752f693333312f313630322f37332f3964363934306561383639322e706e67)

To start the game, go to the website [CyberFight](https://cyberfight.io) and create an account. To create a<br />
new account, press **sign up**, image 1. This way you activate the registration.<br />
After that you will be offered to accept the user agreement – image 2. In case if<br />
you don’t accept it, your account will not be created. **Please note** that by clicking<br />
**accept** you agree to our terms and conditions! In the open item, enter the<br />
required personal information, image. 3. Go through an antibot test and complete<br />
the first stage by clicking **sign up**.<br />

### Stage 2. Getting ready to play

#### Image 4. Sign in

![](https://camo.githubusercontent.com/77ab2610e7682695576444e9b6ab668d32878422/687474703a2f2f733031352e726164696b616c2e72752f693333332f313630322f34382f3163653833346265323230612e706e67)

#### Image 5. Public information

![](https://camo.githubusercontent.com/1360f216db5773245f381f73acdee09afb41f16d/687474703a2f2f733030392e726164696b616c2e72752f693331302f313630322f32362f6234336331373563633534312e706e67)

#### Image 6. Starting the game

![](https://camo.githubusercontent.com/c57d52a29f8b6480ba3cf29c0d07b52773352ab3/687474703a2f2f693034322e726164696b616c2e72752f313630342f66642f6464303538623563373638632e706e67)

After creating your account, you are able to sign in - image 4. Pay attention to your<br />
public information - image 5. If you are in the top of the best players, all the<br />
players will have an access to your public information. To start the game choose<br />
“Fight with the bot” and press **Play** - image 6. Note that the fight with the bot<br />
can be **no longer than 20 minutes**. Wait a bit and you can get onto the next stage.<br />

### Stage 3. Game

#### Image 7. First factory

![](https://camo.githubusercontent.com/c650c598866852f5f78fe776cef2c05d5199950d/687474703a2f2f733031392e726164696b616c2e72752f693632322f313630342f32642f3965303133653864623331352e706e67)

#### Image 8. Second factory

![](https://camo.githubusercontent.com/aef5614cbb7fdd8dfe2bb545a8d1039669827364/687474703a2f2f733031392e726164696b616c2e72752f693632312f313630342f33612f3062633766376135313266382e706e67)

#### Image 9. Searching for the enemy

![](https://camo.githubusercontent.com/85d2f546d91b721fa1631d1918ab56bddb471042/687474703a2f2f733031372e726164696b616c2e72752f693431392f313630342f30382f3634343466393539333364622e706e67)

Before moving on to the fights with real opponents, familiarize with the<br />
Infrastructure of the game, learn the API and create several pieces of code. Without<br />
completing these actions you are unlikely to defeat your opponent. At first, we<br />
recommend you to train with the bot. This way you will sharpen your skills for real<br />
fights.<br />

To master the game and beat the bot, you must complete the following tasks:<br />

#### Task 1. Simple actions

On the square field you see one of the green cells labeled F – it’s your factory,<br />
image 7. The factory produces resources - bytes – image 8, marked with red. The<br />
key point of the victory is efficient production. To increase the production, you<br />
need to expand your factory constantly. When the first factory will have more than<br />
11 bytes, you can run the code below. To accomplish that, put the code in IDE area<br />
and press -perform - image 8, marked with green. The result is on image 8,<br />
marked with yellow.<br />

```javascript
CyberFight.API
    .move(<your cell>, 1, 11)
    .upgrade(1, "Factory");
```

When the second factory will have more than 6 bytes, you can do:<br />

```javascript
CyberFight.API
    .move(<your cell>, 2, 6)
    .move(1, 2, 6)
    .upgrade(2, "Factory");
```

When the third factory will have more than 4 bytes, you can do:<br />

```javascript
CyberFight.API
    .move(<your cell>, 3, 4)
    .move(1, 3, 4)
    .move(2, 3, 4)
    .upgrade(3, "Factory");
```

#### Task 2. Methods of production created with the help of intervalSet

This process of division is effective, but very inconvenient and time-consuming. It<br />
is much faster and simpler to design the method, which will run cycle operations<br />
each time interval. In our case, this is a method of the division of factories. Here is<br />
an example:<br />

```javascript
CyberFight.API
    .intervalSet("Generation", 3000)
    .snapshot(function(world) {
        this.define("world", world);
    })
   .loop(256, function(i) {
        var cluster = this.world[i];
        if (cluster.entityType > 1 && cluster.bytes > 11) {
            var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);
            this.move(cluster.entityid, target, 11).upgrade(target, "Factory");
        }
    });
```

#### Task 3. Original intelligence techniques

When the total amount of bytes will be more than 256, you will be able to explore<br />
the map using “move” method. To do this, you have to gather all the bytes in one<br />
cell:<br />

```javascript
CyberFight.API
    .snapshot(function(world) {
        this.define("world", world);
    })
    .loop(256, function(i) {
        var cluster = this.world[i];
        if (cluster.entityType > 1) {
            this.move(cluster.entityid, 1, cluster.bytes - 1);
        } else {
            this.move(cluster.entityid, 1, cluster.bytes);
        }
    });
```

And after, move a byte in each cell using the following code:<br />

```javascript
CyberFight.API
    .loop(256, function(i) {
        this.move(1, i, 1);   
    });
```

#### Task 4. Use of upgrade to increase the production

After using the code above, you will see the scene similar with that on image 9.<br />
Your enemy’s cell will be protected from the movement of one byte, since it<br />
produces bytes. The cell will be black and that its index you should indicate instead<br />
of “enemy’s cell”. For greater efficiency, cell 1 is converted into the gun and can<br />
cause some extra damage, but cannot create clusters. If you combine it with the<br />
detector in a careful way, you could make the difference between your enemy’s<br />
bytes and yours bigger, bringing yourself to the win.<br />

```javascript
CyberFight.API
    .snapshot(function(world) {
        this.define("world", world);
    })
    .upgrade(1, "Shooter")   
    .method(function() {
        this.invoke(1, ".shoot", [54, this.world[0].bytes - 1]);
    });
```

In case if you didn’t manage to destroy the enemy’s factory, gather all the bytes in<br />
the first cell again and make a shot.<br />

_**Congratulations! You have won your first match in CyberFight!!!**_