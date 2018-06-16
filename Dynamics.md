The Dynamic struct is a wrapper type for all the basic C-types.
The purpose of the Dynamic struct is to allow different data structures to work with data in a more abstract way.
An added bonus is that storing a value as a reference is less cumbersome using Dynamics.

```c
typedef struct _Dynamic
{
    DynType type;
    DynValue value;
} Dynamic;
```

Currently, the Dynamic struct consists of DynType and a DynValue value.
The DynType contains the different basic C types.
```c
typedef enum _DynType 
{
    BOOL,
    CHAR,
    STRING,
    INT,
    LONG,
    FLOAT,
    DOUBLE,
    REFERENCE
} DynType;
```
Note, that this includes the Reference type, which means that a primitive can contain a void pointer.
This is useful for storing references to structs or unions.