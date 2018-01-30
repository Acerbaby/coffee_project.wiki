#引用类型
*引用类型的值（对象）是引用类型的一个实例。在ECMAScript中，**引用类型是一种数据结构**，用于将数据和功能组织到一起。引用类型有时候也被称为对象定义，因为他们描述的是一类对象所具有的属性和方法。*
*如前所示，**对象是某个特定引用类型的实例，新对象是使用new操作符后跟一个构造函数来创建的。**构造函数本身就是一个函数，只不过该函数是用于创建新对象的目的而定义的。*

```var person = new Object();```

**这行代码创建了Object引用类型的一个新实例，然后把该实例保存在了变量person中。使用的构造函数是Object,它只为新对象定义了默认的属性和方法。**
###Object类型
***Object是ECMAScript中使用最多的一个类型***
创建Object实例的方式有两种。
>- 第一种是使用new操作符后跟Object构造函数，如下所示：
```
var person = new Object();
person.name = "Nicholas";
person.age = 29;
```
>- 第二种方式是使用**对象字面量**表示法。对象字面量是对象定义的一种简写形式，目的在于简化创建包含大量属性的对象的过程。下面这个例子就使用了对象字面量语法定义了与前面那个例子中相同的person对象：
```
>var person = {
>name : "Nicholas",
> age : 29
>}
```
>在使用对象字面量语法的时候，**属性名也可以使用字符串**，如下面这个例子所示：
```
>var person = {
>"name" : "Nicholas",
>"age" : 29,
>5 : true
>}
```

>这个例子会创建一个对象，包含三个属性：name、age和5。但这里的**数值属性名会自动转换为字符串。**
###Array类型
**除了Object之外，Array类型恐怕是ECMAScript中最常用的类型了**。
创建数组的基本方式有两种。
>- 第一种是使用Array构造函数，如下面的代码所示。

>```var colors = new Array();```

>**如果预先知道数组要保存的项目数量，也可以给构造函数传递该数量，而该数量会自动变成length属性的值**。例如：

>```var colors = new Array(20);```

>**也可以向Array构造函数传递数组中应该包含的项。**例如：

>```var colors = new Array("red","blue","green");```

>*另外，在使用Array构造函数时也可以省略new操作符，结果是相同的。*
>- 创建数组的第二种基本方式是使用数组字面量表示法。数组字面量由一对包含数组项的方括号表示，多个数组项之间以逗号隔开。如下所示:

>```var colors = ["red","blue","green"];```//创建一个包含3个字符串的数组

>```var name = [];```//创建一个空数组

>```var values = [1,2,];```//不要这样，会创建一个包含2或者3项的数组

>```var options = [,,,,,];```//不要这样，会创建一个包含5或者5项的数组
####1.检测数组
>对于一个网页，或者一个全局作用域而言，使用instanceof操作符就能得到满意的结果（**instanceof用来在运行时指出对象是否是特定类的一个实例，通过返回布尔值来判断**）：
```
>if(value instanceof Array){
>//对数组执行某些操作
>}
```
>为了解决不同全局作用域的问题，新增了Array.isArray()方法。这个方法的目的是最终确定某个值到底是不是数组，而不管它是在哪个全局执行环境中创建的。这个方法的用法如下：
```
>if(Array.isArray(value))
>//对数组执行某些操作
>}
```
####2.转换方法
@[tolocalString(),toString(),valueOf()]
>- 调用数组的toString()方法会返回数组中的每个值的字符串形式拼接而成的一个以逗号分隔开的字符串。
>- 调用valueOf()返回的还是数组。
>- 为了创建字符串会调用数组的每一项的toString()方法。
例子如下：

>```var colors = ["red","blue","green"];```// 创建一个包含3个字符串的数组

>```alert(colors.toString());```// red,blue,green

>```alert(colors.valueOf());```// red,blue,green

>```alert(colors);```// red,blue,green

在这里，我们首先显示调用了toString()方法，以便返回数组的字符串表示，每个值的字符串表示拼接成了一个字符串，中间以逗号隔开。接着调用valueOf()方法，而最后一行代码直接将数组传递给了alert()。由于alert()要收集字符串参数，所以它会在后台调用toString()方法，由此会得到与直接调用toString()方法相同的结果。

```
var person1 = 
toLocaleString : function(){
 return "Nikolaos";
 },
 toString : function(){
 return "Nicholas";
}
};
var person2 = {
toLocaleString ：function(){
return "Grigorios";
},
toString : function(){
return "Greg";
}
};
var people = [person1,person2];
alert(people);//Nicholas,Greg
alert(people.toString());//Nicholas,Greg
alert(people.toLocaleString());//Nikolaos,Grigorios
```
####3.栈方法
具体来说，数组可以表现的像栈一样，后者是一种可以限制插入和删除项的数据结构。栈是一种先进后出的数据结构，也就是最新添加的项最早被移除。

**而栈中项的插入（叫做推入）和移除（叫做弹出），只发生在一个位置——栈的顶部。有push()和pop()两种方法。**
>- push()方法可以接收任意数量的参数，把他们逐个加到数组末尾，并返回修改后数组的长度
>- pop()方法则从数组末尾移除最后一项，减少数组的length值，然后返回移除的项。

```
var colors = new Array()//创建一个数组

var count = colors.push("red","green");//推入两项
alert(count);//2

count = colors.push("black");//推入一项
alert(count);//3

var item = colors.pop();//取得最后一项
alert(item);//"black"
alert(colors.length);//2
```
####4.队列方法
栈数据结构的访问规则是LIFO(后进先出),而队列数据结构的访问规则是FIFO(先进先出)。队列在列表的末尾添加项，从列表的前端移除项。
>- shift()将数组长度减一，能够移除数组的第一项并返回该项。
>- unshift()用途刚好相反，它能在数组的前端添加任意个项并返回数组的长度。

```
var colors = new Array();//创建一个数组
var count = colors.push("red","green");//推入两项
alert(count);//2

count = colors.push("black");//推入另一项
alert(count);//3

var item = colors.shift();//取得第一项
alert(item);//"red"
alert(colors.length);//2 
```
####5.重排序方法
数组中已经存在两个可以直接用来重排序的方法：reverse()和sort()。
>reverse()方法会反转数组项的顺序。

```
var values = [1,2,3,4,5];
values.reverse();
alert(values);//5,4,3,2,1这种方法不够灵活
```

在默认情况下，sort()方法按升序排列数组项—即最小的值位于最前面，最大的值排在最后面，为了实现排序，sort()方法会调用每个数组项的toString()转型方法，然后比较得到的字符串，以确定如何排序。
>即使数组中的每一项都是数值，sort()方法比较的也是字符串。

```
var values = [0,1,5,10,15]
values.sort();
alert(values);//0,1,10,15,5
```



**sort()方法可以接收一个比较函数作为参数，以便我们制定哪个值位于哪个值前面。**
比较函数接收两个如果第一个参数应该位于第二个参数之前返回一个负数，如果两个参数相等则返回0，如果第一个参数应该位于第二个参数后则返回一个正数。
```
function compare(value1,value2){
   if(value1 < value2){
      return -1;
}else if(value1 > value2){
      return 1; 
}else{
      return 0;
}
}
```

这个比较函数可以适用于大多数数据类型，只要将其作为参数传递给sort()方法即可，如下面例子所示。

```
var values = [0,1,5,10,15];
values.sort(compare);
alert(values);//0,1,5,10,15

```
**在将比较函数传递到sort()方法之后，数值仍然保持了正确的升序。当然，也可以通过比较函数产生降序排序的结果，只要交换比较函数的返回值即可。 **
```
function compare(value1,value2){
   if(value1 < value2){
        return -1;
}else if(value1 > value2){
        return 1; 
}else{
        return 0;
}
}
var values = [0,1,5,10,15];
values.sort(compare);
alert(values);//15,10,5,1,0
```
##7.11
##原生的js基础知识（如何绑定自定义事件）
绑定事件常用的方法：*1、点击事件onclick、鼠标事件移入onmouseover、鼠标事件移出onmouseout；2、on(‘事件名称’，回调函数)；3、addEventListener*
####1、点击事件onclick
```
1.<button id='oBtn' onclick="alert(hahaha)">click</button>
2.<button onclick="la()">click</button>
  <script>
   function la(){
    alert("lalala");
  }
  </script>

```

```
var btn = document.getElementById('oBtn');

btn.onclick = function(){
   alert('xixi');
}
```
####鼠标件移入onmouseover
鼠标经过事件（onmouseover）鼠标经过事件，当鼠标移到一个对象上时，该对象就触发onmouseover事件，并执行onmouseover事件调用的程序。

现实鼠标经过"确定"按钮时，触发onmouseover事件，调用函数info()，弹出消息框，代码如下:![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/143211_d2c2c53e_1350194.png "onmouseover")
运行结果：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/143411_84f4732b_1350194.png "结果")

也可以参考下面这个链接:[点击查看onmouseover实现的图片放大缩小效果](http://www.w3school.com.cn/tiy/t.asp?f=html5_ev_onmouseover)
####鼠标移除事件onmouseout

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/144925_f933a134_1350194.png "在这里输入图片标题")
####2、on绑定事件

![on绑定事件的规则原理](https://git.oschina.net/uploads/images/2017/0711/152503_d840e6fa_1350194.png "在这里输入图片标题")

####3、addEventListener（）方法

>#####定义：addEventListener() 方法用于向指定元素添加事件句柄。
>#####语法：element.addEventListener(event, function, useCapture)
>#####参数值：
![addEventListener参数值](https://git.oschina.net/uploads/images/2017/0711/154740_4c412863_1350194.png "在这里输入图片标题")

![addEventListener](https://git.oschina.net/uploads/images/2017/0711/153253_acdaa27e_1350194.png "在这里输入图片标题")
####总结
![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/170159_4318e791_1350194.png "在这里输入图片标题")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/170242_5a6d9739_1350194.png "在这里输入图片标题")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/170335_e2f16450_1350194.png "在这里输入图片标题")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/170429_c20393f2_1350194.png "在这里输入图片标题")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/170515_2166316c_1350194.png "在这里输入图片标题")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/170610_10e939a9_1350194.png "在这里输入图片标题")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0711/170623_3d8db82f_1350194.png "在这里输入图片标题")

