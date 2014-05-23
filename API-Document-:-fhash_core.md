# Core Data Structures
## fhash_opt
```c
// hash table operation functions, all the function will be called
// on demand by hash table itself
typedef struct {
    uint32_t (*hash_alg) (const void* key,  key_sz_t key_sz);

    // return 0: key1 is same as key2
    // return non-zero: key1 is different with key2
    int      (*compare)  (const void* key1, key_sz_t key_sz1,
                          const void* key2, key_sz_t key_sz2);
} fhash_opt;
```
## fhash_iter
```c
typedef struct {
    // private
    fhash*   phash;
    void*    node;
    size_t   slot;    // the last location of node slot
    uint32_t index;   // the last location of hash table index

    // read only
    key_sz_t    key_sz;
    value_sz_t  value_sz;
    const void* key;
    void*       value;
} fhash_iter;
```
## fhash_profile_data
```c
typedef struct fhash_profile_data {
    size_t   total_slots;
    size_t   used_slots;
    uint32_t index_size;
    uint32_t index_used;
} fhash_profile_data;
```
# Macros
## fhash flags
```c
#define FHASH_MASK_NONE         0x0
#define FHASH_MASK_AUTO_REHASH  0x1
```
## Profiling Flags
```c
// fhash_profile flags
#define FHASH_PROF_SILENT       0x0
#define FHASH_PROF_VERBOSE      0x1
```
# APIs
## Declaration
* All the fhash APIs are not `thread-safe`

## fhash_create
```c
fhash*     fhash_create(uint32_t init_size, fhash_opt opt, uint32_t flags);
```
* description: create a fhash table
* param: `init_size` The hash table index size, if it's 0, the default value 10 will be used
* param: `opt`       The operation structure which contain hash algorithm and comparison call back functions
* param: `flags`     
   * `FHASH_MASK_NONE`: the default value, no feature enabled
   * `FHASH_MASK_AUTO_REHASH`: enable auto-rehash feature (this is recommended)
* return: fhash table pointer
* Example
```c
// return 0: key1 is same as key2
// return non-zero: key1 is different with key2
int hash_core_compare(const void* key1, key_sz_t key_sz1,
                      const void* key2, key_sz_t key_sz2)
{
    if (key_sz1 != key_sz2) {
        return 1;
    }

    return memcmp(key1, key2, key_sz1);
}

int main(int argc, char** argv)
{
    fhash_opt opt;
    opt.hash_alg = NULL;
    opt.compare = hash_core_compare;
    fhash* phash = fhash_create(0, opt, FHASH_MASK_NONE);
    fhash_delete(phash);
    return 0;
}
```