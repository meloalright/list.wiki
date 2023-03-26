> [https://play.rust-lang.org/](https://play.rust-lang.org/)

## start up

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

## + new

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

## + push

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

impl List {
    fn new() -> Self {
        List { head: Link::Empty }
    }
    
+    fn push(&mut self, elem: i32) {
+        self.head = Link::More(Box::new(Node {
+            elem,
+            next: std::mem::replace(&mut self.head, Link::Empty)
+        }));
+    }
}
```

> mem::replace 允许我们从一个借用中偷出一个值的同时再放入一个新值

## + pop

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

impl List {
    fn new() -> Self {
        List { head: Link::Empty }
    }
    
    fn push(&mut self, elem: i32) {
        self.head = Link::More(Box::new(Node {
            elem,
            next: std::mem::replace(&mut self.head, Link::Empty)
        }));
    }
    
+    fn pop(&mut self) -> Option<i32> {
+        // unimplemented!();
+        match std::mem::replace(&mut self.head, Link::Empty) {
+            Link::Empty => {
+                None
+            },
+            Link::More(node) => {
+                self.head = node.next;
+                Some(node.elem)
+            }
+        }
+    }
}
```