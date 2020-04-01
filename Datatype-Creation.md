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
  * [Hvector Layout](#hvector-layout)
  * [Hindexed Block Layout](#hindexed-block-layout)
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
This section provides some practical example on how to create new data layouts using the Yaksa APIs described in the previous section. Simple examples are provided for each API. At the end of the section we also provide some real (more articulated) use case in which multiple APIs are being used to create the desired layouts.

## Contig Layout
The following example showcases the use `yaksa_create_contig` API to create a new contig layout.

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

## Hvector Layout
The following example showcases the use `yaksa_create_hvector` API to create a new hvector layout.

```c
#include <yaksa.h>

int main()
{
    int rc = YAKSA_SUCCESS;
    yaksa_type_t hvector;

    yaksa_init(); /* before any yaksa API is called the library
                     must be initialized */

    rc = yaksa_create_hvector(4, 2, sizeof(int) * 4, YAKSA_TYPE__INT, &hvector);
    assert(rc == YAKSA_SUCCESS);

    yaksa_free(hvector);

    yaksa_finalize();
    return 0;
}
```

The created hvector layout contains 4 blocks, each made of 2 signed integer elements and with a distance between the first elements of two consecutive blocks of 4 signed integers (or 16 bytes). The same layout can also be obtained using `yaksa_create_vector` by replacing the number of bytes in the stride with the number of signed integer elements (i.e. 4).

## Hindexed Block Layout
The following example showcases the use `yaksa_create_hindexed_block` API to create a new hindexed block layout.

```c
#include <yaksa.h>

int main()
{
    int rc = YAKSA_SUCCESS;
    yaksa_type_t hindx_block;
    intptr_t array_of_dispacements[4] = {
        0, sizeof(int) * 5, sizeof(int) * 8, sizeof(int) * 12};

    yaksa_init(); /* before any yaksa API is called the library
                     must be initialized */

    rc = yaksa_create_hindexed_block(4, 2, array_of_displacements, YAKSA_TYPE__INT,
                                     &hindx_block);
    assert(rc == YAKSA_SUCCESS);

    yaksa_free(hindx_block);

    yaksa_finalize();
    return 0;
}
```

The created hindexed block layout contains 4 blocks, each made of 2 signed integer elements and with a distance from the first elements in the buffer of, respectively, 0, 20, 32, and 48 bytes (as indicated by the values in the displacement array). The same layout can also be obtained using `yaksa_create_indexed_block` by replacing the number of bytes in the displacement array with the number of signed integer elements (i.e. 0, 5, 8, and 12).

## Hindexed Layout
The following example showcases the use `yaksa_create_hindexed` API to create a new hindexed layout.

```c
#include <yaksa.h>

int main()
{
    int rc = YAKSA_SUCCESS;
    yaksa_type_t hindexed;
    int array_of_blocklengths[4] = {
        3, 2, 1, 2};
    intptr_t array_of_dispacements[4] = {
        0, sizeof(int) * 5, sizeof(int) * 9, sizeof(int) * 12};

    yaksa_init(); /* before any yaksa API is called the library
                     must be initialized */

    rc = yaksa_create_hindexed(4, array_of_blocklengths, array_of_displacements, 
                               YAKSA_TYPE__INT, &hindexed);
    assert(rc == YAKSA_SUCCESS);

    yaksa_free(hindexed);

    yaksa_finalize();
    return 0;
}
```

The created hindexed layout contains 4 blocks, each with, respectively, 3, 2, 1 and 2 signed integer elements, and with a distance from the first elements in the buffer of, respectively, 0, 20, 36, and 48 bytes (as indicated by the values in the displacement array). The same layout can also be obtained using `yaksa_create_indexed` by replacing the number of bytes in the displacement array with the number of signed integer elements (i.e. 0, 5, 9, and 12).

## Struct Layout
The following example showcases the use `yaksa_create_struct` API to create a new struct layout.

```c
#include <yaksa.h>

int main()
{
    int rc = YAKSA_SUCCESS;
    yaksa_type_t str;
    yaksa_type_t array_of_types[4] = {
        YAKSA_TYPE__INT16, YAKSA_TYPE__INT, YAKSA_TYPE__LONG, YAKSA_TYPE__LONG_DOUBLE};
    int array_of_blocklengths[4] = {
        6, 3, 2, 1};
    intptr_t array_of_dispacements[4] = {
        0,
        (sizeof(int16_t) * 6),
        (sizeof(int16_t) * 6) + (sizeof(int) * 3),
        (sizeof(int16_t) * 6) + (sizeof(int) * 3) + (sizeof(long) * 2)};

    yaksa_init(); /* before any yaksa API is called the library
                     must be initialized */

    rc = yaksa_create_struct(4, array_of_blocklengths, array_of_displacements, 
                             array_of_types, &str);
    assert(rc == YAKSA_SUCCESS);

    yaksa_free(str);

    yaksa_finalize();
    return 0;
}
```

The created struct layout describes to the following C structure

```c
struct {
    int16_t     a[6];
    int         b[3];
    long        c[2];
    long double d;
}
```

## Subarray Layout

## Resized Layout
The resized layout is useful in cases in which the ordering of blocks within the buffer needs to be changed, for example when these are processed by a pack or unpack function. So far all the `yaksa_create_xxx` interfaces that have been discussed create layouts in which blocks are organized by increasing offset. Thus, in a vector datatype as the one described in the previous [example](#hvector-layout) the offsets of the blocks follow a total order relationship.

One example in which `yaksa_create_resized` can be used is to change the layout of a square matrix from, say, row-major to column-major order. Consider the following square matrix as an example. 

```c
 1  2  3  4  5  6  7  8
 9 10 11 12 13 14 15 16
17 18 19 20 21 22 23 24
25 26 27 28 29 30 31 32
33 34 35 36 37 38 39 40
41 42 43 44 45 46 47 48
49 50 51 52 53 54 55 56
57 58 59 60 61 62 63 64
```
In a C program this is organized in memory using a row-major layout, meaning that all the elements in a row are contiguous in memory while elements in a column are non-contiguous. A column-major representation of the same square matrix can be achieved using a resized vector layout and a contiguous layout as follows:

```c
yaksa_type_t vector;
yaksa_type_t vector_resized;
yaksa_type_t col_maj;

/* create a column layout for elements in the square matrix. The layout
 * has 8 blocks (as the # of elements in a column), 1 element per block
 * (the element at each row in a column) and each block is distanced from
 * the predecessor block by 8 elements (the # of elements in a row) */   
yaksa_create_vector(8, 1, 8, YAKSA_TYPE__INT, &vector);

/* change the extent of the datatype from 228 to 4 bytes so that the 
 * first element of a column starts after the first element in the 
 * previous instead of the last and leave the lower bound unchanged */
yaksa_create_resized(vector, 0, sizeof(int), &vector_resized);

/* create a column major layout by lining up a number of resized
 * column layouts equal to the number of columns (i.e. 8) */
yaksa_create_contig(8, vector_resized, &col_maj);
```

In Yaksa the datatype lower bound (lb) and extent define the offset (beginning) of the first element of the layout inside the user buffer and how many bytes this covers from beginning to end (including holes), respectively. Similarly to MPI, datatypes have two values for each of these: one immutable and one mutable. `true_lb` and `true_extent` are immutable (are not affected by `yaksa_create_resized`). `lb` and `extent` are mutable and can be changed by `yaksa_create_resized`. The `vector` layout in the previous example has `lb = 0` and `extent = 228` (multiply the number of bytes in the `stride` by `count` and subtract the "hole" bytes at the end of the layout, i.e. 28).

Without resizing the datatype's extent the `col_maj` layout created by `yaksa_create_contig` would describe the following data in the matrix: `[1 9 17 25 33 41 49 57 58 ... out of range memory]`. This is because of the way datatype are constructed. Given a datatype, with a certain extent, a new datatype is built using the extent of the datatype to calculate the beginning of the next datatype element inside the buffer. Thus, since `extent` normally is same as `true_extent` the first block of the second `vector_resized` is picked after the last block of the previous `vector_resized` (remember that extent of `vector` is 228 bytes). By changing the `extent` to 4 bytes such block follows the first block of the previous datatype element instead of the last. What happens in practice is that the blocks in the column layouts are interleaved, as further clarified in the following example (arrows indicate ordering of blocks in the final layout).

```c
/* without resizing */
row-major = [1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 ... 57 58 59 60 61 62 63 64]
col-major = [1 ------------> 9 -------------------> 17 ... 57 ---------------------+ vector[0]
                                                                                   |
           +-----------------------------------------------------------------------+
           |
           +------------------------------------------------> 58 ---------------- ... --> out of range

/* with resizing */
row-major = [1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 ... 57 58 59 60 61 62 63 64]
col-major = [1 ------------> 9 -------------------> 17 ... 57 ---------------------+ vector_resized[0]
                                                                                   |
           +-----------------------------------------------------------------------+                    
           |
           +-> 2 ------------> 10 ----------------> 18 ... 58 ---------------------+ vector_resized[1]
                                                                                   |
           +-----------------------------------------------------------------------+                    
           |
           +---> 3 ------------>  11 ------------------->  19 ... 59 --------------+ vector_resized[2]
                                                                                   |
           +----------------------------- ... -------------------------------------+
           |
           +---------------> 8 -------------------> 16 ----------------> 24 ... 64]  vector_resized[7]      
```