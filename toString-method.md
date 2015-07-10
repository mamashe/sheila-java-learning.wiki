My findings are:

1. The first out I had was "Entity@659e0bfd". I guess I had this out because instantiating an empty class which is the Entity class in the App class will eventually print the Entity class with it memory address.

2. Yes the output changed to the return value of the toString() method in the Entity class. the out put was "Yipee! I am an Entity Object".

3. I realise that when toString() method is called in a class which instantiated in the main method class, the value of the toString() is printed out. and that is exactly what happened with both Entity and Person class.