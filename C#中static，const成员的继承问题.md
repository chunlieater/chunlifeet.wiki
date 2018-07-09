* const变量可以看成是特殊的static，用类名直接调用。
* static和const成员是不能继承的，但是子类可以调用父类的。
* 如果子类想增加和父类同名的static或者const成员，可以用new关键字。