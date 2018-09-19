# Introduction to my code



### I - code part

This code is completely implemented in `template` . There're several benifits of using `template` technique.

- decouple the implement of each parts.

- performance.

- easy to extend new features without touching any existing code.
- easy to use for advanced user

##### Decouple the implement of  each part

Since the code written in `template` is implement independent, it decouples the strong relationship between different parts of the whole program. For example, if we have two classes `driver` and `car`

```c++
class driver {
    void drive(car) {
        /*operations on car*/
    }
    ...
}
class car{
    ...
}
```

The driver has a method/funciton `drive`, which takes a parameter of the type `car`. In the function of `drive` , there're some operations on the passed parameter`car`. 

If one day we have to modify the source code of the `car` due to some new feature requirement, all the operations in the function `drive` will be affected. Therefore, the two classes `drive` and `car` are strongly coupled. Strongly coupled classes have much higher possibility to create bugs, because any modification on each class will affect the validation of the other class. This becomes a severe problem as the project scale goes up. Any modification may lead lots of 'unexpected' changes in the rest part of the code.

The template technique solves this problem by *abstracting* the types.

```C++
template<typename Abstract_car>
class driver {
    void drive(Abstract_car) {
        /*operations on interfaces of type Car*/
    }
    ...
}
class car1{
    ...
}
class car2{
    ...
}
```

Now, the class  `driver` becomes a **template**(abstract) type, and the function `drive` becomes an *abstract* function, which takes a parameter of any  type of car. The only requirment of the type of `car` is that, it need to implement  the interfaces that is needed in the function of `drive`.

This is much different from the previous one. The previous example is a 'one-to-one' mapping, which means only ‘this driver’ can drive ’this car‘. If eather of them breaks down, we are done. However, after we abstract the type of car, the relation between them becomes a 'one-to-many ' mapping. This driver can drives lots of car(car1, car2...) only if it is a 'car'. The interfaces required in the function of `diver` defines what is a 'car'. Things become much better, if one car get broken, it won't affect how the `driver` drives a car, the driver can drive another car only if it is a 'car'. In this way, the two classes(`driver` and `car1`, `driver` and `car2`,...) becomes decoupled. The implement of the function `drive` doesn't depedend on the implement of `car1` nor `car2`, etc. Therefore, the modifications on eather of them won't affect the other.

The classes/types written in *template* describes the abstract relationship between classes/types instead of the relationship between two specific classes/types. Thus, any implement of two specific classes/types becomes totally decoupled.

##### Performance

There're other ways to achieve the 'decouple' described above.  Actually, this 'decouple' is part of the thoughts in OOP(Object-Oriented-Programming). The common way to achieve such a 'one-to-many' or 'many-to-many' relationship in all kinds of language is `dynamical dispatch`. For example, when we write some script language like `python`, we don't need to mark the type of the variables at all. This is because, all types will be automatically dispatched. However, `Dynamical dispatch` means, at **runtime**, the program will check which class/type is really refered. For example, only when a driver is going to drive a car, a car then is assigned to him/her. Since the `dispatch` happens at the 'runtime', we can imagine  that there're bulks of checks everywhere in the program is we try to achieve 'one-to-many'/'many-to-many' relationship to get decoupled. This hurts the performance a lot. Unfortunately, how to dispatch the types is totally determined by the programming language (i.e how a programming language works) that programers have no right to operate.

Different from the `dynamical dispath`, template dispatches the type at the **compile time**, which is called `static dispatch`. Since all dispath happens at **compile time**, there's no performance cost at **run time** at all. Thus, template is the ideal way to achieve the 'one-to-many'/'many-to-many' relationship to get decoupled with zero cost. More importantly, `static dispatch` is much much more friendly to **compiler optimization**. Modern compilers are very powerful to do oceans of automatic optimizations at compile time. Because the `static dispatch` happens at the **compile time**, all call relations between functions, type refering are determined, the compiler can analyze  context to do more optimizations. However, if the `dispatch` happens at **run time**, the compiler don't know the certain call relations at comiple time. So, lots of optimizations that need to analyze context cannot be applied.

##### Easy to extend new features without touching any existing code

Modifying a working code is totally a disaster. We never know how our modifications will affect the existing code. So the best way is 'don't touch it'. However, this is inavoidable if we have to add *new features* or implement *something new* based on existing code. The fact is that this  can be totally avoided or we can reduce the modifications on existing code furthest.

Just like what we did in decoupling to achieve 'one-to-many'/'many-to-many', if we decouple the relationship between codes and just describle the abstract relationship between all parts by using template, just like the `driver` can drive all kinds of `car`, everytime we want to add something new, we don't need to modify the abstract relationship between all parts in the code. When we want to drive a 'new car', we don't need to modify the code of 'how a driver drives a car'. The only thing we need to to is to write some code about the 'new car'. Only if the 'new car' is-a 'car', it can work well with the existing code. This is impossible if we describle the relationship between different parts of the code in 'one-to-one' relationship. Everytime we add a new car, we need to adjust the old code of the `driver` to drive such kind of new type of car, which may induce bulks of potential bugs.

##### Easy to use for advanced user

If we template everything in the whole program, then every part in the code can be customized without touching the rest parts of the code. More importanly, since all code 