###7.12
###arguments、this指针、call和apply、bind语法
####1、arguments
>- arguments是函数中被注入的一个参数，存储该函数在运行时接收到的参数
>- 可以使用索引的方式读取每一个参数值
>- arguments每个参数都可以修改
>- arguments拥有callee属性和length属性。**（callee属性指向函数自身。而length属性获取参数个数）**
>- 当arguments指向索引的值被修改后，函数对应的形参值也将会发生修改。
```
function fn(a,b,c){
    console.log(arguments.callee);
    arguments[0]="1234";
    console.log(a);
}
fn(1);//1234
fn(2,null,3);//1234
fn({a:123},'b');//1234
fn('a','b','c');//1234
```
![输入图片说明](https://git.oschina.net/uploads/images/2017/0713/093015_d836fb74_1350194.png "在这里输入图片标题")

####2、this指针

>- 函数的调用者是谁，那么this指针指向谁
>- 如果没有声明函数的调用者，那么this指针指向window对象。
>- 实例化出来的对象，内部的this指针指向实例化对象

*例子1*

```
    var obj = {
      length : 10,
      method : function(){
         function temp(){
           console.log(this);
           console.log(this.length);
         }
         temp();
         //console.log(this.length);
      }
      }
    obj.method();
```
代码运行之后的结果如下：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0713/093123_5ef69c99_1350194.png "在这里输入图片标题")

*例子2*
```
    var a = function(){
        this.num = 100;
    } 
    var na = new a();
    console.log(na.num);

```

代码运行后的结果如下：

![吗 ](https://git.oschina.net/uploads/images/2017/0712/144249_3a1f63c1_1350194.png "在这里输入图片标题")

####3、call和apply
>- 是调用函数的一种方法
>- call给被调函数传递参数时，从第二个参数算起使用逗号分隔
>- apply给别调用函数传递参数时，从第二个参数算起，但是第二个参数需要是个数组，把所有参数放到该数组中传递。

```
    function sum(a,b){
      return a+b;
    }
    //console.log(sum(10,20));
    sum(10,20);
    //var result = sum.call(null,10,20);
    var result = sum.apply(null,[10,20]);
    console.log(result);
```

代码运行的结果如下：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0712/145126_7013bd77_1350194.png "在这里输入图片标题")

>- *当call和apply的第一个参数是null时，sum函数内部的this指针都指向window对象*
>- *当call和apply的第一个参数是一个对象A时，那么sum函数内部的this指针指向的是该参数对象A*
>- *同样的参数条件下，call和apply仅仅修改函数内部的this指针，如果运算过程中不读取this上的属性时，这两种调用方法不会影响最终结果*

```
    sum(10,20);
    var result = sum.call(null,10,20);
    var result = sum.apply(null,[10,20]);
    var obj = {
       username：‘abcde’
    };
    var result = sum.call(obj,10,20);
```
结果：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0712/154618_f67b74fc_1350194.png "在这里输入图片标题")

####4、bind语法
>bind语法即是指将函数的this指针指向一个固定对象，即使使用call和apply修改this指针也是无法修改的

>**bind最简单的用法是创建一个函数，使这个函数不论怎么调用都有同样的this值。常见的错误就像上面的例子一样，将方法从对象中拿出来，然后调用，并且希望this指向原来的对象。一般不做处理，一般会丢失原来的对象。使用bind()方法能够很漂亮的解决这个问题。**

>- bind就是在改变指针之后不执行函数

>- call和apply执行函数

**例子1**

```
    function sum(a,b){
       console.log(this);
       var result = a+b;
       console.log(a+b);
    }
    var obj = {
       username:'abcde'
    }
    var nsum = sum.bind(window);
    nsum.apply(obj,[10,20]);
```
代码结果：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0712/173356_870149b9_1350194.png "在这里输入图片标题")

**例子2**
```
this.num = 9; 
var mymodule = {
  num: 81,
  getNum: function() { return this.num; }
};

mymodule.getNum(); // 81

var getNum = mymodule.getNum;
getNum(); // 9, 因为在这个例子中，"this"指向全局对象

// 创建一个'this'绑定到mymodule的函数
var boundGetNum = getNum.bind(mymodule);
boundGetNum(); // 81
```
# 7.13  JS继承的实现方法

标签（空格分隔）： JS继承的实现方法

---

JS作为面向对象的弱类型语言，继承也是其非常强大的特性之一。

##js继承的实现方式

**js继承的实现方式有6种**
>1.原型链继承
>2.构造继承
>3.实例继承
>4.拷贝继承
>5.组合继承
>6.寄生组合继承

既然要实现继承，那么首先我们得有一个父类。代码如下：


```
    //定义一个动物类
    function Animal(name){
        //属性
        this.name = name || 'Animal';
        //实例方法
        this.sleep = function(){
            console.log(this.name + '正在睡觉');
        }
    }
    //原型方法
    Animal.prototype.eat = function(food){
        console.log(this.name + '正在吃:' +food);
    }
```

###1、原型链继承
**核心：将父类的实例作为子类的原型**

```
    function Cat(){
    }
    Cat.prototype = new Animal();
    Cat.prototype.name = 'cat';

    //Test Code
    var cat = new Cat();
    console.log(cat.name); //cat
    console.log(cat.eat('fish')); //cat正在吃:fish
    console.log(cat.sleep());  //cat正在睡觉
    console.log(cat instanceof Animal); //true
    console.log(cat instanceof Cat); //true
```
>**特点：**

>1.非常纯粹的继承关系，实例是子类的实例，也是父类的实例

>2.父类新增的原型方法/原型属性，子类都能访问到

>3.简单，易于实现

>**缺点：**

>1.要想为子类新增属性和方法，必须要在new Animal（）这样的语句之后执行，不能放到构造器中

>2.无法实现多继承

>3.来自原型对象的引用属性是所有实例共享的

>4.创建子类实例时，无法向父类构造函数传参

###需要注意的两点：

>####1.别忘记默认的原型：
>所有引用类型默认都继承了Object,而这个继承也是通过原型链实现的
>所有的函数的默认原型都是Object的实例，因此默认的原型都会包含一个内部指针，指向Object.prototype。这也正是所有的自定义类型都会继承toString(),valueOf()等默认方法的根本原因。
>####2.确定原型和实例的关系
>可以通过**两种**方式来确定原型和实例之间的关系。

> - 使用instanceof操作符
>只要用这个操作符来测试实例与原型链中出现过的构造函数，结果就会返回true.**(格式：alert(instance instanceof Object);//true)**

> **instanceof 用于判断一个变量是否某个对象的实例**
> - 使用isPrototypeOf()方法
>同样，只要是原型链中出现过的原型，都可以说是该原型链所派生的实例的原型，因此isPrototypeOf()方法也会返回true.**(格式：alert(Object.prototype.isPrototypeOf(instance));//true)**

>####3.谨慎地定义方法
>子类型有时候需要覆盖超类型中的某个方法，或者需要添加超类型中不存在的某个方法。但不管怎么样，给原型添加方法的代码一定要放在替换原型的语句之后。例子如下：

```
 function SuperType(){
        this.property = true;
    }

 SuperType.prototype.getSuperValue = function(){
        return this.property;
    };

 function SubType(){
        this.subproperty = false;
    }

 //继承了SuperType
 SubType.prototype = new SuperType();

 //添加新方法
 SubType.prototype.getSubValue = function(){
        return this.subproperty;
    };

 //重写超类型中的方法

 SubType.prototype.getSuperValue = function(){
        return false;
    };

 var instance = new SubType();
 alert(instance.getSuperValue());
```

>**不能使用字面量创建原型方法，因为这样就会重写原型链**。例子如下：

```
 function SuperType(){
        this.property = true;
    }

    SuperType.prototype.getSuperValue = function(){
        return this.property;
    };
    function SubType(){
        this.subproperty = false;
    }
    //继承了SuperType
    SubType.prototype = new SuperType();

    //使用字面量添加新方法,会导致上一行代码无效

    SubType.prototype = {
        getSubValue : function(){
            return this.subproperty;
        },
        someOtherMethod : function(){
            return false;
        }

    };

    var instance  = new SubType();
    alert(instance.getSuperValue());//error;
```

###2、构造函数
**核心：使用父类的构造函数来增强子类的实例，等于是复制父类的实例属性给子类（没用到原型）**

```    
    function Cat(){
        Animal.call(this);//继承了Animal
        this.name = name || 'Tom';
    }
    //Test Code
    var cat = new Cat();
    console.log(cat.name);
    console.log(cat.sleep());
    console.log(cat instanceof Animal);
    console.log(cat instanceof Cat);
```
>**特点：**

>1.解决了1中，子类实例共享父类引用属性的实例

>2.创建子类实例时，可以向父类传递参数

>3.可以实现多继承（call多个父类对象）

举例：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0713/112347_2b1bb137_1350194.png "在这里输入图片标题")

apply举例：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0713/112640_7e5be333_1350194.png "在这里输入图片标题")

倒数第二句：通过apply方法，改变了Parent的指向，此时Parent的新指向为Child的实例，并且调用child的getName()方法。

去掉最后一句，Parent.apply(child,[child.getName()]);调用的顺序为：Child（‘张’）、getName（）、Parent（‘张’）,由于没人任何console.log，所以不会打印任何信息、

**apply实现原理:改变函数内部的函数上下文this,使它指向传入函数的具体对象**


>**缺点：**

>1.实例并不是父类的实例，只是子类的实例

>2.只能继承父类的实例属性和方法，不能继承原型属性方法

>3.无法实现函数复用，每个子类都有父类实例函数的副本，影响性能

**注意:**

>**传递参数**：

>相对于原型链而言，借用构造函数有一个很大的优势，即可以在子类型构造函数中向超类型构造函数传递参数
例子：

```
    function SuperType(name){
        this.name = name;
    }

    function SubType(){
        //继承了SuperType,同时还传递了参数
        SuperType.call(this,"Nicholas");

        //实例属性
        this.age = 29;
    }
    var instance = new SubType();
    alert(instance.name);//"Nicholas"
    alert(instance.age);//29
```


###3.实例继承
**核心**：为父类实例添加新特性，作为子类实例返回。
```
    function Cat(name){
        var instance = new Animal();
        instance.name = name || 'Tom';
        return instance;
    }

    //Test Code
    var cat = new Cat();
    console.log(cat.name);
    console.log(cat.sleep());
    console.log(cat instanceof Animal);//true
    console.log(cat instanceof Cat);//false
```

>**特点：**


 >1. 不限制调用方式，不管是new 子类（）还是 子类（），返回的对象都具有相同的效果
 >2. 实例是父类的实例，不是子类的实例
 >3. 不支持多继承
 


###4.拷贝继承

