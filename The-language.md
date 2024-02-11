# Syntax

### Comments
```rust
// Just a normal 'C' style comment
```

### Variables
```rust
let var_name: i64 = 100 ;
```
```rust
let var_name := 100 ; // type inferance
```

### Functions
```rust
fn func_name(param: type) return_type {
    ...
}
```

### Structs
```rust
struct struct_name {
    member1: type,
    member2: type
}
```

### Conditionals
```rust
if condition or another_condition {
    ...
}
```

### Pointers
```rust
let x_ptr: ^type = &x;
let y: type = *x_ptr;
```

### Arrays
```rust
// size known at compile time, exists on the stack
let array : [3]i64 = [3]i64{1, 2, 3};
let n := array[0];
```

### Slices
```rust
let array : [3]i64 = [3]i64{1, 2, 3};
let full_slice : []i64 = array[$:$];
let first_element : []i64 = array[$:1];
let last_element : []i64 = array[array.size - 1u64:$];
```

### For Loops
```rust
let arr := [3]i64{1, 2, 3};

for let i := 0; i < arr.size; i = i + 1; {
    arr[i] = arr[i] + 1;
}

// iterate over array 
for elem : arr {
    
}

// iterate over slice of array
for elem : arr[$:$] {
    
}
```

# Type coercion

### Coercian locations
- function call arguments
- struct instantiation arguments
- let statements

### Rules
Size upcasting with same number type
```rust
let x: i32 = 100i32;
let y : i64 = x;
```
```rust
let x: i64 = 10i8;
```