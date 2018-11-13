---
先看一段代码：
```
 public static <T extends Comparable<? super T>> void sort
```


```
        if (length < INSERTIONSORT_THRESHOLD) {
            for (int i=low; i<high; i++)
                for (int j=i; j>low &&
                         ((Comparable) dest[j-1]).compareTo(dest[j])>0; j--)
                    swap(dest, j, j-1);
            return;
        }
```

这是```Collections.sort();```中的一段代码,可以看见:

- 想要使用集合工具中自带的```sort()```方法，只用实现```Comparable```接口。
- 在集合进行排序的时候，使用的是compareTo方法，也就是说，我们实现的值类，只要实现```Comparable```接口，重载compareTo方法即可。


---
在```java.util``` 中，还有一个```Comparator<T>```接口方法，不过这个接口方法是对compareTo的另外一层包装。   

**思考：** 既然有了```Comparable```接口了，为什么还需要```Comparator<T>```呢？    
其实仔细看看可以发现：```Comparable```是类自身需要实现的，让自身具有可比较性。而```Comparator<T>```是一个外部比较器，使用```Comparator<T>```可以让没有实现```Comparable```的类也能够使用类似```Collections.sort()```方法。


1.实现```Comparable```接口需要遵循的通用约定：

- 实现类必须确保所有的```x```,和```y```都满足```sgn(x.compareTo(y))==-sgn(y.compareTo(x))```。(这意味着当且仅当```y.compareTo(x)```抛出异常的时候，```x.compareTo(y)```也必须抛出异常。
- 实现类必须确保该关系是可传递的：```x.compareTo(y)>0&&y.compareTo(z)>0)```意味着```x.compareTo(z)>0```。
- 最后，对于所有的```z```,实现类必须确保```x.compareTo(y)==0```意味着```sgn(x.compareTo(z))==sgn(y.compareTo(z))```
- 强烈推荐```(x.compareTo(y)==0)==(x.equals(y))```，但不是必须的。一般来说，任何实现了```Comparable```接口的类违反了这个条件都应该清楚的在接口注释和文档中说明。（只是推荐，但不是必须）


简单来说：就是**对称性**，**传递性**，**自反性**。

这里多说一点：
这几个性质对于派生类来说，都很容易出现问题，如果一个派生类增加了一个新的属性。那么
```
父类.compareTo(子类)可能==0
子类.compareTo(父类)可能==1
```
引起这个问题的原因就是子类多出来的属性。
解决方法和第十条equals解决方法一样：   

**不使用继承，将父类作为一个属性，注入到另外的类中**


2.类实现```comparable```接口的时候，对于属性可以调用属性的```compareTo```接口，若属性没有实现```Compareable```可以使用```Comparator```方法。

3.使用```Comparator```为了性能优化，可以使用Java的静态导入。
比如：
```
private static final Comparator<PhoneNumber> COMPARATOR =
        comparingInt((PhoneNumber pn) -> pn.areaCode)
          .thenComparingInt(pn -> pn.prefix)
          .thenComparingInt(pn -> pn.lineNum);

public int compareTo(PhoneNumber pn) {
    return COMPARATOR.compare(this, pn);
}
```

4.尽量不要使用```">"```,```"<"```来实现```compareTo```，这样表示冗长并且容易出错，可以使用包装类的比较方法。

5.禁止使用两个值之间的差值进行判断大小，容易出现整数最大长度溢出和IEEE 754浮点计算失真。