```
    function Cat(){
        var animal = new Animal();
        for(var p in animal){
            Cat.prototype[p] = animal[p];
        }
        Cat.prototype.name = name || 'Tom';
    }

    //Test Code

    var cat = new Cat();
    console.log(cat.name); //Tom
    console.log(cat.sleep()); //Tom正在睡觉
    console.log(cat instanceof Animal); //false
    console.log(cat instanceof Cat);//true
```

>**特点：**

> 1. 支持多继承

>**缺点：**

 >1. 效率较低，内存占用高（因为要拷贝父类的属性）
 >2. 无法获取父类不可枚举的方法（不可枚举方法，不能使用for in 访问到）
 
###5.组合继承

**核心：**通过调用父类构造，继承父类的属性并保留传参的有点，然后通过将父类实例作为子类原型，实现函数复用。

```
        function Animal(name){
        //属性
        this.name = name || 'Animal';
        //实例方法
        this.sleep = function(){
            console.log(this.name + '正在睡觉');
        }
    }

    function Cat(name){
        Animal.call(this);
        this.name = name || 'Tom';
    }
    Cat.prototype = new Animal();

    //Test Code
    var cat = new Cat();
    console.log(cat.name);//Tom
    console.log(cat.sleep());//Tom正在睡觉
    console.log(cat instanceof Animal);//true
    console.log(cat instanceof Cat);//true
```
>**特点:**

 >1. 弥补了方式2的缺陷，可以继承实例属性/方法，也可以继承原型属性/方法
 >2. 既是子类的实例，也是父类的实例
 >3. 不存在引用属性共享问题
 >4. 可传参
 
 
 >5. 函数可复用

>**缺点：**

 >1.调用了两次父类构造函数，生成了两份实例（子类实例将子类原型上的那份屏蔽了）

 
###6.寄生组合式继承

**核心：**通过寄生方式，砍掉父类的实例属性，这样，在调用两次父类的构造函数的时候，就不会初始化两次实例方法/属性，避免组合继承的缺点

```
    function Cat(name){
        Animal.call(this);
        this.name = name || 'Tom';
    }
    (function(){
        //创建一个没有实例方法的类
        var Super = function(){};
        Super.prototype = Animal.prototype;
        //将实例作为子类的原型
        Cat.prototype = new Super();
    })();

    //Test Code
    var cat = new Cat();
    console.log(cat.name);//Tom
    console.log(cat.sleep());//Tom 正在睡觉
    console.log(cat instanceof Animal);//true
    console.log(cat instanceof Cat);//true
```

>**特点：**堪称完美

>**缺点：**实现较为复杂


#原型链
>prototype和\__proto\__的概念

>prototype是函数的一个属性（每个函数都有一个prototype属性），这个属性是一个指针，指向一个对象。它是显示修改对象的原型的属性。

>\__proto\__是一个对象拥有的内置属性（请注意：prototype是函数的内置属性，\__proto\__是对象的内置属性），是JS内部使用寻找原型链的属性。

>用chrome和FF都可以访问到对象的\__proto\__属性，IE不可以。

####拓展

>我们可以直接获取一个对象的[[prototype]]链。

>在ES5中，标准的方法是：**Object.getPrototypeOf(a);**

>可以验证一下，这个对象引用和我们想象的是不是一样的：

>**Object.getprototypeOf(a) === Foo.prototype;//true**

>绝大多数（不是所有！）浏览器也支持一种非标准的方法来访问内部[[prototype]]属性：

>**a.\_proto\_ === Foo.prototype;//true**

这里就要使用__proto__属性来链接到原型（也就是Person.prototype）进行查找。最终在原型上找到了age属性。

##原型
JS中的对象有一种特殊的[[prototype]]内置属性，其实就是对于其他对象的引用。几乎所有的对象在创建时[[prototype]]属性都会被赋一个非空的值。

```
  var myObject = {
    a : 2;
  };
  myObject.a;//2
```

**[[prototype]]引用的用处：**
当你试图引用对象的属性时会触发[[Get]]操作，比如myObject.a
对于默认的[[Get]]操作来说，第一步是检查对象本身是否有这个属性，如果有的话就使用它。

但是如果a不在myObject中，就需要使用对象的[[prototype]]链。
对于默认的[[Get]]操作来说，如果无法在对象本身找到需要的属性，就会继续访问对象的[[prototype]]链。

```
 var anotherObject = {
    a：2;
 };
 //创建一个关联到anotherObject的对象
 
 var myObject = Object.create(anotherObject);
 myObject.a;//2
```

现在myObject对象的[[prototype]]关联到了anotherObject.显然myObject.a并不存在，但是尽管如此，属性访问仍然成功的（在anotherObject中）找到了值2.
但是，如果anotherObject中也找不到a并且[[prototype]]链不为空的话，就会继续查找下去。


 
# 7.16 rem 



---


**rem(font size of the root element)**是指相对于根元素的字体大小的单。简单来说，就是一个相对单位。

**em(font size of element)**是指相对于父元素的字体大小的单位。
他们之间其实很相似，只不过一个计算的规则是依赖根元素一个是依赖父元素计算。
所以，所谓以来根元素来计算的方式，就是先给予html元素一个font-size,然后所有的rem就根据这个font-size来计算。

举一个简单的例子：

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>rem基本练习</title>
    <style>
        div{
            font-size:12px;
            width:200px;
            height:100px;
            background:pink;
        }
        p{
            font-size:2rem;
        }
    </style>

</head>
<body>
<div>
    <p>Hello World!</p>
</div>
</body>
</html>
```

结果：

![输入图片说明](https://git.oschina.net/uploads/images/2017/0716/144505_9fba9cff_1350194.png "屏幕快照 2017-07-16 下午2.42.11.png")
![输入图片说明](https://git.oschina.net/uploads/images/2017/0716/144523_01461066_1350194.png "屏幕快照 2017-07-16 下午2.41.32.png")

通常在写移动端页面的时候，我们都会设置viewport，保证页面缩放没有问题，最常见的viewport标签如下：


```
<meta name="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0,user-scalable=no"/>

