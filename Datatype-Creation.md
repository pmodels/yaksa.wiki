* [Overview](#overview)
* [API](#api)
  * [yaksa_create_contig](#yaksa_create_contig)
  * [yaksa_create_dup](#yaksa_create_dup)
  * [yaksa_create_resized](#yaksa_create_resized)
  * [yaksa_create_vector](#yaksa_create_vector)
  * [yaksa_create_hvector](#yaksa_create_hvector)
  * [yaksa_create_indexed_block](#yaksa_create_indexed_block)
  * [yaksa_create_hindexed_block](#yaksa_create_hindexed_block)
  * [yaksa_create_indexed](#yaksa_create_indexed)
  * [yaksa_create_hindexed](#yaksa_create_hindexed)
  * [yaksa_create_struct](#yaksa_create_struct)
  * [yaksa_create_subarray](#yaksa_create_subarray)
  * [yaksa_free](#yaksa_free)
* [Examples](#examples)
  * [Contig Layout](#contig-layout)
  * [Dup Layout](#dup-layout)
  * [Vector Layout](#vector-layout)
  * [Hvector Layout](#hvector-layout)
  * [Indexed Block Layout](#indexed-block-layout)
  * [Hindexed Block Layout](#hindexed-block-layout)
  * [Indexed Layout](#indexed-layout)
  * [Hindexed Layout](#hindexed-layout)
  * [Struct Layout](#struct-layout)
  * [Subarray Layout](#subarray-layout)
  * [Resized Layout](#resized-layout)

# Overview
This page describes the APIs provided by Yaksa to create datatypes. Similarly to MPI datatypes, Yaksa defines native (or builtin) datatypes as well as derived datatypes. Native datatypes are basic building blocks that Yaksa can use to construct arbitrarily complex data layout representations using Yaksa derived datatypes.

# API
## yaksa_create_contig()
```c
int yaksa_create_contig(int count, yaksa_type_t oldtype, yaksa_type_t *newtype)
```

* Creates a contig layout.
* Parameters
  * [in] `count`: number of elements of the old type
  * [in] `oldtype`: base datatype forming each element in the contig
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_dup()
```c
int yaksa_create_dup(yaksa_type_t oldtype, yaksa_type_t *newtype)
```

* Create a copy of the old datatype
* Parameters
  * [in] `oldtype`: base datatype being dup'ed
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_resized()
```c
int yaksa_create_resized(yaksa_type_t oldtype, intptr_t lb, uintptr_t extent,
                         yaksa_type_t *newtype)
```

* Create a resized layout with updated lower bound and extent
* Parameters
  * [in] `oldtype`: base datatype forming each element in new type
  * [in] `lb`: new lower bound to use
  * [in] `extent`: new extent to use
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_vector()
```c
int yaksa_create_vector(int count, int blocklength, int stride, yaksa_type_t oldtype,
                        yaksa_type_t *newtype)
```

* Create a vector layout
* Parameters
  * [in] `count`: number of blocks in the vector
  * [in] `blocklength`: length of each block
  * [in] `stride`: increment from the start of one block to another (represented in terms of the count of `oldtype`)
  * [in] `oldtype`: base datatype forming each element in new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_hvector()
```c
int yaksa_create_hvector(int count, int blocklength, intptr_t stride, 
                         yaksa_type_t oldtype, yaksa_type_t *newtype)
```
* Create a hvector layout
* Parameters
  * [in] `count`: number of blocks in the vector
  * [in] `blocklength`: length of each block
  * [in] `stride`: increment from the start of one block to another (represented in bytes)
  * [in] `oldtype`: base datatype forming each element in new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_indexed_block()
```c
int yaksa_create_indexed_block(int count, int blocklength, 
                               const int *array_of_displacements,
                               yaksa_type_t oldtype, yaksa_type_t *newtype)
```

* Create a block-indexed layout
* Parameters
  * [in] `count`: number of blocks in the new type
  * [in] `blocklength`: length of each block
  * [in] `array_of_displacements`: starting offset to each block (represented in terms of the count of `oldtype`)
  * [in] `oldtype`: base datatype forming each element in the new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_hindexed_block()
```c
int yaksa_create_hindexed_block(int count, int blocklength, 
                                const intptr_t *array_of_displacements, 
                                yaksa_type_t oldtype, yaksa_type_t *newtype)
```
* Create a block-hindexed layout
* Parameters
  * [in] `count`: number of blocks in the new type
  * [in] `blocklength`: length of each block
  * [in] `array_of_displacements`: starting offset to each block (represented in bytes)
  * [in] `oldtype`: base datatype forming each element in the new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_indexed()
```c
int yaksa_create_indexed(int count, const int array_of_blocklengths, 
                         const int *array_of_displacements, yaksa_type_t oldtype, 
                         yaksa_type_t *newtype)
```

* Create an indexed layout
* Parameters
  * [in] `count`: number of blocks int he new type
  * [in] `array_of_blocklengths`: array of lengths of each block
  * [in] `array_of_displacements`: starting offset to each block (represented in terms of the count of `oldtype`)
  * [in] `oldtype`: base datatype forming each element in the new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_hindexed()
```c
int yaksa_create_hindexed(int count, const int array_of_blocklengths, 
                          const intptr_t *array_of_displacements, 
                          yaksa_type_t oldtype, yaksa_type_t *newtype)
```

* Create an hindexed layout
* Parameters
  * [in] `count`: number of blocks int he new type
  * [in] `array_of_blocklengths`: array of lengths of each block
  * [in] `array_of_displacements`: starting offset to each block (represented in bytes)
  * [in] `oldtype`: base datatype forming each element in the new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_struct()
```c
int yaksa_create_struct(int count, const int *array_of_blocklengths, 
                        const intptr_t *array_of_displacements, 
                        const yaksa_type_t *array_of_types, 
                        yaksa_type_t *newtype)
```

* Create a struct layout
* Parameters
  * [in] `count`: number of blocks in the new type
  * [in] `array_of_blocklengths`: array of lengths of each block
  * [in] `array_of_displacements`: starting offset to each block
  * [in] `array_of_types`: array of base datatypes forming each element in the new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_create_subarray()
```c
int yaksa_create_subarray(int ndims, const int *array_of_sizes, 
                          const int *array_of_subsizes, 
                          const int *array_of_starts,
                          yaksa_subarray_order_e order, 
                          yaksa_type_t oldtype, yaksa_type_t *newtype)
```

* Create a subarray layout
* Parameters
  * [in] `ndims`: number of dimensions in the array
  * [in] `array_of_sizes`: dimension sizes of the entire array
  * [in] `array_of_subsizes`: dimension sizes of the subarray
  * [in] `array_of_starts`: start location ("corner representing the start") of the subarray
  * [in] `order`: data layout order (C or Fortran)
  * [in] `oldtype`: base datatype forming each element of the new type
  * [out] `newtype`: final generated type
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_free()
```c
int yaksa_free(yaksa_type_t type)
```

* Free datatype
* Parameters
  * [in] `type`: the datatype being freed
* Return values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

# Examples
This section provides practical examples on how to create new data layouts using Yaksa APIs described in previous section. Simple examples are provided for each API separately but at the end of the section we also provide some more practical real use case in which multiple APIs might be used to create the desired layout.

## Contig Layout
The following example showcases use the `yaksa_create_vector` API to create a new contig layout.

```c
#include <yaksa.h>

int main()
{
    int rc = YAKSA_SUCCESS;
    yaksa_type_t contig;

    yaksa_init(); /* before any yaksa API is called the library
                     must be initialized */

    rc = yaksa_create_contig(4, YAKSA_TYPE__INT, &contig);
    assert(rc == YAKSA_SUCCESS);

    yaksa_free(contig);

    yaksa_finalize();
    return 0;
}
```
The code snippet creates a new contig layout containing 4 signed integer elements.

## Dup Layout

## Vector Layout
The following example showcases use the `yaksa_create_vector` API to create a new vector layout.

```c
#include <yaksa.h>

int main()
{
    int rc = YAKSA_SUCCESS;
    yaksa_type_t contig;
    yaksa_type_t vector;
    yaksa_type_t vector_contig;

    yaksa_init(); /* before any yaksa API is called the library
                     must be initialized */

    rc = yaksa_create_vector(4, 2, 8, YAKSA_TYPE__INT, &vector);
    assert(rc == YAKSA_SUCCESS);

    rc = yaksa_create_contig(2, YAKSA_TYPE__INT, &contig);
    assert(rc == YAKSA_SUCCESS);

    rc = yaksa_create_vector(4, 1, 4, contig, &vector_contig);
    assert(rc == YAKSA_SUCCESS);

    yaksa_free(vector);
    yaksa_free(contig);
    yaksa_free(vector_contig);

    yaksa_finalize();
    return 0;
}
```

The created vector layout contains 4 blocks, each made of 2 signed integer elements and with a distance between the first elements of two consecutive blocks of 8 signed integers. There are different ways of creating this layout. In the code we show two: The first creates the `vector` type, the second creates `vector_contig`. In this case the vector is constructed starting from a contig type (`contig`) containing 2 signed integers.

## Hvector Layout

## Indexed Block Layout

## Hindexed Block Layout

## Indexed Layout

## Hindexed Layout

## Struct Layout

## Subarray Layout

## Resized Layout