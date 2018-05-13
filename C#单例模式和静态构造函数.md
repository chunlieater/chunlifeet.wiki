单例模式可以用两种方法来做：
1 用构造函数赋值。2 用静态构造函数赋值。
构造函数都是私有，静态构造函数是公共，静态构造函数在程序中只执行一次，不能加修饰符，不能有参数。
* 1
* public static ClassA instance;
* pullic static ClassA Instance{
*     get{
*        if(instance ==null){
*           instance = new ClassA();
*        }
*        return instance;
*     }
* }
* private ClassA(){}

* 2
* public static ClassB instance;
* static ClassB{
*     instance = new ClassB();
* }
* private ClassB(){}



静态变量的初始化赋值顺序：

静态变量或静态函数被第一次调用时按照以下顺序赋值：1 开辟变量空间，赋默认值（int型为0，object型为null）。2 查看变量列表中是否有赋值，有的话将其赋值。3 运行静态构造函数。
除了第一次调用之外的任何一次调用，都不用再走这个流程，直接返回当前的值就行了，就算是在初始化调用中进行第二次调用也是如此：
例子： 

* public class Chunli{
*     public static string legs = Cammy.legs;
*     static Chunli(){
*        legs += "chunliLegs!"+2;
*    }
* }

* public class Cammy{
*     public static string legs = Chunli.legs;
*     static Cammy(){
*         legs += "Cammylegs!"+1;
*     }
* }

* console.writeline(Chunli.legs);
* console.writeline(Cammy.legs);

最后结果是  “Cammylegs1chunlilegs2”  "cammylegs1"

分析：根据静态变量初始化的顺序理清即可。首先调用了Chunli.legs，legs变量开始初始化，首先给它赋默认值string.empty，然后看变量列表赋值， = 右边是Cammy.legs，所以Cammy的legs变量开始初始化，同样首先给legs赋默认值string.empty，然后变量列表赋值为 = Chunli.legs，Chunli.legs已经赋值成string.empty了，属于第二次调用，所以直接返回当前值string.empty，Cammy.legs = string.empty，然后再执行cammy的静态构造函数，最后Cammy.legs = string.empty1，并返回给Chunli.legs，最后执行chunli的静态构造函数，最后Chunli.legs = Cammylegs1chunlilegs2。