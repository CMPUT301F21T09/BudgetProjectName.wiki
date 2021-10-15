Note:
The OOP Analysis was first done using Model-View-Controller architecture and was later modified to use Store. Store provides us with the same functionality as a Controller in that it can interact with models and views. An advantage of using Store is that we can have a collection of Models that can be easily queried by other classes.

In addition, the QueryService will allow classes to interact with one another whilst ensuring that actions are done only by a properly authenticated user. This eliminates the need for significant coupling between the classes.
