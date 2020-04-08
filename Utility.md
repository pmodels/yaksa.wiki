* [API](#api)
  * [yaksa_get_size](#yaksa_get_size)
  * [yaksa_get_true_extent](#yaksa_get_true_extent)
  * [yalsa_get_extent](#yaksa_get_extent)

# API
## yaksa_get_size()
```c
int yaksa_get_size(yaksa_type_t type, uintptr_t *size)
```
* Get the size (in number of bytes) in the datatype 
* Parameters
  * [in] `type`: the datatype whose size is being requested
  * [out] `size`: the size of the datatype
* Returned values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_get_true_extent()
```c
int yaksa_get_true_extent(yaksa_type_t type, intptr_t *lb, uintptr_t *extent)
```
* Get the true extent (true span) of the datatype 
* Parameters
  * [in] `type`: the datatype whose extent is being requested
  * [out] `lb`: the lower bound of the datatype (only used to calculate the extent; does not change where the buffer points to) 
  * [out] `extent`: the extent of the datatype (represents the distance between the lowest and highest points of the datatype which can be larger than the size of the datatype, if the layout is non-contiguous)
* Returned values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.

## yaksa_get_extent()
```c
int yaksa_get_extent(yaksa_type_t type, intptr_t *lb, uintptr_t *extent)
```
* Get the extent (span) of the datatype
* Parameters
  * [in] `type`: the datatype whose extent is being requested
  * [out] `lb`: the lower bound of the datatype (only used to calculate the extent; does not change where the buffer points to)
  * [out] `extent`: the extent of the datatype (represents the distance between the lowest and highest points of the datatype. Can be larger than the true extent of the datatype for subarrays or if the lb and ub values were modified by creating a resized datatype)
* Returned values
  * On success, `YAKSA_SUCCESS` is returned.
  * On error, a non-zero error code is returned.
