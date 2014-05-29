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
fhash* fhash_create(uint32_t init_size, fhash_opt opt, uint32_t flags)
```
* brief: create a fhash table
* param: `init_size`  The hash table index size, if it's 0, the default value 10 will be used
* param: `opt`  The operation structure which contain hash algorithm and comparison call back functions
* param: `flags`
   *  FHASH_MASK_NONE: the default value, no feature enabled
   *  FHASH_MASK_AUTO_REHASH: enable auto-rehash (recommended)
* return:  fhash table pointer

## fhash_delete
```c
void fhash_delete(fhash *table)
```
* brief: destroy a fhash table
* param: `table`  pointer of fhash table
* return:  void

## fhash_set
```c
void fhash_set(fhash *table, const void *key, key_sz_t key_sz, const void *value, value_sz_t value_sz)
```
* brief: add or set a key-value pair into fhash table
* param: `table`  pointer of fhash table
* param: `key`  key
* param: `key_sz`  key size
* param: `value`  value
* param: `value_sz`  value size
* return:  void

## fhash_get
```c
void* fhash_get(fhash *table, const void *key, key_sz_t key_sz, value_sz_t *value_sz)
```
* brief: get the value of the key
* param: `table`  pointer of fhash table
* param: `key`  key
* param: `key_sz`  key size
* param: `value_sz`  a output variable, which is used for storing the value's size if value_sz is not NULL
* return:  return value's pointer

## fhash_del
```c
void fhash_del(fhash *table, const void *key, key_sz_t key_sz)
```
* brief: delete a key-value pair from the fhash table
* param: `table`  pointer of fhash table
* param: `key`  key
* param: `key_sz`  key size
* return:  void

## fhash_fetch_and_del
```c
void* fhash_fetch_and_del(fhash *table, const void *key, key_sz_t key_sz, void *value, value_sz_t value_sz)
```
* brief: fetch the key's value then delete it from fhash table
* param: `table`  pointer of fhash table
* param: `key`  key
* param: `key_sz`  key size
* param: `value`  value
* param: `value_sz`  value size
* return:
   *  key's value if the key is exist
   *  NULL if the key is non-exist

## fhash_iter_new
```c
fhash_iter fhash_iter_new(fhash *table)
```
* brief: create a iterator of the fhash table
* param: `table`  pointer of fhash table
* return:  a iterator of this table

## fhash_iter_release
```c
void fhash_iter_release(fhash_iter *iter)
```
* brief: release a iterator of the fhash table
* param: `iter`  a pointer of iterator
* return:  void
* note:  user must call this api if the iteration operation is done

## fhash_next
```c
void* fhash_next(fhash_iter *iter)
```
* brief: get the next element
* param: `iter`  pointer of the iterator
* return:
   *  the next element
   *  NULL if reach the end

## fhash_foreach
```c
void fhash_foreach(fhash *table, fhash_each_cb cb, void *ud)
```
* brief: another iteration way
* param: `table`  pointer of fhash table
* param: `cb`  the callback function of the iteration
* param: `ud`  user private data, it will be passed to the callback function
* return:  void

## fhash_rehash
```c
int fhash_rehash(fhash *table, uint32_t new_size)
```
* brief: do the re-hash operation
* param: `table`  pointer of fhash table
* param: `new_size`  the new index size for this rehash operation
* return:
   *  0: if operation is successful
   *  1: if the operation is failed
* note: generally, the rehash will fail if:
   1.  there are still some iteration operations ongoing
   1.  the index size has already reach to UINT32_MAX
   1.  the new_size parameter is equal to current index size

## fhash_profile
```c
void fhash_profile(fhash *table, int flags, fhash_profile_data *data)
```
* brief: profile the hash table, fill the profiling data to the
* param: `table`  pointer of fhash table
* param: `flags`
   *  FHASH_PROF_SILENT: won't print to stdout, only fill data
   *  FHASH_PROF_VERBOSE: will print more detail to stdout
* return:  void

# Examples
## get/set/delete key-value pair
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
    fhash* phash = fhash_create(0, opt, FHASH_MASK_AUTO_REHASH);

    char key[] = "test_key";
    char value[] = "test_value";
    fhash_set(phash, key, strlen(key), value, strlen(value));

    value_sz_t ret_value_sz = 0;
    char* ret_value = (char*)fhash_get(phash, key, strlen(key),
                                           &ret_value_sz);

    //
    //  char data[1024];
    //  memset(data, 0, 1024);
    //  char* ret_value1 = fhash_fetch_and_del(phash, key, strlen(key),
    //                                         data, 1024);
    fhash_del(phash, key, strlen(key));

    fhash_delete(phash);

    return 0;
}
```

## Iteration
```c
int main(int argc, char** argv)
{
    fhash_opt opt;
    opt.hash_alg = NULL;
    opt.compare = hash_core_compare;
    fhash* phash = fhash_create(0, opt, FHASH_MASK_AUTO_REHASH);

    // set some key-value pairs
    // ...

    fhash_iter iter = fhash_iter_new(phash);
    char* data = NULL;

    while ((data = (char*)fhash_next(&iter))) {
        printf("%s\n", data);
    }

    fhash_iter_release(&iter);
    fhash_delete(phash);

    return 0;
}
```

## Rehash
```c
int main(int argc, char** argv)
{
    fhash_opt opt;
    opt.hash_alg = NULL;
    opt.compare = hash_core_compare;
    fhash* phash = fhash_create(1, opt, FHASH_MASK_AUTO_REHASH);

    // set some key-value pairs
    // ...

    int ret = fhash_rehash(phash, 1000);
    if (ret) {
        printf("rehash failed\n");
    } else {
        printf("rehash successful\n");
    }

    fhash_delete(phash);
    return 0;
}
```
