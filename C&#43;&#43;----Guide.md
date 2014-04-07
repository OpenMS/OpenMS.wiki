This file contains general C++ guidelines that are not OpenMS-specific.

##The 'using' directive

For .h files it is strictly forbidden to use using namespace OpenMS;, using namespace std; or similar. This may cause name clashes (see 'Effective C++').

In .C files you should not import complete namespaces to the scope either. Instead, introduce individual symbols to the scope where you need them. E.g. you would write using std::vector; instead of using namespace std;. This immediately gives a hint to where the symbol is defined as well.

##UInt is not Size!

Whenever working with STL types (especially vectors), assign the return value of a .size() operation to the OpenMS type Size, which is defined as follows

```cpp
// OpenMS/include/CONCEPT/Types.h
typedef size_t Size;
```

The correct usage is:

    std::vector<String> myVec;
    myVec.push_back("hello");
    for (Size i=0; i<myVec.size(); ++i)
    {
      std::cout << "Index: " << i << " Value: " << myVec[i] << std::endl;
    }

Particularly do not use UInt as substitute for Size! Even though UInt and Size are equivalent on prominent 32bit systems, they are usually different types on 64bit systems, where UInt is 32bit, whereas Size is 64bit depending on the platform. Using UInt leads to warnings (at best) and might even break your code!

Size is an unsigned type! If you need a signed type (e.g. when comparing length of vectors) use SignedSize (also defined in types.h)
Use SignedSize if you require loop variables with negative values:

    std::vector<String> myVec;
    myVec.push_back("hello");
    for (SignedSize i=0; i<(SignedSize)myVec.size() - 1; ++i)
    // never use Size here, because if myVec.size()==0 then Size x = 0 - 1; gives some really BIG number!
    {
      std::cout << "Index: " << i << " Value: " << myVec[i] << std::endl;
    }

##Math functions

Using GCC a lot of common math functions are available (e.g. trunc(), round(), log2(), isnan() or isinf() etc). However, this is not required by the C++Standard, so Microsoft decided not to include them. You will break the windows port of OpenMS if you use them!
You can rely on ceil() and floor() to exist everywhere (

    #include cmath 
). If you are not sure whats available try http://www.cplusplus.com/ or for VisualStudio specific problems: MSDN (http://msdn.microsoft.com/en-us/visualc/default.aspx).

round()

OpenMS provides a Math::round() function for convenience (see MATH/MISC/MathFunctions.h).

isnan(), isinf()

Use the boost library for those. You need to include

    #include <boost/math/special_functions/fpclassify.hpp> 
Then use

    boost::math::isinf(myNumber) and boost::math::isnan(myNumber).

log()

Windows does not support log2(), so use log(x)/log(2) instead.