# Using classes in AssemblyScript

AssemblyScript offers the ability to declare unmanaged classes with the `@unmanaged` decorator. The documentation is not totally clear about how to use such classes. E.g., what's the right way to allocate and free their memory? And can you call the constructor?

To test this, I implemented the following in AssemblyScript:

```
@final @unmanaged
class Test {
  private nums: StaticArray<i32>

  constructor(count: i32) {
    this.nums = new StaticArray<i32>(count)
    for (let i = 0; i < count; i++) {
      this.nums[i] = i
    }
  }

  sum(): i32 {
    let ans: i32 = 0
    for (let i = 0; i < this.nums.length; i++) {
      ans += this.nums[i]
    }
    return ans
  }
}

export function staticSum(): i32 {
  const t = new Test(5)
  return t.sum()
}
```

Here's what I was able to glean from the generated code in `build/release.wat`:

- As you'd expect, `Test#constructor` takes two params: `this` (as an `i32`) and `count` (`i32`). The code seems to check if `this` is 0, and if so, allocates memory for the object:
  ```
  (func $assembly/index/Test#constructor (param $0 i32) (param $1 i32) (result i32)
    (local $2 i32)
    local.get $0
    i32.eqz
    if
     i32.const 4
     call $~lib/rt/stub/__alloc
     local.set $0
    end
    ...
   ```
  * This raises the question: is it possible to do a "placement new"? I.e., is there a way to pass a value for `this` to the constructor?
- The generated code for `staticSum` passes `0` for `this`, which means that `$~lib/rt/stub/__alloc` will get called to allocate memory for the object: 

  ```wat
  (func $assembly/index/staticSum (result i32)
    (local $0 i32)
    (local $1 i32)
    i32.const 0
    i32.const 5
    call $assembly/index/Test#constructor
    ...
   ```
- It appears that we can use `heap.free` to manually free memory for the instance:
  ```ts
  export function staticSum(): i32 {
    const t = new Test()
    const ans = t.sum(4, 6)
    heap.free(changetype<i32>(t))
    return ans
  }
  ```

# Dynamically-allocated arrays

AssemblyScript has `StaticArray`, which has "a fixed length that cannot change" and "can have minimal overhead and performance characteristics very similar to arrays in C."

We can also use StaticArray with `heap.alloc`:

```ts
@final @unmanaged
class Test {
 private nums: StaticArray<i32>

  constructor(count: i32) {
    this.nums = changetype<StaticArray<i32>>(heap.alloc(count << alignof<i32>()))
    for (let i = 0; i < count; i++) {
      this.nums[i] = i
    }
  }

  sum(): i32 {
    let ans: i32 = 0
    for (let i = 0; i < this.nums.length; i++) {
      ans += this.nums[i]
    }
    return ans
  }

  destroy(): void {
    heap.free(changetype<i32>(this.nums))
  }
}

export function staticSum(): i32 {
  const t = new Test(5)
  const ans = t.sum()
  t.destroy()
  heap.free(changetype<i32>(t))
  return ans
}
```