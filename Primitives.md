The Primitive struct is a wrapper type for all the basic C-types.
The purpose of the Primitive struct is to allow different data structures to work with data in a more abstract way.
An added bonus is that storing a value as a reference is less cumbersome using Primitives.

```c
typedef struct _Primitive
{
    PrimType type;
    PrimValue value;
} Primitive;
```

Currently, the Primitive struct consists of PrimType type and a PrimValue value.
The PrimType contains the different basic C types.
```c
typedef enum _PrimType 
{
    CHAR,
    STRING,
    INT,
    LONG,
    FLOAT,
    DOUBLE,
    REFERENCE
} PrimType;
```
Note, that this includes the Reference type, which means that a primitive can contain a void pointer.
This is useful for storing references to structs or unions.