```

>**关于meta标签：**
>name属性的viewport值（移动屏幕的缩放），也就是可是区域，对于桌面浏览器，我们都很清楚viewport是什么，就是除去了所有工具、状态栏、滚动条等等之后用于看网页的区域，这是真正有效的区域。由于移动设备屏幕宽度不同于传统的web,因此我们需要改变viewport值。
>实际上我们可以操作的属性总共有四个:

>**width** - //viewport的宽度（范围从200到10000，默认为980像素）

>**height** - //viewport的高度（范围从223到10000）

>**initial-scale** - //初始的缩放比例（范围从>0到10）

>**minimum-scale** - //允许用户缩放的最小比例

>**maximum-scale** - //允许用户缩放到的最大比例

>**user-scalable** - //用户是否可以手动缩放（no,yes）


>要注意的就是，有些安卓手机不支持缩放，缩放之后页面会错乱，所以可以给页面定义最小宽度。
> body{min-width:320px;}

##jQuery选择器
jQuery选择器包括：**基本选择器**、**层次选择器**、**过滤选择器**、**表单选择器**
####1、基本选择器
基本选择器是jQuery中最常用的选择器，也是最简单的选择器，他通过元素id、class和标签名来查找DOM元素。在网页中，每个id名称只能用一次，class允许重复使用。


| 选择器  |  描述   | 返回  |    示例|
| :----: | :----:| :----: |:----:|
| #id  | 根据指定的id匹配一个元素 |单个元素 |$("#test")选取id为test的元素|
|.class|根据给定的类名匹配元素|集合元素|$(".test")选取所有的class为test的元素|
|element|根据给定的元素名匹配元素|集合元素|$("p")选取所有的<p>元素|
|*|匹配所有的元素|集合元素|$("*")选取所有的元素|
|selector1,selector2,...selectorN|将每一个选择器匹配到的元素合并后一起返回|集合元素|$("div,span,p.myClass")选取所有的元素|

可以使用这些基本选择器来完成绝大多数的工作。
例如，使用匹配<div><span>等元素进行操作（改变背景色）:**$("div").css("background","#ccc");**

####2、层次选择器
如果想要通过DOM元素之间的层次关系来获取特定元素，例如后代元素，子元素，相邻元素和同辈元素。那么层次选择器是一个非常好的选择。

|选择器|描述|返回|示例|
|:---:|:---:|:---:|:---|
|$("ancestor descendant")|选取ancestor元素里的所有descendat（后代）元素|集合元素|$("div span")选取<div>里面的所有<span>元素|
|$("parent>child")|选取parent元素下的child（子）元素，与$("ancestor descendant")有区别，$("ancestor descendant")选择器是后代元素|集合元素|$("div>span")选取<div>元素下元素名为<span>的子元素|
|$("prev+next")|选择紧接在元素prev后面的next元素|集合元素|$(".one+div")选取class为one的下一个<div>元素|
|$("prev~siblings")|选取prev元素之后的所有siblings元素|集合元素|$("#two~div")选取id为two的元素后面的所有<div>同辈元素|

**可以使用nextAll()方法来代替$('prev~siblings')选择器**

||选择器|方法|
|:--:|:--:|:--:|
|等价关系|$("#prev~div")|$("#prev").nextAll("div")|

**siblings()方法与前后位置无关，只要是同辈元素节点就能匹配。
$("#prev~div")选择器只能选择"prev"元素后面的同辈<div>元素。**

####3、过滤选择器

过滤选择器主要是通过特定的过滤规则来筛选出所需要的DOM元素，过滤规则与css中的伪类选择器语法相同，即选择器都是以一个冒号（：）开头。按照不同的过滤规则，过滤选择器可以分为**基本选择器、内容过滤、可见性过滤、属性过滤、子元素过滤和表单对象属性过滤选择器。**

#####1、基本过滤选择器
|选择器|描述|返回|示例|
|:--|:--|:--:|:--|
|:first|选取第1个元素|单个元素|$("div:first")选取所有div元素中第1个div元素|
|:last|选取最后1个元素|单个元素|$("div:last")选取所有div元素中最后1个div元素|
|:not(selector)|去除所有与给定选择器匹配的元素|集合元素|$("input:not(.myClass)")选取class不是myClass的input元素|
|:even|选取索引值是偶数的所有元素，索引从0开始|集合元素|$("input:even")选取索引值是偶数的input元素|
|:odd|选取索引值是奇数的所有元素，索引从0开始|集合元素|$("input:odd")选取索引值是奇数的input元素|
|:eq(index)|选取索引值等于index的元素（index从0开始）|单个元素|$("input:eq(1)")选取索引值等于1的元素|
|:gt(index)|选取索引值大于index的元素（index从0开始）|集合元素|$("input:gt(1)")选取索引值大于1的元素|
|:lt(index)|选取索引值小于index的元素（index从0开始）|集合元素|$("input:lt(1)")选取索引值小于1的元素|
|:header|选取所有的标题元素，例如h1,h2,h3等等|集合元素|$(":header")选取网页中的所有h1,h2,h3...|
|:animated|选取当前正在执行动画的所有元素|集合元素|$("div:animated")选取正在执行动画的div元素|
|:focus|选取当前获取焦点的元素|集合元素|$(":focus")获取当前获取焦点的元素|

#####2、内容过滤选择器

内容过滤选择器的过滤规则主要体现在它所包含的子元素或者文本内容上。内容过滤选择器的介绍如下：

|选择器|描述|返回|示例|
|:--|:--|:--|:--|
|:contains(text)|选取包含有文本内容为"text"的元素|集合元素|$("div:contains(‘我’)")选取含有文本'我'的div元素|
|:empty|选取包含子元素或者文本的空元素|集合元素|$("div:empty")选取不含有子元素（包阔文本元素）的div空元素|
|:has(selector)|选取含有选择器所匹配的元素的元素|集合元素|$("div:has(p)")选取含有p元素的div元素|
|:parent|选取包含有子元素或者文本的元素|集合元素|$("div:parent")选取拥有子元素（包括文本元素）的div元素|


其他几种可查阅**锋利的jQuery**


[我写的一个关于用选择器做出来的demo,点击查看][1]


  [1]: http://htmlpreview.github.io/?https://github.com/LXGeek/demo/blob/master/index.html

#7.18
#jQuery中的事件
####1、加载DOM

>**执行机制：**

>**window.onload()**网页中所有的元素（包括元素的所有关联文件）完全加载到浏览器后才执行。
>**$(document).ready()**注册的事件处理程序，在DOM完全就绪时就可以被调用。
    
 >   $(window).load(function(){
          //编写代码
        })
>
>window.onload = function(){
    //编写代码
>}

####2.多次使用

假设网页中有两个函数，JavaScript代码来分别调用one和two函数

    
    function one(){
       alert("one");
    }
    function two(){
       alert("two");
    }
    window.onload = one;
    window.onload = two;
    
然而当运行代码后，发现只弹出字符串"two"对话框。

![输入图片说明](https://git.oschina.net/uploads/images/2017/0718/095652_0f5e2104_1350194.png "屏幕快照 2017-07-18 上午9.57.14.png")

字符串“two”不能被弹出的原因是javascript的onload事件只能保存对一个函数的引用，它会自动用后面的函数覆盖前面的函数，因此不能在现有的行为上添加新的行为。
为了达到两个函数顺序触发的效果，只能在创建一个新的javascript方法来实现，javascript代码如下：

    window.onload = function(){
       one();
       two();
    }

虽然这样编写代码能解决某些问题，但还是不能满足某些要求，例如多个javascript文件，每个文件都需要用到window.onload方法，这种情况下用上面提到的方法编写代码就会非常麻烦，而jQuery的$(document).ready()方法能够很好的处理这些情况，每次调用$(document).ready()方法都会在现有的行为上追加新的行为，这些行为函数会根据注册的顺序依次执行。代码如下：

    function one(){
      alert("one");
    }
    function two(){
      alert("two");
    }
    $(docuemnt).ready(function(){
       one();
    })
    $(document).ready(function(){
       two();
    })
    
这行代码运行后，会先弹出字符串"one"对话框，然后弹出"two"对话框，一次显示如下图效果。

![输入图片说明](https://git.oschina.net/uploads/images/2017/0718/101431_5c93533d_1350194.png "屏幕快照 2017-07-18 上午10.14.04.png")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0718/101513_65d57697_1350194.png "屏幕快照 2017-07-18 上午10.14.16.png")

####3、简写方法
$(documnet)也可以简写为$().当$()不带参数时，默认参数就是"document",因此可以简写为：

    $().ready(function(){
      //编写代码
    })

###事件绑定

在文档装载完成后，如果打算为元素绑定事件来完成某些操作，则可以使用bind()方法来对匹配元素进行特定事件的绑定，bind()方法的调用格式为：

bind(type,[.data],fn)
bind()方法有3个参数：
第一个：事件类型，类型包括:blur,focus,load,resize,scroll,unload,click,dblclick,mousedown,mouseup,mousemove,mouseout...当然，也可以是自定义名称。
第二个：可选参数，作为event.data属性值传递给事件对象的额外数据对象。
第三个：则是用来绑定的处理函数。
#####1、基本效果

#####2、改变绑定事件的类型
上面的例子里面，给元素绑定的类型是click，当用户单击的时候会触发绑定的事件，然后执行事件的函数代码，现在把事件类型换成mouseover和mouseout，即当光标滑过的时候，就触发事件，需要进行一下几部操作。

 >1. 等待DOM装载完毕
 >2. 找到“标题“所在的元素，绑定mouseover事件
 >3. 找到”内容“元素，显示”内容“
 >4. 找到”标题“所在的元素，绑定mouseout事件
 >5. 找到"内容"元素，影藏"内容"
 根据分析的步骤，可以写出如下jQuery代码：
 
 

    $(function(){
         $("#panel h5.head").bind("mouseover",function(){
            $(this).next().
         }).bind("mouseout",function(){
            $(this).next().hide();
         })
         })
         
#####3、简写绑定事件
像click、mouseover和mouseout这类事件,在程序中经常会使用到，jQuery为此也提供了一套简写的方法，简写方法和bind()方法的使用类型，实现的效果也相同，唯一的区别是能够减少代码量。

例如把上面的例子改写成使用简写绑定事件的方法，代码如下：

    $(function(){
       $("#panel h5.head").mouseover(function(){
          $(this).next().show();
       }).mouseout(function(){
          $(this).next().hide();
       })
    });


##window.onload()和$(window).ready()的区别
>执行时间

window.onload必须等到页面内包含图片的所有元素加载完毕后才能执行。
$(document).ready()是DOM结构绘制完毕后就执行，不必等到加载完毕。

>编写个数不同

window.onload()不能同时写多个，如果有多个window.onload方法，只会执行一个。
$(document).ready()可以同时编写多个，并且都可以得到执行。

>简化写法
window.onload没有简化写法
$(document).ready(function(){})可以简写成$(function(){});

#####4、合成事件
>jQuery有两个合成事件-hover()方法和toggle()方法，类似前面讲过的ready()方法，hover()方法和toggle()方法都属于jQuery自定义的方法。

>1.**hover()方法**
>hover()方法的语法结构为：hover(enter,leave);
>hover()方法用于模拟光标悬停事件，当光标移动到元素上时，会触发指定的第1个函数（enter）,当光标移出这个元素时，会触发指定的第2个函数（leave）。

将上面的例子改写成使用hover()方法，jQuery代码如下：

    $(function(){
        $("#panel h5.head").hover(function(){
           $(this).next().show();
        }.function(){
           $(this).next().hide();
        });
    });
    
代码运行后的效果与下面代码运行后的效果是一样的。当光标滑过”标题“链接时，相应的”内容“将被显示，当光标滑出”标题“链接后，相应的”内容“则被隐藏。

>2.**toggle()方法**
toggle()方法的语法结构为：toggle(fn1,fn2,...fN)；
toggle()方法用于模拟鼠标连续单击事件，第一次单击元素，触发指定的第1个函数（fn1）;当再次单击同一元素时，则触发指定的第2个函数(fn2)，如果有更多函数，则依次触发，直到最后一个，随后的每次单击都重复对这几个函数的轮番调用。


    $(function(){
       $("#panel h5.head").toggle(function(){
          $(this).next().toggle();//切换元素的可见状态
       }.function(){
          $(this).next().toggle();
       })
    })
    
###事件冒泡

####1、什么是事件冒泡
在页面上可以有多个事件，也可以多个元素响应同一个事件，假设网页上有两个元素，其中一个元素嵌套在另一个元素里，并且都被绑定了click事件，同时body元素上也绑定了click事件。


    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>事件冒泡</title>
        <style>
            #content{
                width:300px;
                height:30px;
                background:pink;
            }
            span{
                width:200px;
                height:30px;
                background:#eee;
            }
        </style>
    </head>
    <body>
    <div id="content">
        外层div元素
        <span>内层span元素</span>
        外层div元素
    </div>
    <div id="msg"></div>
    <script src="jquery-1.12.3.min.js "></script>
    <script type="text/javascript">
        $(function(){
            //为span元素绑定click事件
            $('span').bind("click",function(){
                var txt = $('#msg').html()+"<p>内层span元素被单击</p>";
                $('#msg').html(txt);
            });
            //为div元素绑定click事件
            $('#content').bind("click",function(){
                var txt = $('#msg').html()+"<p>外层div元素被单击</p>";
                $('#msg').html(txt);
            });
            //为body元素绑定click事件
            $("body").bind("click",function(){
                var txt = $('#msg').html()+"<p>body元素被单击</p>";
                $('#msg').html(txt);
            });
        })
    </script>
    </body>
    </html>

![输入图片说明](https://git.oschina.net/uploads/images/2017/0718/162222_09d6fcb1_1350194.png "屏幕快照 2017-07-18 下午4.22.57.png")


>在单击span的同时，也单击了包含span元素的元素div和包含div元素的元素body，并且每一个元素都会按照特定的顺序响应click事件。

>**元素的click事件会按照以下顺序”冒泡“:span>div>body**

####2、事件冒泡引发的问题

事件冒泡可能会引起意料之外的效果，上例中，本来想触发span元素的click事件，然而div元素和body元素的click事件也同时被触发了，因此，有必要对事件的作用范围进行限制。当单击span元素时，只触发span元素的click事件，而不触发div元素和body元素的click事件，当单击div元素时，只触发div元素的click事件，而不触发body元素的click事件。


#####事件对象
>在程序中使用事件对象非常简单，只需要为函数添加一个参数，jQuery代码如下：

    $("element").bind("click",function(event){//event:事件对象
       //...
    })
    
    
>这样，当单击”element“元素时，事件对象就被创建了，这个事件对象只有事件处理函数才能访问到，事件处理函数执行完毕后，事件对象就被销毁。



#####停止事件冒泡
>停止事件冒泡可以组织事件中其他对象的处理函数被执行，在jQuery中stopPropagation()方法来停止事件冒泡。

#####阻止默认行为
>网页中的元素有自己默认的行为，例如，单击超链接后会跳转，单击”提交“按钮后表单会提交，有时需要阻止元素的默认行为。
>在jQuery中，提供了preventDefault()方法来阻止元素的默认行为。
>举一个例子，在项目中，经常需要验证表单，在单击”提交“按钮时，验证表单内容，例如某元素是否是必填字段，某元素长度是否够6位等，当表单不符合提交条件时，要阻止表单的提交（默认行为）

#7.19
#jQuery动画

####1、show()和hide()方法
show和hide()方法是jQuery中最基本的动画方法。在HTML文档里，为一个元素调用hide()方法，会将该元素的display样式改为"none".
例如，使用如下代码隐藏elemenet元素。

    $("element").hide();//通过hide()方法隐藏元素
    $("element").css("display","none");//通过css()方法隐藏元素
    
当元素隐藏后，可以使用show()方法将元素的display样式设置为先前的显示状态（"block"或"inline"或其他除了"none"之外的值）

    $("element").show();
    
>用jQuery做动画效果要求要在标准模式下，否则可能会引起动画抖动，标准模式即要求文件头部包含如下的DTD定义：

    <!DOCTYPE html PUBLIC"-//W3C//DTD XHTML 1.0 Transitional//EN" 
    "http://www.w3.org/TR/xhtml1-transitional.dtd">


    $("element").show("slow");//运行代码后，元素将在600毫秒内慢慢地显示出来，其他的速度关键字还有"normal"和"fast"（长度分别是400毫秒和200毫秒）



####2、fadeIn()和fadeOut()方法

>与show()方法不同的是，fadeIn()方法和fadeOut()方法只改变元素的不透明度。fadeOut()方法会在指定的一段时间内降低元素的不透明度，直到元素完全消失（"display:none"）,fadeIn()方法则相反。


####3、slideUp()和slideOut()方法

>slideUp()方法和slideOut()方法只会改变元素的高度。如果一个元素的display属性值为"none"，当调用xslideDown()方法时，这个元素将由上至下延伸显示，slideUp()方法正好相反，元素由下到上缩短隐藏，使用slideUp()方法和slideDown()方法再次对内容的显示和隐藏方式进行改变。

####4、自定义动画方法animate()

    animate(params,speed,callback);
    
参数说明如下：

>1.params:一个包含样式属性及值得映射，比如{property1:"value1",property:"value2",...}。

>2.speed:速度参数，可选

>3.callback:在动画完成后执行的函数，可选

#####1、自定义简单动画

前面的几个例子中，从不同的方面使元素懂了起来，animate()方法也可以使元素动起来，而且animate()方法更具有灵活性，通过animate()方法，能够实现更加精致的动画效果。

#####2.动画回调函数

        <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>综合动画</title>    <style>
        #panel{
            width:100px;
            height:100px;
            background:pink;
            border:1px solid #eee;
            position:relative;
            cursor:pointer;
        }
    </style>
    </head>
    <body>
    <div id="panel"></div>
    <script src="jquery-1.12.3.min.js "></script>
    <script type="text/javascript">
    
    
    
        //$(function(){
          //  $(this).css("opacity","0.5");//设置不透明度
            //$("#panel").click(function(){
    
    //            $(this).animate({left:"500px",height:"200px",opacity:"1"},3000)
      //                  .animate({top:"200px",width:"200px"},3000)
                   //     .fadeOut("slow");
        //    });
        //});
        //在上例中,如果想要在最后一步切换元素的css样式,而不是隐藏元素:css("border","5px solid blue");
        //如果只是按照这种常规的方法,将fadeOut("slow")改为css("border","5px solid blue")
        //这样并不能得到预期效果,预期的效果是在动画的最后一步改变元素的样式,二十几的效果是 刚执行完动画的时候
        //css()方法就被执行了
        //出现这后果的原因是css()方法并不会加入到动画的队列当中,而是立即执行,可以使用回调函数的(callback)对非动画
        //方法实现排队,只要把css()方法写在最后一个动画的回调函数里面即可.
        $(function(){
    
            $("#panel").click(function(){
    
                $(this).animate({left:"500px",height:"200px",opacity:"1"},3000)
                        .animate({top:"200px",width:"200px"},3000,function(){
                            $(this).css("border","5px solid blue");
                        })
            });
        });
    
    
    
    </script>
    </body>
    </html>

#7.20
#jQuery与Ajax的应用
###1、Ajax的优势
>1.不需要插件支持

>2.**优秀的用户体验**:这是Ajax技术最大的优点，能在不刷新整个页面的基础下更新数据，这使得web应用程序能更为迅速的回应用户的操作

>3.**提高web程序的性能**:与传统的模式相比，Ajax模式在性能上的最大区别就在于传输数据的方式，在传统的模式下，数据提交时通过表单（form）来实现的，而数据获取是靠全页面刷新来重新获取整页的内容。Ajax模式只是通过XMLHttpRequest对象向服务端提交希望提交的数据，即按需发送。

>4.**减轻服务器和带宽的负担**：Ajax的工作原理相当于在用户和服务器之间加了一个中间层，使用户操作操作与服务器响应异步化。它在客户端创建Ajax引擎，把传统方式下的一些服务器负担的工作转移到客户端，以便于客户端资源来处理，减轻服务器和带宽的负担。

###2、Ajax的不足

>1.**浏览器对XMLHttpRequest对象的支持度不足**

>2.**破坏浏览器前进，后退按钮的正常功能**

>3.**对搜索引擎的支持度不足**：对于搜索引擎的支持也是Ajax的一项缺憾，通常搜索引擎都是通过爬虫程序来对互联网上的数以亿计的海量数据进行搜索整理的，然而爬虫程序现在还不能理解那些奇怪的Javascript代码和因此引起的页面内容的变化，这使得应用Ajax的站点在网络推广上相对于传统站点明显处于劣势。

>4.**开发和调试工具的缺乏**：javascript是Ajax的重要组成部分，在目前，由于缺少很好的javascript开发和调试工具，使很多web开发者对javascript望而生畏，这对于编写Ajax代码就更加困难了，同时，目前许多web开发者已经习惯使用可视化的工具，对亲自动手编写代码有畏惧感，这也在一定程度上影响了大家对Ajax的应用。


###3.原生的Ajax

分为四步：1.创建Ajax对象 2.连接服务器  3.发送请求  4.接收服务器的返回

    function ajax(url,fnSucc,fnFaild){
    //参数：1、连接服务器的地址；2、成功时函数；3、失败时函数
    //1、创建Ajax对象
    var oAjax = null;
    if(window.XMLHttpRequest){
               oAjax = new XMLHttpRequest(); //ie6及以下不兼容
               }else{
               oAjax = new ActiveXObject("Microsoft.XMLHTTP");
               }
    
    //2、连接服务器
    oAjax.open('GET',url,true);
    
    //3、发送请求
    oAjax.send();
    
    //4、接收服务器的返回
    oAjax.onreadystatechange = function(){
       if(oAjax.readyState ==4){  //完成
            if(oAjax.status ==200){
                 alert('成功： '+oAjax.responseText);
                 fnSucc(oAjax.responseText);
       }else{
           alert('失败');
           if(fnFaild){
                 fnFaild();
               }
           }
        }
    }
    }

###3、jQuery中的Ajax

jQuery.ajax([settings])

 1. type:类型，“POST”或"GET".默认为“GET”
 
 2. url:发送请求的地址
 
 3. data:是一个对象，连同请求发送到服务器的数据
 
 4. dataType:预期服务器返回的数据类型。如果不指定，jQuery将自动根据HTTP包MIME信息来只能判断，一般我们采用json格式，可以设置为"json"
 
 5. success:是一个方法，请求成功后的回调函数以及包含成功代码的字符串
 
 6. error:是一个方法，请求失败时调用此函数传入XMLHttpRequest对象
 
####1、load()方法

**载入HTML文档**
load()方法是jQuery中最为简单和常用的Ajax方法，能载入远程HTML代码并插入DOM中。他的结构为：load(url,[.data],[.callback])
load()方法参数解释如下：

|参数|类型|说明|
|:--:|:--:|:--:|
|url|String|请求HTML页面的URL地址|
|data(可选)|Object|发送至服务器的key/value数据|
|callback(可选)|Function|请求完成时的回调函数，无论请求成功或失败|

##HTTP
http是一种无状态协议，不建立持久的连接
>**一个完整的http请求过程，通常都是下面7个步骤：**

>1.建立TCP连接

>2.Web浏览器向Web服务器发送请求

>3.Web浏览器发送请求头信息

>4.Web服务器应答

>5.Web服务器发送应答头信息

>6.Web服务器向浏览器发送数据

>7.Web服务器关闭TCP连接

一个HTTP请求一般有四部分组成：
>1.HTTP请求的方法或动作，比如是get还是post请求

>2.正在请求的url，总的知道请求的地址是什么吧

>3.请求头，包含一些客户端环境信息，身份验证信息等

>4.请求体，也就是请求正文，请求正文中可以包含客户提交的查询字符串信息，表单信息等等

####GET和POST请求

>**get**:一般用于信息的获取，使用url传递参数，对所发送的信息的数量也有限制，一般在2000个字符，执行一次或者一万次结果都是一样的，是幂等。

>**post**:一般用于修改服务器上的资源，对所放松的信息数量没有限制

>**post请求比较get请求要安全一些。**

####HTTP请求
一个http请求一般有三部分组成：

>一个数字和文字组成的**状态码**，用来显示请求是成功还是失败

>**响应头**，响应头也和请求头一样包含许多有用的信息，例如服务器类型，日期时间，内容类型和巡航度等

>**响应体**，也就是响应正文。


HTTP状态码由3位构成数字构成，其中首位数字定义了状态码的类型：
>**1xx**：信息类，表示收到Web浏览器请求，正在进一步的处理中。

>**2xx**：成功，表示用户请求被正确接收，理解和处理例如：200 OK

>**3xx**：重定向，表示请求没有成功，客户必须采取进一步的动作

>**4xx**：客户端错误，表示客户端天提交的请求有错误，例如:404 NOTFound，意味着请求所引用的文档不存在。

>**5xx**：服务器错误，表示服务器不能完成对请求的处理。如500

####XMLHttpRequest发送请求

 1. open(method,url,async)默认第三个参数都是true,就是异步的意思
 
 2. send(string)

####XMLHttpRequest取得请求

 1. responseText：获得字符串形式的响应数据
 
 2. resonseXML：获得XML形式的响应数据
 
 3. status和statusText：以数字和文本形式返回HTTP状态码
 
 4. getAllResponseHeader()：获取所有的响应报头
 
 5. getResponseHeader()：查询响应中的某个字段的值
 
 
 ###readyState属性
 
 >0:请求为初始化，open还没有调用
 
 >1:服务器连接已建立，open已经调用了
 
 >2:请求已接收，也就是接收到头信息了
 
 >3.请求处理中，也就是接收到响应主体了
 
 >4.请求已经完成，且响应已经就绪，也就是响应完成了
 
 
 ###json解析

 ```


    josn语法规则：  json的值可以是下面的这些类型：       
    数字（整数或浮点数）：比如123，1.23  
    字符串（在双引号中）  
    逻辑值（true或false）  
    数值（在方括号里面）  
    对象（在花括号里）  
    null

 

 
