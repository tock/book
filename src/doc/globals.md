# Global State in Tock

Tock generally avoids global variables as they are frequently problematic in
general and are difficult to use soundly in Rust. However, there are certain use
cases where we have not been able to identify a suitable alternative approach
and Tock does use a limited set of global variables.

This document attempts to explain the use cases for global variables in Tock for
two main purposes:

1. To explain why they are required and why these globals are used (and not
   others).
2. To make the global variable use more explicit in the hope an alternative
   _can_ be identified.

## Global Variable Use Cases

Tock uses global variables for three general use cases.

1. To share state between interrupt handlers and the main execution thread. The
   common use case is recording that an event happened or the type of event that
   happened from an interrupt context. With asynchronous interrupts there is no
   way to have interrupt-local state, and a global variable is the only option.

2. To share state between the main execution thread and the Rust panic handler.
   As a panic can happen at any point in a Rust program, the panic handler looks
   similar to an interrupt from the programmer's perspective. For the panic
   handler implementation to do something meaningful (likely for debugging the
   cause of the panic) it must access state setup in the main thread (e.g., the
   UART driver to print a debug message).

3. To simplify the code when accessing widely-used data structures. Where the
   alternative would be passing a shared reference to every module within Tock,
   Tock uses a shared global variable.

## Global Variable Approaches

Tock uses two mechanisms to support global state within the Tock kernel.

1. A `static mut FLAG: UnsafeCell<usize>` accessed **only** from assembly code.

   This is conceptually the same as a global variable in C code that can be read
   and written by code in different modules. For Tock's purpose this is only
   used to support use case (1), where state needs to be shared between hardware
   execution contexts, most notably between interrupt handlers and the main
   thread.

   All accesses to the shared state (e.g., `FLAG`) happen within an `asm!()`
   block.

   Tock treats this use case as a last resort: if we know of no other
   reasonable, scalable, and maintainable way to implement a necessary function
   of the Tock kernel, we will use a shared static `UnsafeCell` and `asm!()`
   blocks.

2. A `static RESOURCES: SingleThreadValue<Resource>`.

   This global type can be safely used in any Rust code. It's soundness
   guarantees comes from its implementation. To access the actual stored state
   (e.g., the `Resource` type), the global `SingleThreadValue` must be _bound_
   to a thread. Once the `SingleThreadValue` is bound to a thread, **only** that
   thread can access the global state. This avoids data races between threads
   and state being sent between threads.

   While this approach is still used sparingly, it is the first choice when
   global state is required.

## Global State Uses

As global state is discouraged in Tock, there are only a few actual uses of
globals. To document their use, why they are required, and why other solutions
do not suffice we document all global state uses here.

### Cortex-M Architecture

Implementing Tock for the Cortex-M requires two types of global state. Both
cases use approach type (1) with `UnsafeCell`s.

#### System Call and Context Switch Execution Tracking

Switching between execution and privilege modes to implement the
userspace-kernel separation on the Cortex-M architecture requires storing global
state to implement the software state machine that matches what the hardware
exposes. This requires tracking three variables:

- `SYSCALL_FIRED`: Marked true in the syscall handler if the app called a system
  call.
- `SVC_SWITCH_TO_APP`: Indicates if the context switch is to the app or to the
  kernel.
- `APP_HARD_FAULT`: Marked true in the hard fault handler if the app triggers a
  hard fault.

This state is necessary for implementing switching between apps and the kernel
because there is not a reliable way in the hardware to track the state of
execution once the main thread resumes. We must capture this state in the
interrupt handler to be able to use it in the main execution thread.

#### Fault Handling Diagnostics

When a hard fault occurs, the hardware pushes debugging values to the stack. To
preserve these, the hard fault handler stores them in the global `SCB_REGISTERS`
variable. Then, debugging infrastructure on the main thread can access the
diagnostic values.

### RISC-V Architecture

Implementing Tock's architecture abstractions for RISC-V requires one global
state tracking variable. To implement `ThreadIdProvider`, the architecture crate
must know if the main thread is executing, or if the trap handler is running.
There is no universal way to learn this from the hardware directly, so we use a
global variable to store this tracking state. The global is called
`trap_handler_active`, which is an array of `u8`s. The array is sized to the
number of harts on the chip. While a hart is executing in a trap handler, Tock's
handler code sets the corresponding `u8` in the array to 1. It is reset to 0
when the trap handler exits.

### Panic Handler Resources

To help with debugging, when the Rust panic handler is invoked most boards use
resources setup by the main execution thread. However, because the panic handler
is invoked like an interrupt handler (i.e., at arbitrary points in the program),
there is no way to pass those resources to the panic handler like, for example,
a normal function call.

Tock addresses this by using global state. Typically, boards create global
variables and set them during kernel initialization, and then panic handlers use
the global variables for debugging crashes. To make this sound, we use approach
(2) and use the `SingleThreadValue` type to wrap the shared state.

### Deferred Calls

Tock is an asynchronous operating system, and many HIL interfaces require
callbacks to be issued. These callbacks are generally triggered after
interrupts, however, in some cases the hardware does not provide a suitable
interrupt to wait for. Additionally, pure software implementations of an
interface do not have any option to use interrupts. In cases like these, Tock
supports a deferred call mechanism where implementations can register for a
callback after the main kernel loop has executed.

This deferred call mechanism is implemented by the core kernel, but is used
widely in chips and capsules throughout the kernel. A typical structure for
implementing this would require instantiating a deferred call object and passing
it to every module that needs a deferred call. While likely possible, there is a
tradeoff with code complexity and readability, as passing this object to all
modules that need it would require changing a very large number of interfaces
and function signatures throughout Tock.

Tock decided to avoid that complexity by using a global variable to track
deferred calls. This mechanism is in `kernel/src/deferred_call.rs`. It's current
implementation is split over three global variables, but conceptually this
represents a single unit of global state. For soundness, this wraps each global
in a `SingleThreadValue`.
