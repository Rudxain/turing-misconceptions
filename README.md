# Turing-completeness misconceptions
Collection of things that are either
- obviously [TC](https://en.wikipedia.org/wiki/Turing_completeness), but not for the reasons you expect
- pseudo-TC
	- [linear-bounded automata](https://en.wikipedia.org/wiki/Linear_bounded_automaton) (LBA)
	- [pushdown automata](https://en.wikipedia.org/wiki/Deterministic_pushdown_automaton) (PDA)
	- [finite-state machines](https://en.wikipedia.org/wiki/Finite-state_machine) (FSM)

## ECMAScript
If you were to implement a Turing-tape in JS, which data-type or structure would you choose?
- `Array<boolean>`
- `string`
- `bigint`
- `Map<number, boolean>`

If your answer is array or string, you've lost because [max `array.length` is `2**32-1`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/length) and [max `string.length` is `2**53-1`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length), so you can't (theoretically) simulate a Turing-machine (TM).

If you choose a `Map` keyed by `number`, you also lose because there's only ~`2**63` unique `Float64`s.

If you choose `bigint`, you won! ECMAScript, defines no bounds on the value or size of a `BigInt`.

But what if we were on an early version of ES? There's no `Map`, no `bigint`, no `Set`... what else could we use to get unbounded memory?

Enter the humble `Object`. An `Object` can theoretically hold any number of keys, so use an object like this:
```js
{"-1": false,"0": true, "1": false}
```
Is enough to get unbounded mem! problem solved! right?

**No.** That gives you \~2^(2^53-1). A mind-numbing size of mem, but still finite. And you can't use `Symbol`s because they didn't exist back then.

The real solution is not a flat object, it's a **nested object**. By using objects as a _tree_, you can artificially expand the number of unique keys you can use, granting unbounded mem!

## Rust
Rust is **not TC**, because the mem is bounded by `usize::MAX`...

well, [actually](https://github.com/rust-lang/rust/issues/125698#issuecomment-2141445602), `rustc` (in release mode) is allowed to reduce the mem use of any program, and if a program allocates mem that's never used then that alloc can be elided. Not only that, each `Vec` you create can have a `.len()` of `isize::MAX`, so you can expand your mem by creating a `Vec<Vec<u8>>` instead of `Vec<bool>`.

But that's still bounded! is there a way to create unlimited number of `Vec`s? Let's find out.

So (Safe) Rust is equivalent to a FSM, but it's a _static BSM_: the program must anticipate the max amount of mem at compile-time; a dynamic BSM allocates once at runtime.

So far we've only considered the *heap* and `std`+`alloc`, what about the *stack*? well, the [mem-model](https://doc.rust-lang.org/stable/reference/memory-model.html) sets [no limit on stack size](https://doc.rust-lang.org/stable/reference/variables.html), therefore safe-`no_std` Rust can use as much mem (via recursion) as the target platform supports!

but wait, isn't this just a PDA? yes indeed. Even if you allocate several big arrays at compile-time, it's still a PDA or BSM.

If we take inspiration from Lambda-Calculus, we can use mutual-recursion and higher-order `fn`s to achieve TC! right? not so fast. Typed λC is not TC, so maybe Rust isn't?

Well, rest assured (or disturbed?), [the type-sys is TC](https://sdleffler.github.io/RustTypeSystemTuringComplete/)!

## C
C with undefined-behavior is definitely TC. But what if we forbid UB? We could try the same trick as λC (and any lang with high-order fns), but C only has fn pointers, nothing like closures. This implies safe C is a FSM.

But ISO C23 imposes no restrictions on the size of pointers! this implies C is a BSM, because you can allocate several arrays.