```

     var jsondata = {
            "staff":[{"name":"洪七","age":70},
                {"name":"黄蓉","age":40},
                {"name":"郭靖","age":50}
            ]
        };
        var jsonobj = eval('('+jsondata+')');
        alert("jsonobj.staff[0].name");//洪七
        
第二种方法：var jsonobj = josn.parse(jsondata);


假如是这样


     var jsondata = {
            "staff":[{"name":"洪七","age":alert(123)},
                {"name":"黄蓉","age":40},
                {"name":"郭靖","age":50}
            ]
        };
        var jsonobj = eval('('+jsondata+')');
        alert("jsonobj.staff[0].name");//先弹出123，再弹出洪七
        
>**用eval的话，不但会解析字符串，还解析了其中的方法。而parse却不能这样，所以，eval的方法是很危险的方法。**


##跨域    

![输入图片说明](https://git.oschina.net/uploads/images/2017/0720/165032_abd3e6d2_1350194.png "屏幕快照 2017-07-20 下午4.50.40.png")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0720/165410_ce388726_1350194.png "屏幕快照 2017-07-20 下午4.54.54.png")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0720/165520_4952085b_1350194.png "屏幕快照 2017-07-20 下午4.56.13.png")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0720/172203_5524fc4a_1350194.png "屏幕快照 2017-07-20 下午5.22.50.png")

![输入图片说明](https://git.oschina.net/uploads/images/2017/0720/172351_5843c53b_1350194.png "屏幕快照 2017-07-20 下午5.24.44.png")

#7.21

##变量、作用域和内存问题

###1、基本类型和引用类型的值
>**基本类型值**指的是简单的数据段
>**引用类型值**指的是那些可能由多个值构成的对象
在将一个值赋给变量时，解析器必须确定这个值是基本类型还是引用类型。
基本类型包括：Undefined、Null、Number、Boolean和String。这五种数据类型是按照值访问的，因为可以操作保存在变量中的实际的值。
引用类型是保存在内存中的对象。与其他语言不同的是，js不允许直接访问内存中的位置，也就是说不能直接操作对象的内存空间，在操作对象时，实际上是在操作对象的引用而不是实际的对象。为此，引用类型的值是按引用访问的。


####动态的属性：
定义基本类型值和引用类型值的方法是类似的：创建一个变量并为该变量赋值。但是，当这个值保存到变量中以后，对不同类型值可以执行的操作则大相径庭，对于引用类型的值，我们可以为其添加属性和方法，也可以改变和删除其属性和方法。


   

        var person = new Object();
        person.name = "Nicholas";
        alert(person.name);//"Nicholas"
        
以上代码创建了一个对象并将其保存在了变量person中。通过person.name就可以访问到name属性。

 

        var name = "Nicholas";
        name.age = 27;
        alert("name.age");//undefined
在这个例子中，我们为字符串name定义了一个名为age的属性，并为该属性赋值27，但在下一行访问这个属性时，发现该属性不见了，这说明只能给引用类型值动态地添加属性，以便于将来使用。


####复制变量值

当雄一个变量向另一个变量复制引用类型的值时，同样也会将储存在变量对象中的值复制一份放到新变量分配的空间中，不同的是，这个值得副本实际上是一个指针，而这个指针指向存储在堆中的一个对象。复制操作结束后，两个变量实际上是引用同一个对象，因此，改变其中一个变量，就会影响到另一个变量。

    var obj1 = new Object();
    var obj2 = obj1;  //复制的是一个指针
    obj1.name = "Nicholas";
    alert(obj2.name);
    
####传递参数

     function setName(obj){
        obj.name = "Nicholas";
        obj = new Object();  //创建另外一个obj对象
        obj.name = "Greg";  //这个局部对象会在函数执行完毕之后立即被销毁
    }

    var person = new Object();
    setName(person);
    alert(person.name);//"Nicholas"
    
####检测类型

要检测一个变量是不是基本数据类型，typeof操作符是最佳的工具，说的更具体一点，typeof操作符是确定一个变量是字符串、数值、布尔值、还是undefined的最佳工具，如果变量的值是null或者一个对象时，则typeof操作符会想下面的例子中所示的那样返回"object";

    var s = "Nicholas";
    var b = true;
    var i = 22;
    var u;
    var n = null;
    var o = new Object();

    alert(typeof s);  //string
    alert(typeof b);  //number
    alert(typeof i);  //boolean
    alert(typeof u);   //undefined
    alert(typeof n);  //object
    alert(typeof o);   //object
    
>如果一个变量的值是null时，则typeof操作符会返回Object
>typeof可以与之前的instanceof操作符进行比较学习

##2、执行环境及作用域
执行环境定义了变量或者函数有权访问的其他数据。决定了他们各自的行为。每个执行环境都有一个与之关联的变量对象，环境中定义的所有变量和函数都保存在这个对象中。
每个函数都有自己的执行环境。当执行流进入一个函数时，函数的环境就会被推入一个环境栈中，而在函数执行之后，栈将其环境弹出，把控制权返回给之前的执行环境。
当代码在一个环境中执行时，会创建变量对象的一个作用域链。作用域链的用途，是保证对执行环境有权访问的所有变量和函数的有序访问。作用域链的前端，始终都是当前执行的代码所在环境的变量对象。如果这个环境是函数，则将其活动对象作为变量对象。活动对象在最开始时包含一个变量，即arguments对象。

     var color = "blue";

    function changeColor(){
        var anotherColor = "red";
        function swapColors(){
           var tempColor = anotherColor;
            anotherColor = color;
            color = tempColor;
            alert(color);  //red
            alert(anotherColor);  //blue
        }
        swapColors();
    }
    changeColor();

   
#7.21

##变量、作用域和内存问题

###1、基本类型和引用类型的值
>**基本类型值**指的是简单的数据段
>**引用类型值**指的是那些可能由多个值构成的对象
在将一个值赋给变量时，解析器必须确定这个值是基本类型还是引用类型。
基本类型包括：Undefined、Null、Number、Boolean和String。这五种数据类型是按照值访问的，因为可以操作保存在变量中的实际的值。
引用类型是保存在内存中的对象。与其他语言不同的是，js不允许直接访问内存中的位置，也就是说不能直接操作对象的内存空间，在操作对象时，实际上是在操作对象的引用而不是实际的对象。为此，引用类型的值是按引用访问的。


####动态的属性：
定义基本类型值和引用类型值的方法是类似的：创建一个变量并为该变量赋值。但是，当这个值保存到变量中以后，对不同类型值可以执行的操作则大相径庭，对于引用类型的值，我们可以为其添加属性和方法，也可以改变和删除其属性和方法。


   

        var person = new Object();
        person.name = "Nicholas";
        alert(person.name);//"Nicholas"
        
以上代码创建了一个对象并将其保存在了变量person中。通过person.name就可以访问到name属性。

 

        var name = "Nicholas";
        name.age = 27;
        alert("name.age");//undefined
在这个例子中，我们为字符串name定义了一个名为age的属性，并为该属性赋值27，但在下一行访问这个属性时，发现该属性不见了，这说明只能给引用类型值动态地添加属性，以便于将来使用。


####复制变量值

当雄一个变量向另一个变量复制引用类型的值时，同样也会将储存在变量对象中的值复制一份放到新变量分配的空间中，不同的是，这个值得副本实际上是一个指针，而这个指针指向存储在堆中的一个对象。复制操作结束后，两个变量实际上是引用同一个对象，因此，改变其中一个变量，就会影响到另一个变量。

    var obj1 = new Object();
    var obj2 = obj1;  //复制的是一个指针
    obj1.name = "Nicholas";
    alert(obj2.name);
    
####传递参数

     function setName(obj){
        obj.name = "Nicholas";
        obj = new Object();  //创建另外一个obj对象
        obj.name = "Greg";  //这个局部对象会在函数执行完毕之后立即被销毁
    }

    var person = new Object();
    setName(person);
    alert(person.name);//"Nicholas"
    
####检测类型

要检测一个变量是不是基本数据类型，typeof操作符是最佳的工具，说的更具体一点，typeof操作符是确定一个变量是字符串、数值、布尔值、还是undefined的最佳工具，如果变量的值是null或者一个对象时，则typeof操作符会想下面的例子中所示的那样返回"object";

    var s = "Nicholas";
    var b = true;
    var i = 22;
    var u;
    var n = null;
    var o = new Object();

    alert(typeof s);  //string
    alert(typeof b);  //number
    alert(typeof i);  //boolean
    alert(typeof u);   //undefined
    alert(typeof n);  //object
    alert(typeof o);   //object
    
>如果一个变量的值是null时，则typeof操作符会返回Object
>typeof可以与之前的instanceof操作符进行比较学习

##2、执行环境及作用域

执行环境定义了变量或者函数有权访问的其他数据。决定了他们各自的行为。每个执行环境都有一个与之关联的变量对象，环境中定义的所有变量和函数都保存在这个对象中。

每个函数都有自己的执行环境。当执行流进入一个函数时，函数的环境就会被推入一个环境栈中，而在函数执行之后，栈将其环境弹出，把控制权返回给之前的执行环境。

当代码在一个环境中执行时，会创建变量对象的一个作用域链。作用域链的用途，是保证对执行环境有权访问的所有变量和函数的有序访问。作用域链的前端，始终都是当前执行的代码所在环境的变量对象。如果这个环境是函数，则将其活动对象作为变量对象。活动对象在最开始时包含一个变量，即arguments对象。

     var color = "blue";

    function changeColor(){
        var anotherColor = "red";
        function swapColors(){
           var tempColor = anotherColor;
            anotherColor = color;
            color = tempColor;
            alert(color);  //red
            alert(anotherColor);  //blue
        }
        swapColors();
    }
    changeColor();

   
![输入图片说明](https://git.oschina.net/uploads/images/2017/0721/150256_879d89b6_1350194.jpeg "WechatIMG29.jpg")


>内部环境可以通过作用域链访问所有的外部环境，但外部环境不能访问内部环境中的任何变量和函数。

>这些环境之间是线性的、有次序的。每个环境都可以向上搜索作用域链，以查询变量和函数名。

>但任何环境都不能通过向下搜索作用域链而进入另一个执行环境。


###延长作用域链
虽然执行环境的类型总共只有两种——全局和局部（函数），但还是延长作用域链。这么说是因为有些语句可以在作用域的前端临时增加一个变量对象，该变量对象会在代码执行后被移除。在两种情况下会发生这种现象。具体来说，就是当执行流进入下列任何一个语句时，作用域链就会延长。

>try-catch语句的catch块
>with语句

这两个语句都会在作用链的前端添加一个变量对象。
对于with来说，会将指定的对象添加到作用域链中。对于catch来说，会创建一个新的变量对象，其中包含的是被抛出的错误对象的声明。

###没有块级作用域

 

    if(true){
            var color = "blue";
        }
        alert(color);  //blue

在js中，if语句中的变量声明会将变量添加到当前的执行环境（在这里指全局环境）中。
>在使用for语句时尤其要牢记这一差异。
>
    for(var i=0;i<10;i++){
            doSomething(i);
        }
        alert(i);
        
对于有块级作用域的语言来说，for语句初始化变量的表达式所定义的变量，只会存在于循环的环境之中。而对于js来说，由for语句创建的变量i即使在for循环执行结束后，也依旧会存在于循环外部的执行环境中。

####1、声明变量
使用var声明的变量会自动被添加到最接近的环境中。在函数内部，最接近的环境就是函数的局部环境；在with语句中，最接近的环境是函数环境。如果初始化变量时没有使用var声明，该变量会自动被添加到全局环境。

    function add(num1,num2){
            var sum = num1 + num2;//sum为局部变量
            return sum;
        }
        var result = add(10,20);  //30
        alert(sum);  //由于sum不是有效的变量,因此会导致错误
        
以上代码中的函数add()定义了一个名为sum的局部变量，该变量包含加法操作的结果。虽然结果值从函数中返回了，但变量sum在函数外部都是访问不到的。如果省略掉这个例子中的var关键字，那么当add()执行完毕之后，sum也将可以访问到。

    function add(num1,num2){
        sum = num1+num2;  //sum为全局变量
        return sum;
    }
    var result = add(10,20);
    alert(sum);

>这个例子中的变量sum在被初始化赋值时没有使用var关键字，于是，当调用完add()之后，添加到全局环境中的变量sum将继续存在，即使函数已经执行完毕，后面的代码依旧可以访问到它。

#7.23

#Canvas
HTML5的canvas元素使用Jvavascript在网页上绘制图像。
画布是一个矩形区域，可以控制其每一像素。
canvas拥有多种绘制路径、矩形、圆形、字符以及添加图像的方法。

###创建Canvas元素
向HTML5页面添加canvas元素
规定元素的id、宽度和高度

    <canvas id="myCanvas" width="200" height="100"></canvas>
    
    
###通过Javascript来绘制
canvas元素本身是没有绘图能力的。所有的绘制工作必须在javascript内部完成。

        <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Canvas</title>

    </head>
    <body>
    <canvas id="myCanvas" width="200" height="100"></canvas>
    <script type="text/javascript">
        var c = document.getElementById("myCanvas");  //js使用id来寻找canvas元素
        var cxt = c.getContext("2d"); //创建context对象
        cxt.fillStyle = "#FF0000";  //颜色
        cxt.fillRect(0,0,150,75);  //
    </script>
    </body>
    </html>
![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/111015_034f8539_1350194.png "屏幕快照 2017-07-23 上午11.11.22.png")

    
     <!DOCTYPE HTML>
    <html>
    <head>
        <meta charset="UTF-8">
        <title>获取鼠标的坐标</title>
        <style type="text/css">
            body
            {
                font-size:70%;
                font-family:verdana,helvetica,arial,sans-serif;
            }
        </style>
    
    </head>
    
    <body style="margin:0px;">
    
    <p>把鼠标悬停在下面的矩形上可以看到坐标：</p>
    
    <div id="coordiv" style="float:left;width:199px;height:99px;border:1px solid #c3c3c3" onmousemove="cnvs_getCoordinates(event)" onmouseout="cnvs_clearCoordinates()"></div>
    <br />
    <br />
    <br />
    <div id="xycoordinates"></div>
    
    <script type="text/javascript">
        function cnvs_getCoordinates(e)
        {
            x=e.clientX;
            y=e.clientY;
            document.getElementById("xycoordinates").innerHTML="Coordinates: (" + x + "," + y + ")";
        }
    
        function cnvs_clearCoordinates()
        {
            document.getElementById("xycoordinates").innerHTML="";
        }
    </script>
    
    </body>![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/153629_ded6acb2_1350194.png "屏幕快照 2017-07-23 下午3.24.00.png")
    </html>

![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/112959_fe8e973a_1350194.png "屏幕快照 2017-07-23 上午11.30.16.png")



    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>绘制三角形</title>
    </head>
    <body>
    <canvas id="myCanvas" width="200" height="100" style="border:1px solid #c3c3c3">
        Your browser does not support the canvas element.</canvas>
    
    <script type="text/javascript">
        var c = document.getElementById("myCanvas");
        var cxt = c.getContext("2d");
        cxt.moveTo(10,10);
        cxt.lineTo(150,50);
        cxt.lineTo(10,50);
        cxt.stroke();
    </script>
    </body>
    </html>

![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/153723_4c113286_1350194.png "屏幕快照 2017-07-23 下午3.24.00.png")


    
        <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>绘制圆形</title>
    </head>
    <body>
    <canvas id="myCanvas" width="200" height="100" style="border:1px solid #c3c3c3">Your browser does not support the canvas element.</canvas>
    <script type="text/javascript">
        var c = document.getElementById("myCanvas");
        var cxt = c.getContext("2d");
        cxt.fillstyle = "#FF0000";
        cxt.beginPath();  //开始路径
        cxt.arc(70,18,15,0,Math.PI*2,true);  //绘制圆形   true 表示从逆时针开始计算  false就是从顺时针开始
        //cxt.closePath();   //创建当前点到开始点的位置
        //cxt.fill();   //填充圆
        cxt.stroke();//描边路径
    </script>
    </body>
    </html>

![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/161500_acc381c9_1350194.png "屏幕快照 2017-07-23 下午4.16.07.png")


```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>绘制表</title>
</head>
<body>
<canvas id="drawing" width="300px" height="300px"></canvas>
<script type="text/javascript">
    var drawing = document.getElementById("drawing");

    if(drawing.getContext){
        var context = drawing.getContext("2d");

        //开始路径
        context.beginPath();

        //绘制外圆
        context.arc(100,100,99,0,2*Math.PI,false);

        //绘制内圆
        context.moveTo(194,100);
        context.arc(100,100,94,0,2*Math.PI,false);

        //绘制分针
        context.moveTo(100,100);
        context.lineTo(100,15);

        //绘制时针
        context.moveTo(100,100);
        context.lineTo(35,100);

        //描边路径
        context.stroke();

    }     
