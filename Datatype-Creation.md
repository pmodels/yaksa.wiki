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
* YAKSA_TYPE__CHAR  :  equivalent to MPI_CHAR
* YAKSA_TYPE__INT   :  equivalent to MPI_INT
* YAKSA_TYPE__INT16 :  equivalent to MPI_INT16_T
* YAKSA_TYPE__INT32 :  equivalent to MPI_INT32_T
* YAKSA_TYPE__UINT16:  equivalent to MPI_UINT16_T
* YAKSA_TYPE__UINT32:  equivalent to MPI_UINT32_T
* YAKSA_TYPE__FLOAT :  equivalent to MPI_FLOAT
* YAKSA_TYPE__DOUBLE:  equivalent to MPI_DOUBLE
* ...
```

Native datatypes can be used to build arbitrarily complex data layout representations using Yaksa derived datatypes. A full list of supported derived datatypes follows:

```
* Contiguous    :  describes a contiguous range of user supplied datatype elements in a buffer
* Duplicated    :  duplicates another datatype (either native or derived)
* Resized       :  describes a resized version of an existing derived datatype
* Vector        :  describes a fixed stride pattern of fixed sized data blocks
* Hvector       :  same as Vector but expresses stride in bytes instead of datatype units
* Block Indexed :  describes displacements (start of each block) of fixed size data blocks
* Block Hindexed:  same as Block Indexed but expresses displacements in bytes instead of datatype units
* Indexed       :  described displacements of variable size data blocks
* Hindexed      :  same as Indexed but expresses displacements in bytes instead of datatype units 
* Struct        :  
* Subarray      :
```

In the rest of this page we describe at length every derived datatype create interface.

# Contiguous
The following interface is used to create a new contiguous datatype with Yaksa:

```
yaksa_create_contig(int count, yaksa_type_t oldtype, yaksa_type_t * newtype)
```

The interface takes an `oldtype` argument (in many cases this is a native datatype such as `YAKSA_TYPE__INT`, but any datatype is allowed), a `count` argument (how many `oldtype` elements will be in the constructed datatype), and returns a `newtype` argument pointing to the newly constructed type. 

To be noted that this API (like `MPI_Type_contiguous`) creates datatypes that are contiguous at the `oldtype` granularity. This means that `newtype` does not necessarily describe a contiguous range of bytes in the buffer, just a contiguous range of `oldtype` elements, whatever `oldtype` is.

# Duplicated
The following interface is used to create a new datatype starting from an existing one (or duplicate it) with Yaksa:

```
yaksa_create_dup(yaksa_type_t oldtype, yaksa_type_t *newtype)
```

The interface takes an `oldtype` argument and returns a `newtype` argument pointing the the newly constructed type. This is an exact copy of `oldtype` (i.e. it describes the same data layout) and can be used independently.

# Resized

# Vector

# Hvector

# Block Indexed

# Block Hindexed

# Indexed

# Hindexed

# Struct

# Subarray