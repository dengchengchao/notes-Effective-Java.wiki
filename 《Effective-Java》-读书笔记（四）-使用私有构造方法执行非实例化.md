在许多时候，我们会写一个类，这个类只是用来提供一些静态方法或静态属性，就好像```C++```的函数一样，比如 ```java.lang.Math```,```java.util.Arrays```等，但是有时候这些类的用户可能会在无意思的情况下是构造函数生成一个这个类的对象，但是这个对象没有任何意义。

这样实例类（```utility classes```）原本不使用来实例化的，但是编译器会在没有显示提供构造函数的情况下提供一个公共的，无参的构造函数。为了避免这种情况，我们可以直接包含一个私有的构造方法来防止这种类的实例化：

    public class Arrays {
    
        // Suppresses default constructor, ensuring non-instantiability.
        private Arrays() {}
    }
    public final class Math {
    
        /**
         * Don't let anyone instantiate this class.
         */
        private Math() {}
    }
以上代码都是Java库里面的源代码，他们都是这样做的，所以将默认构造函数设置为私有化然后添加一条注释吧。

注：这种习惯有一个副作用，那就是阻止了类的子类化。原因和第一条使用静态工厂方法代替构造函数一样。