</script>
</body>
</html>
```

![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/172128_8946483a_1350194.png "屏幕快照 2017-07-23 下午5.22.21.png")

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>渐变</title>
</head>
<body>
<canvas id="myCanvas" width="200px" height="300px" style="border:1px solid #eee"></canvas>
<script type="text/javascript">
    var c = document.getElementById("myCanvas");
    var cxt = c.getContext("2d");
    var grd=cxt.createLinearGradient(0,0,175,50);
    grd.addColorStop(0,"#FF0000");
    grd.addColorStop(1,"#00FF00");
    cxt.fillStyle = grd;
    cxt.fillRect(0,0,175,50);
</script>
</body>
</html>
```

![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/182336_fa948120_1350194.png "屏幕快照 2017-07-23 下午6.23.18.png")


#HTML 5 Web存储

###在客户端存储数据
HTML5提供了两种在客户端存储数据的新方法

 1. localStorage-没有时间限制的数据存储
 
 2. sessonStorage-针对一个session的数据存储
 
 之前，这些都是由cookie完成的。但是cookie不适合大量数据的存储，因为它们由每个对服务器的请求来传递，来使得cookie速度很慢而且效率也不高。
 在html5中，数据不是由每个服务器请求传递的，而是只有在请求时使用数据。它使在不影响网站新能的情况下为可能。
