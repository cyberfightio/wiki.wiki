# Game infrastructure

## Server

![](https://camo.githubusercontent.com/ef97d9e4cd2d66268a04134a6a78a633134aaf41/687474703a2f2f733031392e726164696b616c2e72752f693631362f313630322f33372f3164663062333165633365642e706e67)

Two players compete by writing a code. The code is executed on the server in an internal object<br />
named **model**. Each player works with a model in a special object named **player**. This object<br />
can use the **API** to interact with the model. But if the code executed inside **player** will try<br />
to block the execution process or there will be an exceptional situation, the copy of the object<br />
of **player** of corresponding player will be destroyed, that will lead to the loss. The use of<br />
recursion is not recommended, because if the number of calls is not limited, there will be a stack<br />
overflow which will lead to the destruction of the object **player**. To protect the interests of the<br />
players all the loops in the game are asynchronous, which does not allow blocking the execution<br />
process. With the same aim, each player can use 5 intervals (intervalSet) only.<br />

To get on the client the results of the activities on the server, use the object **outcome** (ref. [API](https://github.com/cyberfightio/wiki/wiki/API)).<br />
There you can create arbitrary fields where the information can be placed.<br />

## API

The game API is a mechanism using which you can manipulate the game model. There are two<br />
cyberfight namespaces in the game. The **API** namespace is designed for standard functions,<br />
and the **Community** namespace is a shared namespace for all users, which can be expanded by<br />
them. The methods designed to use the chaining technology – a call chain. Each method returns a<br />
reference to the context (CyberFight.API), so after that you can state a new method. It doesn’t<br />
matter whether the methods in the call chain are synchronous or asynchronous, in any case they<br />
will be executed in sequence, according to the order indicated in the code. Also, a call chain<br />
can be organized in each element of the chain.<br />

## Storage

A 5-Mbyte storage is provided for players on the server. Use these Mbytes in a careful way and<br />
think in advance which objects to place on the server. To work with the storage the following<br />
[API](https://github.com/cyberfightio/wiki/wiki/API) methods are used:
* `storageSet`;
* `storageGet`;

## Bytes

Byte is the main mining game resource. By means of this resource you can:
* Create an information object;
* Use some active abilities of the information object;
* Attack the enemy.

In the game the opponents’ bytes are opposite, so if some of them fall in the opponent’s<br />
cluster, it destroys the corresponding number of his/her bytes. If you transfer a greater<br />
number of bytes than there were in the opponent&#39;s cluster, the information object in<br />
this cluster will be destroyed and only difference between bytes will remain in the cell.<br />
If for some reason there are no bytes in your cell, your information object will be destroyed.<br />

Using special filters set by statuses, the number of incoming and outgoing bytes<br />
can be changed.<br />

## Statuses

There are effects in the game that add functionality to the information object. They
are acquired when the object is created or by using the methods of information
objects and can be both positive and negative.