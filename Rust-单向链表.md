> 糟糕的单向链表栈: [https://course.rs/too-many-lists/bad-stack/intro.html](https://course.rs/too-many-lists/bad-stack/intro.html)
>
> Playground: [https://play.rust-lang.org/](https://play.rust-lang.org/)

## start up

```rust
pub struct List {
    head: Link // head 是真.头指针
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

## + test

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
    
    fn pop(&mut self) -> Option<i32> {
        match std::mem::replace(&mut self.head, Link::Empty) {
            Link::Empty => {
                None
            },
            Link::More(node) => {
                self.head = node.next;
                Some(node.elem)
            }
        }
    }
}

+#[cfg(test)]
+mod test {
+    use super::List;
+    #[test]
+    fn basics() {
+        let mut list = List::new();
+        assert_eq!(list.pop(), None);
+
+        list.push(6);
+        list.push(8);
+        list.push(10);
+        
+        
+        assert_eq!(list.pop(), Some(10));
+        assert_eq!(list.pop(), Some(8));
+
+        list.push(1000);
+        assert_eq!(list.pop(), Some(1000));
+
+        assert_eq!(list.pop(), Some(6));
+        assert_eq!(list.pop(), None);
+    }
+}
```

# + drop

```diff
+use std::mem;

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
    
    fn pop(&mut self) -> Option<i32> {
        match std::mem::replace(&mut self.head, Link::Empty) {
            Link::Empty => {
                None
            },
            Link::More(node) => {
                self.head = node.next;
                Some(node.elem)
            }
        }
    }
}

#[cfg(test)]
mod test {
    use super::List;
    #[test]
    fn basics() {
        let mut list = List::new();
        assert_eq!(list.pop(), None);

        list.push(6);
        list.push(8);
        list.push(10);
        
        
        assert_eq!(list.pop(), Some(10));
        assert_eq!(list.pop(), Some(8));

        list.push(1000);
        assert_eq!(list.pop(), Some(1000));

        assert_eq!(list.pop(), Some(6));
        assert_eq!(list.pop(), None);
    }
}


+// 从上面的代码和注释可以看出为 Box<Node> 实现的 drop 方法中，在 self.ptr.drop 后调用的 deallocate 会导致非尾递归的情况发生。
+// 因此我们需要手动为 List 实现 Drop 特征:

+impl Drop for List {
+    fn drop(&mut self) {
+        let mut cur_link = mem::replace(&mut self.head, Link::Empty);
+        while let Link::More(mut box_node) = cur_link {
+            cur_link = mem::replace(&mut box_node.next, Link::Empty);
+        }
+    }
+}


+#[test]
+fn long_list() {
+    let mut list = List::new();
+    for i in 0..100000 {
+        list.push(i);
+    }
+    drop(list);
+}
```