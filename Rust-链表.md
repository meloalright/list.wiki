> [https://play.rust-lang.org/](https://play.rust-lang.org/)

## Start Up

```rust
pub struct List {
    head: Link
}

pub enum Link {
    Empty,
    More(Box<Node>)
}

pub struct Node {
    elem: i32,
    next: Link
}
```

## + new()

```diff
pub struct List {
    head: Link
}

pub enum Link {
    Empty,
    More(Box<Node>)
}

pub struct Node {
    elem: i32,
    next: Link
}

+impl List {
+    fn new() -> Self {
+        List { head: Link::Empty }
+    }
+}
```