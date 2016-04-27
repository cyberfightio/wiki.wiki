# Game infrastructure

## Server

![](https://camo.githubusercontent.com/ef97d9e4cd2d66268a04134a6a78a633134aaf41/687474703a2f2f733031392e726164696b616c2e72752f693631362f313630322f33372f3164663062333165633365642e706e67)

Two players compete by writing a code. The code is executed on the server in an internal object<br />
named **model**. Each player works with a model in a special object<br />
named **player**. This object can use the **API** to interact with the model. But if the<br />
code executed inside **player** will try to block the implementation process or there<br />
will be an exceptional situation, the copy of the object of **player** of<br />
corresponding player will be destroyed, that will lead to the loss. The use of<br />
recursion is not recommended, because if the number of calls is not limited, there<br />
will be a stack overflow which will lead to the destruction of the object **player**.<br />
To protect the interests of the players all the loops in the game are asynchronous,<br />
which does not allow blocking the execution process. With the same aim, each player can<br />
use 5 intervals (intervalSet) only.<br />