对于不同的网站，数据存储不同的区域，并且一个网站只能访问其自身的数据。
html5使用javascript来存储和访问数据。

###localStorage方法
localstorage方法来存储的数据没有时间限制。第二天、第二周或下一年之后，数据依然可用。
如何创建和访问localStorage.

        <!DOCTYPE html>
    <html>
    <body>
    
    <div id="result"></div>
    
    <script>
    // Check browser support
    if (typeof(Storage) !== "undefined") {
        // Store
        localStorage.setItem("lastname", "nnn");
        // Retrieve
        document.getElementById("result").innerHTML = localStorage.getItem("lastname");
    } else {
        document.getElementById("result").innerHTML = "抱歉！您的浏览器不支持 Web Storage ...";
    }
    </script>
    
    </body>
    </html>

![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/221822_68b093a8_1350194.png "屏幕快照 2017-07-23 下午10.19.32.png")

####例子2


    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>计刷新次数</title>
    </head>
    <body>
    <p>刷新页面卡看到计数器在增长.</p>
    <p>清关闭浏览器窗口,然后再试一次,计数器会继续计数</p>
    <script type="text/javascript">
        if(localStorage.pagecount){
            localStorage.pagecount = Number(localStorage.pagecount)+1;
    
        }
        else{
            localStorage.pagecount=1;
        }
        document.write("Visits:"+localStorage.pagecount+"timer(s).")
    </script>
    </body>
    </html>

