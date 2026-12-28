+++
title = 'Rust Send and Sync Traits'
date = 2026-12-27T20:00:00
tags = ['rust', 'traits', 'threads', 'memory-safety']
+++


Understanding the `Send` and `Sync` traits is hard for new Rust developers. The official definition
is `T is Sync if and only if &T is Send`, but that's really confusing. Here are a few tips to make
understanding these traits easier.

## `T`, `&T`, and interior mutability

`Sync` is defined in terms of sharing `&T`. Since `&T` is a shared reference, it normally provides
read-only access to `T`. This can feel counter-intuitive when thinking about threads: if threads
share data and need to change it, how can shared references be sufficient? The answer is thread-safe
interior mutability.

`Arc` provides shared ownership, while `Mutex` provides interior mutability by allowing its contents
to be changed after locking, even when the `Mutex` itself is accessed through a shared reference.
For example, `Arc<Mutex<T>>` is `Send + Sync` when `T` is `Send`, and multiple threads can change
the protected data by using locks. Shared ownership alone does not enable shared mutation; `Arc`
needs something such as `Mutex` or atomics for that.

## If `T` is `Sync`, why is it not inherently `Send`?

If you, like me, have asked yourself why `&T` being `Send` doesn't mean `T` is `Send`, the short
answer is ownership and borrowing. Sending `&T` leaves ownership with the original thread, while
sending an owned `T` means that the other thread receives ownership and can eventually drop it.

From single-threaded examples, you know that passing a non-`Copy` value of type `T` to a function
moves ownership into that function. If you use `&T`, the value is borrowed and the caller retains
ownership. Simple types like `i32` are `Copy`: passing them as arguments implicitly copies the
value, and ownership of the copy moves to the function. Although it is not being called, you can
imagine `.clone()` being called and the cloned data being moved to the function.

## When is `Mutex<T>` not enough?

If you look under the hood, you'll notice that `Mutex<T>` is `Sync + Send` when `T` is `Send`, even
if `T` is not `Sync`. In other words, `Mutex` locking enables `Sync`, but only if `T` is `Send`.
Also, `Mutex<T>` is neither `Sync` nor `Send` if `T` is not `Send`. That is a lot to wrap your head 
around, so let me make it simpler. We use `Mutex` because `.lock()` makes access to the underlying
data exclusive. That means that only one thread can hold the lock at any given time. On the other
hand, to be able to send `&Mutex<T>` to a thread, you must be able to send `T` to a thread. You can
use `Mutex<T>` between different threads by borrowing it in scoped threads, which are guaranteed to
finish before the scope ends.

The logical next question is: if `Mutex<T>` is `Send + Sync`, why would you ever need
`Arc<Mutex<T>>`? The answer is `lifetime` and shared ownership when using `thread::spawn`. Consider
the following simplified code:

```rust
fn do_something() {
    let m = Mutex::new(10);

    let handle = thread::spawn(|| {
        *m.lock().unwrap() += 1;
    });

    *m.lock().unwrap() += 1;
    // remember to call handle.join().unwrap() somewhere
}
```

As `i32` is `Send`, `Mutex<i32>` is `Send + Sync`, but the compiler will still complain. The reason
is that the spawned thread can live longer than `do_something`, which means that `m` would be
dropped while the spawned thread is still using it. Adding `move` would move `m` into the closure,
but then the original thread could no longer use it. Now consider this slight modification:

```rust
fn do_something() {
    let data = Arc::new(Mutex::new(10));
    let data_clone = data.clone();

    let handle = thread::spawn(move || {
        *data_clone.lock().unwrap() += 1;
    });

    *data.lock().unwrap() += 1;
    // remember to call handle.join().unwrap() somewhere
}
```

The `Arc` handle is cloned before `data_clone` is moved into the thread, so `data_clone` will live
until the closure finishes. As `data` and `data_clone` are separate handles that point to the same
allocation, and cloning the `Arc` does not clone the `Mutex` or the `i32`, multiple threads can
change the same `i32` value guarded by `Mutex`.

## Conclusion

`Send` is about transferring owned values between threads, and `Sync` is about sharing references
between threads. Interior mutability allows data to be changed through shared references. When
multiple threads use `thread::spawn` to access the same `Mutex<T>`, `Arc` provides shared ownership.
Cloning an `Arc` is cheap because it creates another handle to the same allocation rather than
cloning the `Mutex` or `T`.
