* [Overview](#overview)
* [Contiguous Datatypes](#contiguous)
* [Duplicated Datatypes](#duplicated)
* [Resized Datatypes](#resized)
* [Vector Datatypes](#vector)
* [Hvector Datatypes](#hvector)
* [Block Indexed Datatypes](#block-indexed)
* [Block Hindexed Datatypes](#block-hindexed)
* [Indexed Datatypes](#indexed)
* [Hindexed Datatypes](#hindexed)
* [Struct Datatypes](#struct)
* [Subarray Datatypes](#subarray)

# Overview
This page describes the APIs provided by Yaksa to create datatypes. Similarly to MPI datatypes, Yaksa defines native (or builtin) datatypes as well as derived datatypes. Native datatypes are basic building blocks that Yaksa can use to construct more complex data layout representations for user buffers. A list of some of these native datatypes follows:

```
• YAKSA_TYPE__CHAR  :  equivalent to MPI_CHAR
• YAKSA_TYPE__INT   :  equivalent to MPI_INT
• YAKSA_TYPE__INT16 :  equivalent to MPI_INT16_T
• YAKSA_TYPE__INT32 :  equivalent to MPI_INT32_T
• YAKSA_TYPE__UINT16:  equivalent to MPI_UINT16_T
• YAKSA_TYPE__UINT32:  equivalent to MPI_UINT32_T
• YAKSA_TYPE__FLOAT :  equivalent to MPI_FLOAT
• YAKSA_TYPE__DOUBLE:  equivalent to MPI_DOUBLE
• ...
```

Native datatypes can be used to build arbitrarily complex data layout representations using Yaksa derived datatypes. A full list of supported derived datatypes follows:

```
• Contiguous    :  describes a contiguous range of user supplied datatype elements
• Duplicated    :  duplicates another datatype (either native or derived)
• Resized       :  describes a resized version of an existing derived datatype
• Vector        :  describes a fixed stride pattern of fixed sized data blocks
• Hvector       :  same as Vector but expresses stride in bytes instead of datatype units
• Block Indexed :  describes displacements (start of each block) of fixed size data blocks
• Block Hindexed:  same as Block Indexed but expresses displacements in bytes instead of datatype units
• Indexed       :  described displacements of variable size data blocks
• Hindexed      :  same as Indexed but expresses displacements in bytes instead of datatype units 
• Struct        :  
• Subarray      :
```

In the rest of this page we describe at length every derived datatype create interface.

# Contiguous
The following interface is used to create a contiguous datatype with Yaksa:

```
yaksa_create_contig(int count, yaksa_type_t oldtype, yaksa_type_t * newtype)
```

The interface takes an `oldtype` argument (in many cases this is a native datatype such as `YAKSA_TYPE__INT`, but any datatype is allowed), a `count` argument (how many `oldtype` elements will be in the constructed datatype), and returns a `newtype` argument pointing to the newly constructed type. 

To be noted that this API (like `MPI_Type_contiguous`) creates datatypes that are contiguous at the `oldtype` granularity. This means that `newtype` does not necessarily describe a contiguous range of bytes in the buffer, just a contiguous range of `oldtype` elements, whatever `oldtype` is.

# Duplicated
The following interface is used to create a datatype starting from an existing one (or duplicate it) with Yaksa:

```
yaksa_create_dup(yaksa_type_t oldtype, yaksa_type_t *newtype)
```

The interface takes an `oldtype` argument and returns a `newtype` argument pointing the the newly constructed type. This is an exact copy of `oldtype` (i.e. it describes the same data layout) and can be used independently.

# Resized
The following interface is used to create a resized datatype with Yaksa:

```
yaksa_create_resized(yaksa_type_t oldtype, intptr_t lb, uintptr_t extent, yaksa_type_t *newtype)
```

# Vector
The following interface is used to create a vector datatype with Yaksa:

```
yaksa_create_vector(int count, int blocklength, int stride, yaksa_type_t oldtype, yaksa_type_t *newtype)
```

The interfaces takes a `count` argument representing the number of blocks in the vector, a `blocklength` argument representing the length of each block, a `stride` argument representing the distance (in `oldtype` units) between the starts of two consecutive blocks, a `oldtype` argument representing the type of each element in the buffer, and returns a `newtype` argument pointing to the newly constructed type.

# Hvector
The following interface is used to create an hvector datatype with Yaksa:

```
yaksa_create_hvector(int count, int blocklength, intptr_t stride, yaksa_type_t oldtype, yaksa_type_t *newtype)
```

The interfaces takes a `count` argument representing the number of blocks in the vector, a `blocklength` argument representing the length of each block, a `stride` argument representing the distance (in bytes) between the starts of two consecutive blocks, a `oldtype` argument representing the type of each element in the buffer, and returns a `newtype` argument pointing to the newly constructed type.


# Block Indexed
The following interface is used to create a block indexed datatype with Yaksa:

```
yaksa_create_indexed_block(int count, int blocklength, const int *array_of_displacements, yaksa_type_t oldtype, yaksa_type_t *newtype)
```

# Block Hindexed
The following interface is used to create a block hindexed datatype with Yaksa:

```
yaksa_create_hindexed_block(int count, int blocklength, const intptr_t *array_of_displacements, yaksa_type_t oldtype, yaksa_type_t *newtype)
```

# Indexed
The following interface is used to create an indexed datatype with Yaksa:

```
yaksa_create_indexed(int count, const int array_of_blocklengths, const int *array_of_displacements, yaksa_type_t oldtype, yaksa_type_t *newtype)
```

# Hindexed
The following interface is used to create an hindexed datatype with Yaksa:

```
yaksa_create_hindexed(int count, const int array_of_blocklengths, const intptr_t *array_of_displacements, yaksa_type_t oldtype, yaksa_type_t *newtype)
```

# Struct
The following interface is used to create a struct datatype with Yaksa:

```
yaksa_create_struct(int count, const int *array_of_blocklength, const intptr_t *array_of_displacements, const yaksa_type_t *array_of_types, yaksa_type_t *newtype)
```

# Subarray
The following interface is used to create a subarray datatype with Yaksa:

```
yaksa_create_subarray(int ndims, const int *array_of_sizes, const int *array_of_subsizes, const int *array_of_starts, yaksa_subarray_order_e order, yaksa_type_t oldtype, yaksa_type_t *newtype)
```