![输入图片说明](https://git.oschina.net/uploads/images/2017/0723/221924_803a09b4_1350194.png "屏幕快照 2017-07-23 下午10.20.32.png")

#7.24

###sessionStorage方法
sessionStorage方法针对一个session进行数据存储。当用户关闭浏览器窗口后，数据会被删除。
如何创建并访问一个sessionStorage:

        <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>sessionStorage</title>
    </head>
    <body>
    <script type="text/javascript">
        sessionStorage.lastname = "smith";
        document.write(sessionStorage.lastname);
    </script>
    </body>
    </html>


下面的例子对用户在当前session中访问页面的次数进行计数。

        <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>session存储</title>
    </head>
    <body>
    <script type="text/javascript">
        if(sessionStorage.pagecount){
             sessionStorage.pagecount = Number(sessionStorage.pagecount)+1;
    
        }else{
             sessionStorage.pagecount=1;
        }
        document.write("visits "+sessionStorage.pagecount+"time(s)")
    </script>
    </body>
    </html>

##<meta>标签
<meta>元素可提供有关页面的元信息,比如针对走索引擎和更新频度的描述和关键词。
<meta>标签位于文档的头部，不包含任何内容。<meta>标签的属性定义了与文档相关联的名称/值对。

##HTML与XHTML之间的差异
在HTML中，<meta>标签没有结束标签。
在XHTML中，<meta>标签必须被正确地关闭。

##提示和注释
注释：<meta>标签永远位于head元素内部。
注释：元数据总是以名称/值得形式被成对传递的。


##必须的属性

|属性|值|描述|
|:--|:--|:--|
|content|some_text|定义与http-equiv或name属性相关的元信息|

##可选的属性

|属性|值|描述|
|:--|:--|:--|
|http-equiv|content-type/expires/refresh/set-cookie|把content属性关联到http头部|
|name|author/description/keywords/generator/revised/others|把content属性关联到一个名称|
|scheme|some_text|定义用于翻译content属性值得格式|



###name属性
name属性提供了名称/值对中的名称。HTML和XHTML标签都没有指定任何预先定义的<meta>名称。通常情况下，您可自己由使用对自己和源文档的读者来说富有意义的名称。
"keywords"是一个经常被用到的名称，它为文档定义了一组关键字。某些搜索引擎在遇到这些关键字时，会用这些关键字对文档进行分类。
类似这样的meta标签可能对于搜索引擎的索引有帮助。

    <meta name="keywords" content="HTML,ASP,PHP,SQL">
  
  如果没有提供name属性，那么名称/值对中的名称会采用http-equiv属性的值。
  
###sessionStorage方法
sessionStorage方法针对一个session进行数据存储。当用户关闭浏览器窗口后，数据会被删除。
如何创建并访问一个sessionStorage:

        <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>sessionStorage</title>
    </head>
    <body>
    <script type="text/javascript">
        sessionStorage.lastname = "smith";
        document.write(sessionStorage.lastname);
    </script>
    </body>
    </html>


下面的例子对用户在当前session中访问页面的次数进行计数。

        <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>session存储</title>
    </head>
    <body>
    <script type="text/javascript">
        if(sessionStorage.pagecount){
             sessionStorage.pagecount = Number(sessionStorage.pagecount)+1;
    
        }else{
             sessionStorage.pagecount=1;
        }
        document.write("visits "+sessionStorage.pagecount+"time(s)")
    </script>
    </body>
    </html>

##<meta>标签
<meta>元素可提供有关页面的元信息,比如针对走索引擎和更新频度的描述和关键词。
<meta>标签位于文档的头部，不包含任何内容。<meta>标签的属性定义了与文档相关联的名称/值对。

##HTML与XHTML之间的差异
在HTML中，<meta>标签没有结束标签。
在XHTML中，<meta>标签必须被正确地关闭。

##提示和注释
注释：<meta>标签永远位于head元素内部。
注释：元数据总是以名称/值得形式被成对传递的。


##必须的属性

|属性|值|描述|
|:--|:--|:--|
|content|some_text|定义与http-equiv或name属性相关的元信息|

##可选的属性

|属性|值|描述|
|:--|:--|:--|
|http-equiv|content-type/expires/refresh/set-cookie|把content属性关联到http头部|
|name|author/description/keywords/generator/revised/others|把content属性关联到一个名称|
|scheme|some_text|定义用于翻译content属性值得格式|



###name属性
name属性提供了名称/值对中的名称。HTML和XHTML标签都没有指定任何预先定义的<meta>名称。通常情况下，您可自己由使用对自己和源文档的读者来说富有意义的名称。
"keywords"是一个经常被用到的名称，它为文档定义了一组关键字。某些搜索引擎在遇到这些关键字时，会用这些关键字对文档进行分类。
类似这样的meta标签可能对于搜索引擎的索引有帮助。

    <meta name="keywords" content="HTML,ASP,PHP,SQL">
  
  如果没有提供name属性，那么名称/值对中的名称会采用http-equiv属性的值。
  
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
v#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的
#移动端的touch事件

###触摸事件
三种在规范中列出并获得跨移动设备广泛实现的基本触摸事件

>1.touchstart:手指放在一个DOM元素上
>2.touchmove:手指拖拽一个DOM元素
>3.touchend:手指从一个DOM元素上移开。

**每个触摸事件都包括了三个触摸列表：**

>1.touches:当前位于屏幕上的所有手指的一个列表
>2.targetTouches:位于当前DOM元素上的手指的一个列表。
>3.changedTouches:涉及当前事件的手指的一个列表。
例如，在一个touchend事件中，这就会使移开的手指。

这些列表由包含了触摸信息的对象组成：
>1.identifier:一个数值，唯一标识触摸会话(touchsession)
>2.target:DOM元素，是动作所针对的目标。
>3.客户/页面/屏幕坐标：动作在屏幕上发生的位置。
>4.半径坐标和rotationAngle:画出大约相对于手指形状的椭圆形。

**可触控应用：**
touchstart、touchmove和touchend事件提供了一组足够丰富的

#7.30
# sass
>Sass是一款强化css的辅助工具，他在css语法中的基础上增加了变量（variables）、嵌套（nested rules）、混合（mixns）、导入（inline impoarts）等高级功能，这些拓展令css更加强大和优雅。使用sass的样式库（如compass）有助于更好的组织管理样式文件，以及更高效的开发项目。

##1、特色功能（features）

 - 完全兼容css3
 - 在css基础上增加变量、嵌套（nesting）、混合（mibxins）等功能
 - 通过函数进行颜色值与属性值得运算
 - 提供控制指令（control directives）等高级功能
 
##2、语法格式（stntax）
 - SCSS(Sassy CSS)--这种格式仅在CSS3语法的基础上进行拓展，所有CSS3语法在CSS3语法在SCSS中都是通用的，同时加入Sass的特色功能。此外，SCSS也支持大多数CSS hacks写法以及浏览器前缀写法。这种格式以.scss作为拓展名。
 - Sass,被称为缩进格式（indented Sass）通常简称“Sass”，是一种简化格式。它使用“缩进”代替“花括号”表示属性属于某个选择器，用“换行”代替“分号”分隔属性，很多人认为这样做比SCSS更容易阅读，书写也更快速。缩进格式也可以使用Sass的全部功能，只是与SCSS相比个别地方采取了不同的表达方式。
 
##3、css功能拓展（）
 - 嵌套规则：Sass允许将一套css样式嵌套进另一套样式中，内层的的样式将它外层的选择器作为父类选择器，例如：

```
#main p{
           color:#00ff00;
           width:97%;
           
           .redbox{
                  background-color:#ff0000;
              color:#000000;
           }
        }
```

编译为：

```
    #main p{
       color:#00ffid00;
       width:97%;
       #main p .redbox{
          background-color:#ff0000;
          color:#000000;
       }
    }

```

嵌套功能避免了重复输入父选择器，而且令复杂的CSS结构更易于管理。
```
    #main{ 
        width:97%;
        
        p,div{
          font-size:2em;
          a{
             font-weight:bold;
          }
         }
          pre{
             font-size:3em;
        }
    }
```

编译为：

```
    #main{
       width:97%;
       }
    #main p,#main div{
       font-size:2em;
    }
    #main p a,#main div a{
       font-weight:bold;
    } 
    #main pre{
       font-size:3em;
    }
```

 - 父选择器
 在嵌套CSS规则时，有时也需要直接使用嵌套外层的父选择器，例如，当给某个元素设定hover样式时，或者当body元素有某个classname时，可以用&代表嵌套规则外层的父选择器。

```
    a{
       font-weight:bold;
       text-decoration:none;
       &:hover{
         text-decoration:underline;
       }
       body.firefox &{
         font-weight:normal;
       }
    }
```

编译为

```
   a{
       font-weight:bold;
       text-decoration:none;
       }
       a:hover{
         lintext-decoration:underline;
       }
      body.firefox a{
         font-weight:normal;
      }
   
```
    
编译后的CSS文件中&将被替换成嵌套外层的父选择器，如果含有多层嵌套，最外层的父选择器会一层一层向下传递；

```
    #main{
       color: black;
       a{
         font-weight:bold;
         &:hover{
            color:red;
         }
       }
    }
```

编译为：

```
    #main {
       color:black;
    }
    #main a{
       font-weight:bold;
    }
    #main a:hover{
       color:red;
    }
```   

&必须作为选择器的第一个字符。其后可以跟随后缀生成复合的选择器，例如：

```
#main{
  color:black;
  &-sidebar{
    border:1px solid;
  }
}
```

编译为：

```
#main{
   color:black;
   }
#main-sidebar{
   border:1px solid;
}
```
当父选择器含有不合适的后缀时，Sass将会报错。

 - 属性嵌套
 有些CSS属性遵循相同的命名空间（namespace）,比如：font-family,font-size,font-weight都以font作为属性的命名空间。为了便于管理这样的属性，同时也为了避免重复输入，Sass允许将属性嵌套在空间中，例如：

```
.funky{   
   font:{
      family:fantasy;
      size:30em;
      weight:bold;
   }
 }
```

编译为

```        
    .funky{
       font-family:fantasy;
       font-size:30em;
       font-weight:bold;
    }
```   

命名空间也可以包含自己的属性值，例如：

```
.funky{
   font:20px/24px{ //字体大小/行高
      family:fantasy;
      weight:bold;
   }
}
```
编译为：

```
    .funky{
       font:20px/24px;
       font-size:fantasy;
       font-weight:bold;
    }
```    

 - 占位符选择器%foo
 >Sass额外提供了一种特殊类型的选择器：占位符选择器（placeholder selector）.与常用的id与class选择器写法相似，只是#或.替换成了%。必须通过@extend指令调用。

 - 注释/* */与//
 Sass支持标准的CSS多行注释/* */,以及单行注释//，前者会被完整输出到编译后的CSS文件中，而后者则不会，

 - 变量
 SassScript最普遍的用法就是变量吧，变量以美元符号开头，赋值方法与CSS属性的写法一样。

```
$width:5em;
```
直接使用即调用变量：

```
    #main{
       width:$width;
    }
```    
变量支持块级作用域，嵌套规则内定义的变量只能在嵌套规则内使用（局部变量），不在嵌套规则内定义的变量则可在任何地方使用（全局变量）。将局部变量转换为全局变量可以添加!global声明：

```
    #main{
       $width:5em !global;
       width:$width;
    }
    #sidebar{
       width:$width;
    }
```

编译为：

```
    #main{
       width:5em;
    }
    #sidebar{
       width:5em;
    }
```

