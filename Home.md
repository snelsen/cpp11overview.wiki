# Overview of C++11

Much of the material in this presentation is derived and extracted from Scott Meyers' book _Effective Modern C++_.  I highly recommend you get a copy and go through it.  He does a great job presenting the material in small and easily consumed pieces with a easy going manner. 

Additionally, my go-to sites for C++ information are:
* <http://cplusplus.com>
* <http://stackoverflow.com>
* <http://en.cppreference.com> 

## auto and decltype
Use auto to have the compiler deduce the type of a variable for you.

    auto someVar = someFunction();

`decltype` allows you to access the type of an object, and is usually used in templates where the return type is a dependent type of one of the template parameter types:

    decltype(someVar) anotherVar;

    template<typename Container, typename Index>
    auto authAndAccess(Container& c, Index i)
      -> decltype(c[i])
    {
       authenticateUser();
       return c[i];
    }

### `auto`'s type deduction rules
`auto` deduces its type using nearly the same mechanism as the template type deduction system. Many additional details here... the big difference between `auto` and template type deduction comes in the use of initializer lists.  One can now use initializer lists (i.e. {3, 8, 2.5, "foo"}) to initialize classes and structs.  In auto type deduction, the compiler assumes that braced values are an initializer list, but template type deduction doesn't.  In the case of mixed-type initializer lists, the compiler cannot determine what type to use and will reject the code.

### `decltype`'s type deduction rules
`decltype` works as you would expect, and will return an object or expression's type... mostly.  L-value expressions deduce as l-value references.

## R-value References and Move Semantics
L-values and their references are given this name because they are found on the *left* side of the '=' sign.  They have names and can be used as arguments to functions.

R-values and their references are found on the *right* side of the '=' sign and don't have names.  They are used to initialize l-values and are destructed at the end of the statement in which they are found.

    int fifteen = 10 + 5; 

In the preceding example, the variable `fifteen` is an l-value while the result of the expression `10 + 5` is an r-value.

C++11 introduced the ability to differentiate between the two types of values and references: 
* l-value reference:  `int&`
* r-value reference:  `int&&`

This ability to know when an argument is an r-value reference allows the programmer to specialize functions to take advantage of the difference between the reference types.  If the argument to a function were an r-value, instead of copying the data from a provided argument, the programmer can more efficiently *move* the data out of the argument and into its own storage.  The type of the argument must support move construction and move assignment, however.  The built-in types already support move mechanics, and it is simple to add them to custom classes.
* Move Constructor: `Foo(Foo&& rhs);`
* Move Assignment: `Foo& operator=(Foo&& rhs);`

### Special Member Function Generation
If needed, but not written, the compiler will generate:
* a default constructor: `Foo();` - when no other constructors are defined
* a destructor: `~Foo();` - 
* a copy constructor: `Foo(const Foo& rhs);`
* a copy assignment operator: `Foo& operator=(const Foo& rhs);`
You may have heard of "The Rule of Three."  If you define one of these three: the destructor, copy constructor, or copy assignment operator, then you should define all three.  This is to properly handle copy or destruction of a managed resource such as a file-handle or mutex lock.

C++11 adds two more:
* a move constructor: `Foo(Foo&& rhs);`
* a move assignment operator: `Foo& operator=(Foo&& rhs);`

Defining either either of the copy operations (or the destructor) will prevent automatic generation of the move operations.  The converse is also true.  Again, this is because if you need to handle the management of a resource for either a copy or move operation, then you have to handle it for the other.
If, for example, you define the destructor because it is intended to be a base class, you can use the `default` keyword to signify that the default generated functions for copy and move will do: 

    Foo(Foo&& rhs) = default;

## Lambda Expressions
Lambdas allow on-the-fly definition of functions and interface adaptations.  They are effectively function objects which have their own internal state.  They are defined using a statement like this:

    bool [](int val){ return val < 5; };

And can be used like this:

    find_if(intContainer.begin(), intContainer.end(),
            [](int val){ return val < 5; });

The square braces are the _capture_ clause.  Elements within these square braces can be though of as the arguments to the constructor for the object I'm creating. This allows access to elements _outside_ the immediate statement. '=' signifies pass by value and '&' signifies pass by reference.  In the example below, I'm passing `x` by value. 

    int x = 4;
    find_if(begin(intContainer), end(intContainer),
            [=x](int val){ return val < x; });

The rest of the lambda statement can be thought of as the declaration & definition of the `operator()()` for the lambda function object.  As you would expect from normal functions, between the parenthesis are the _parameters_, and between the curly braces is the _body_.

A return specification (`-> sometype`) may be made between the parameters and the body if the return type is `auto`:

    auto get55; = auto []() -> int { return 55; }

Lambdas cannot be templated in C++11, but can still be used within templates using `decltype`:

    template<typename T>
    T someSillyFunction(const T& t)
    {
       auto identity = [](decltype(t) t){ return t; };
       return identity(t);
    }

## Smart Pointers
### unique_ptr
Exclusive-ownership resource management

    auto upf = unique_ptr<Foo>(new Foo());

This class will handle deletion of the Foo pointer when it goes out of scope.  By default, it calls `delete` on the pointer, but if needed, you can pass in a function object that it will use instead.

    auto delFoo = ...
    auto upf = unique_ptr<Foo, decltype(delFoo)>(new Foo());

Due to its "unique" nature, unique_ptr has no copy mechanics, only move mechanics.

### shared_ptr
Shared-ownership resource management

shared_ptr uses a reference-count mechanic to know how many copies of the pointer have been created, and when to delete the pointer that it owns.  It also has the ability to specify a custom deletion function, however the function is *not* part of its type.

    auto spf = shared_ptr<Foo>(new Foo(), delFoo);

This allows objects of the same type to have different deletion functions. 

### weak_ptr
`weak_ptr` objects are generated from `shared_ptr` objects, and are effectively `shared_ptr` objects that can "dangle". They use a separate counter; therefore, don't *own* the pointer, so it could be deleted from underneath them.  Use `weak_ptr`'s `expired()` function to check if the pointer has been deleted, or `lock()` to generate a `shared_ptr` which can be used safely.
One use of `weak_ptr` is for a child object to have access to its parent without creating a circular reference as would result from use of a `shared_ptr`.

### Use `make_shared()` and `make_unique()` instead of `new`
This prevents memory leaks in case the program is interrupted between the call to `new` and passing the pointer to the constructor for `shared_ptr` or `unique_ptr`.
`make_unique` is only in C++14, but is trivial to write:

    template<typename T, typename... Ts>
    std::unique_ptr<T> make_unique(Ts&&... params)
    {
       return std::unique_ptr<T>(new T(std::forward<Ts>(params)...));
    }