---
icon: lucide/octagon-minus
---

# Restrictions in heterogeneous computing

Many of the heterogeneous processors are highly specialized and introduce several restrictions.
As a consequence, software, and thus design patterns, that do not respect all these restrictions is not portable.
The most common set of restrictions are listed in this section.
Nevertheless, not all restrictions are in place in all hardware.
Therefore, for an application to be truly performance portable, it has to respect the superset of the restrictions all targeted heterogeneous hardware imposes.

## Restrictions with respect to correctness
If an algorithm violats any of the restrictions in this section, the resulting program is considered to be incorrect in the sense of performance portable programming.
This means, it cannot be ported trivially (without modification to the algorithm) to another accelerator.
Nevertheless, a specific algorithm might still work and produce correct results on a specific accelerator.


Many of the problems only surface once the algorithm runs on another accelerator. Here it potentially produces incorrect results.
Nevertheless, this still does not guarantee the algorithm fails when run on another accelerator, as violating a restriction does not mean the program will throw an error.
The introduced bugs can be very subtle and hard to track down.
Examples are execution order dependence or timing problems resulting in incorrect results for large runs on many accelerators at the same time.

### Asynchronizity

**TL:DR In portable programming you have to synchronize explicitly**

Most current accelerators work asynchronously. That means, that it is not guaranteed that the call that dispatches work to an accelerator will only return after the accelerator is finished.

Therefore, you as the programmer have to ensure that you synchornize the accelerator with the control flow in the correct places.
Consider this simple example:
```c++
void square(int* data,index)
{
    data[index] = data[idex]*data[index]
}

int main()
{
    const int N=10^9;
    int* data_acc;
    allocate_accelerator_memory(&acc_data, N); // Allocate in memory the accelerator can access

    launch_square_on_accelerator(&acc_data,N); // Launch asynchronously

    deallocate_accelerator_memory(acc_data);
}
```

As the `launch_square_on_accelerator` is asynchronous, this function potentially returns before the work is actually done.
This can lead to the deallocation of memory while the accelerator is still reading and writing.
If a certain instruction in your program requires previous operations that potentially use the same resources to be finished, you as the programmer have to **explicitly tell the program to synchronize**.


A failure to synchronize does not necessarily lead to a program crash. If you are lucky the asynchronous operation finished in time.
Nevertheless, your program is still semantically incorrect and you must synchronize based on dependency of resources and **not** based on the runtime of workloads on a specific accelerator.


The same applies to inter-thread synchronization. There is no guarantee on threads executing instructions in a kernel in lock-step and thus synchronization requirements must be explicitly specified by the programmer via barriers.

### Instructions are architecture specific

**TL:DR Running on specific hardware requires compatible instructions**

When code gets translated from a high level programming language into machine code, the resulting instructions are specifically targeting an architecture.
The architecture defines which instructions the accelerator can execute (this includes control and conmpute instructions). This is called the instructionset.
Therefore, only functions that are translated to the instrucionset of an accelerator can be executed on it.
They can be translated ahead of time (like in most compilation languages), or just in time like in interpreters or compilation from an intermediate representation.

This is completely orthogonal from access to memory and the reason for why libraries that are translated to a certain instructionset cannot be used with an accelerator of an incompatible instructionset.
Consider the following example:
```c++
void kernel(std::vector<int>& v,int index)
{
    v.data()[index] = index;
}

int main()
{
    cont int N=100;
    std::vector<int> v(N);

    launch_kernel_on_accelerator(v,N);
}
```

Even on a system where every memory is accessible by all accelerators, this should be avoided.
Using `v.data()` can only work if it is compatible or available for the instructionset of the accelerator.

Therefore, it is imperative to only use functions in kernels that are guaranteed to be available for the targeted instrucionset.
In this specific case (of shared memory), this can be achieved by hoisting the `v.data()` call outside of the kernel:
```c++
void kernel(int * v,int index)
{
    v[index] = index;
}

int main()
{
    cont int N=100;
    std::vector<int> v(N);

    launch_kernel_on_accelerator(v.data(),N);
}
```

Furthermore, relying on specific instructions directly (using them directly in the source code) creates portability problems if these instructions are not available in all instructionsets of all targeted accelerators.
Luckily, this is mainly a problem of very specialized instructions like math functions or instructions that fuse multiple operations.
Many portability libraries provide portable implementations or abstractions of the most commonly used ones.

### Forward progress guarantee

**TL:DR Portable code cannot assume that one work item will keep making progress while other work items in its execution group are waiting**

In parallel programming the notion of forward progress guarantee exists.
It captures when an executing agent (e.g. a thread) can continue work, and has a [complex definition](https://eel.is/c++draft/intro.progress).
What forward progress guarantee a programming model gives varies and many accelerators even have hardware restrictions that make some guarantees so costly they are unfeasible.
While some architectures give guarantees similar to C++'s `parallel forward progress` or even `concurrent forward progress`, others execute instructions like SIMD instructions in lockstep.
Therefore, using algorithms that require higher guarantees than executing SIMD instructions in lockstep should be avoided for portability.

To illustrate the impact consider the following example:

``` c++ linenums="1"
while (not lock_address(address))
{
  // Exponential backoff
  for (int tick = 0; tick < delay; ++tick)
    backoff(tick);
}

// do work with lock

release_lock(address);
```
This code tries to acquire a lock for a certain address.
When the lock cannot be acquired, the thread waits for an duration that grows exponentially with the number of failed tries.

For simplicity, lets say all threads in a group want to lock the same address.
With `parallel forward progress` guarantee, the thread that succeeds in acquiring the lock eventually continues the instructions and releases the lock.
This allows another thread in the group to acquire the lock and also succeed.

But on an architecture that execute like SIMD in lockstep, the thread that acquired the lock is waiting for reconvergence of the instructions while the other threads are waiting for the lock.
This essentially leads to a deadlock as the thread that acquired the lock cannot make progress, while the rest of the group cannot exit the `while` loop as the lock cannot be acquired.

Therefore, the programmer should be mindful when introducing any inter-thread synchronization or atomic operations.
Independent work with disjoint memory accesses avoids many synchronization and progress dependencies.

### Thread topology and resources

**TL:DR In portable programming you cannot rely on topology nor resources available per thread**

Different architectures of parallel accelerators have different topologies. This refers to potential grouping of the treads.
A prominent example is Cuda's grid of blocks of threads.

It is easy to see, that relying on a topology of threads can hurt portability as other accelerators might have topologies that are unable to map to the topology a particular code relies on.
Furthermore, code relying on a specific amount and type of resources being available per thread is not portable.
Although, many accelerators can mmimmic missing resources by falling back to other, similar capability (e.g. if no cache shared between threads is available, heap memory can be used as a fallback.), this should not be relied on.
In some cases this results in performance penalties when switching accelerators, but it can also result in strict incapability with some architectures.

### Allocation of Memory

**TL:DR In portable programming you cannot allocate memory from within an accelerator kernel**

In general, not all processors in a heterogeneous computing system can allocate dynamic memory inside a kernel.

Dynamic memory allocation means requesting memory at runtime. The memory may be in system RAM, high-bandwidth memory (HBM), or another memory space. It does not have to be physically located on the machine; it may also be accessed over a network. Even when memory is physically located on an accelerator, the accelerator may not be able to allocate from it while a kernel is running.

Consider this pseudocode example:

```cpp
void kernel(unsigned N)
{
    int* acc_data = nullptr;
    allocate_accelerator_memory(&acc_data, N); // Device-side allocation may not be supported.
}

int main()
{
    const unsigned N = 10;

    int* host_data = nullptr;
    allocate_host_memory(&host_data, N); // Host-side allocation is generally available.

    // Launch the kernel on the GPU.
    kernel(N);
}
```

The allocation inside `kernel` is not portable to accelerators that do **not support dynamic allocation from device code**. The allocation functions and kernel-launch syntax here are illustrative; actual APIs vary by programming model.

By contrast, kernels commonly support local variables and fixed-size local arrays:

```cpp
void kernel()
{
    double local_array[3]; // A fixed-size local array.
}
```

The array’s size must be known at compile time in languages such as C++. However, this does not necessarily mean the array occupies fast on-chip memory. Depending on the compiler and hardware, it may use registers or local memory, which can be backed by device memory.

Using many local variables or large arrays can reduce performance. For example, the resource use per thread may limit how many threads can run at once.

Compilers can sometimes reuse storage for local variables whose values are no longer needed. For example:

```cpp
void kernel()
{
    double local_array[2];
    // Fill local_array.

    double squared_magnitude =
        local_array[0] * local_array[0] +
        local_array[1] * local_array[1];

    // If local_array is not used again, its storage may be reused.
}
```

The compiler may reuse the storage occupied by `local_array` after its last use. This is an optimization, however, and whether it happens depends on the compiler, the selected optimization settings, and the code.

### Dynamic Polymorphism

**TL:DR In portable programming dynamic polymorphism must not be used on the accelerator**

Polymorphism describes multiple types supporting the same interface. In most languages there is two variations of this, dynamic and static polymorphism.
Dynamic in that context means, it is decided at runtime what a call to an interface does while static means it is predetermined at program translation time.

As static polymorphism can be resolved while translating the code to machine instructions, it can be fully resolved at this stage and thus is generally supported by heterogeneous toolchains.
Therefore, it usually can be used without problems on accelerators. But in order to resolve the polymorphism at translation time, the toolchain has to know all the information it needs to resolve the polymorphism.
This introduces restrictions on software design and converting a code that relies on dynamic to static polymorphism is completed and extensive and can severely disrupt existing user-facing interfaces.

Dynamic polymorphism provides more flexibility as the full information about which type of object something is is only required to be known at runtime.
This makes it a prime functionality for separating components of a library and reduce coupling inside codebases.
One of the main reason for why most of the software design patterns that see widespread use, like the ones in the Gang of Four Book [^1], do not work on accelerators is that the patterns rely on dynamic polymorphism which is not supported on many accelerators.

Dynamic polymorphism is often closely linked to inheritance. It allows to refer to an object of the derived type from a pointer or reference of the base type.
The interface that is defined as overwritable by the base class can or must be overwritten by the derived type.
Nevertheless, dynamic polymorhphism is not supported by some toolchains and vendors and thus is **not considered portable**.
But in order to understand dynamic polymorphism is problematic on many accelerators, we need to look at what happens under the hood:

Lets keep it simple and say we have only a `Base` and a `Derived` class and only one interface `print`.

```cpp
struct Base
{
    virtual void print()
    {
        printf("I am a Base\n");
    }
};

struct Derived: public Base
{
    void print() override
    {
        printf("I am a Derived\n");
    }
};
```

To use dynamic polymorphism, we create an object of type `Derived`. Now we are able to point to it via a pointer to a `Base` type and if we call `print` via this pointer that was overloaded in `Derived`, the code defined in `Derived` will be executed.

```cpp
{
void print_from_pointer(Base* b)
{
    b->print();
}

int main()
{
    Derived d;
    print_from_pointer(&d);
}
}
```

It is easy to see how this allows to keep different sections of a software loosely coupled and extensible by only relying on interfaces that are guaranteed to be available via inheritance.
But how does the program know what to do? We can easily imagine a situation where we take some user input and create different derived types based on that input. There is no way the user input can be known when the program is translated from source code to machine code.

But what appears to be magic looks more like housekeeping when one takes a closer look:
While translating the commpiler does some rather profane things behind the scenes that make this "magic" happen.

 - It defines a table (called vtable) with function pointers to all the overwritable interface functions for each class that is used in dynamic polymorphism and puts it somewhere it knows within the machine code.
 - It also adds an invisible member to the definition of every such class. A pointer (called vpointer) that can be pointed to the respective table.
 - When a polymorphic object is created, the compiler points the vpointer to the respective table for the class.
 - Therefore, if such an object is addressed via a pointer to a `Base` type, a simple lookup reveals the correct function to call.

Now here is where the problems start in the context of accelerators.
Some accelerators might not be able to follow a pointer that points to a table somewhere in the machine code due to not having access to read this memory.
But even if they have access, the function pointers in the vtable are pointing to functions compiled for the host processor, not to instructions the accelerator can understand.

Some accelerator toolchains allow to create vtable and vpointers that are usable from the accelerator. But this generally requires constructing objects on the accelerator.
Nevertheless, support for this is varying greatly between toolchains and vendors and thus not considered portable.
Furthermore, this just shifts the problem: Unless there are individual vtables and vpointers for every architecture, dynamic polymorphism is limited to the architecture the vtable was created for during translation.

### Memory Accessibility

**TL:DR In portable programming memory can be inaccessible to a processor and thus memory allocation and movement should be expressed explicitly**

In heterogeneous programming, processors often have dedicated random-access memory (RAM).
Although features such as [HMM](https://www.kernel.org/doc/html/v5.1/vm/hmm.html) can allow certain GPUs to access CPU memory, that behavior is not guaranteed across architectures.
It is therefore useful to treat memory associated with different processors as distinct memory types.

This introduces an important restriction: **memory movement may need to be managed explicitly**. Consider the following example:

```cpp
void kernel(int* data)
{
    // Do work with data.
}

int main()
{
    const unsigned N = 10;
    int* data = nullptr;
    allocate_memory(&data, N);

    // We want to do this on the CPU.
    for (unsigned i = 0; i < N; ++i)
    {
        data[i] = /* read from file */;
    }

    // We want to do this on the GPU.
    kernel(data);
    // Wait for the GPU to finish the computation.

    // We want to do this on the CPU.
    for (unsigned i = 0; i < N; ++i)
    {
        // Write to file.
    }
}
```

This may work on accelerators (and CPUs) that can access the memory in which `data` was allocated. It may fail, however, on architectures that do not provide automatic memory management or access to that memory.

Furthermore, if the code does not explicitly express where data should be copied from CPU memory to GPU memory, and back again, it can be harder to reason about what the code is doing.

Compare that with a version that uses separate pointers for CPU and GPU memory and shows when data is copied between them:

```cpp
void kernel(int* data)
{
    // Do work with data.
}

int main()
{
    const unsigned N = 10;

    int* cpu_data = nullptr;
    allocate_cpu_memory(&cpu_data, N);

    int* gpu_data = nullptr;
    allocate_gpu_memory(&gpu_data, N);

    // We want to do this on the CPU.
    for (unsigned i = 0; i < N; ++i)
    {
        cpu_data[i] = /* read from file */;
    }

    copy(gpu_data, cpu_data); // Destination, source.

    // We want to do this on the GPU.
    kernel(gpu_data);
    // Wait for the GPU to finish the computation.

    copy(cpu_data, gpu_data); // Destination, source.

    // We want to do this on the CPU.
    for (unsigned i = 0; i < N; ++i)
    {
        // Write to file.
    }
}
```

In this version, it is clear when data is moved between memory spaces.
It also makes it possible to specify whether a `copy` operation always transfers the data or transfers it only when needed.
This can help maintain consistent behavior across architectures with shared and non-shared memory.

### Copying arguments of kernels

**TL:DR Types used as arguments must be trivially copyable and be treated as `const`**

When arguments are passed to a kernel, they are either passed by reference or passed by value.
If they are a trivial reference-like types (like pointers), they can simply be copied.

Nevertheless, the toolchain might need to copy the arguments into a special memory section on the accelerator to make the arguments available for the kernel.
This introduces some important restrictions.
The first is, that arguments are only guaranteed to be copied once per kernel launch. Therefore, individual threads in the kernel will not have individual copies of the arguments but all share one instance of the arguments.
Thus these arguments are counted as being `const` or immuatble. Nevertheless, if they have reference-like semantics this still allows to modify the memory such a type points to (for details see [here](#reference-semantics-and-object-destruction) )

The second restriction is with respect to how the arguments are copied.
Types that are [trivially copyable](https://en.cppreference.com/cpp/named_req/TriviallyCopyable) like for example the basic datatypes `int`, `double`, etc. and reference-like types can simply be copied by copying the underpinning representation in memory.
But types that are not trivially copyable can create problems.

To illustrate this lets look at an example.
Most vendors and toolchains call the copy constructor of kernel arguments on the host and then `memcopy` the result to the accelerator.
If that operation is not allowed for the type in question, using it as a kernel argument results in undefined behavior.
Consider this simple example of a string-like type:
```c++
struct myString{

    myString(std::string input)
    {
        // copy input to small_string_buffer
        data = &small_string_buffer[0];
    }

    myString(myString const & other)
    {
        // copy other.small_string_buffer to small_string_buffer
        data = &small_string_buffer[0];
    }

    char* get()
    {
        return data;
    }

    char* data = nullptr;
    char small_string_buffer[50];
};
```

Even tough creating a copy on the host via the copy constructor results in a valid object, moving the object to the accelerator via `memcopy` leaves the `data` pointer unchanged.
This means, it can point to the host process' stack memory and dereferencing it on the accelerator can result in a crash.

For portability it is imperative to restrict arguments to types that can safely be transferred to the accelerator.
This results in kernel arguments being required to be trivially copyable in performance portable programming.


### Reference semantics and object destruction

**TL:DR In portable programming reference-like types must be used to store results of kernels**

A type has reference-like semantics when copying it does not copy the data it refers to. A pointer is a simple example: copying the pointer copies its address, not the object it points to. The pointer itself is still passed by value.

To understand how **reference-like arguments can be used to return results from kernels**, it helps to consider how kernels are commonly launched.

In programming models that use separate host and accelerator memory, kernel arguments are typically copied to the accelerator as part of the launch. Changes to an argument stored in that copied parameter data are not automatically copied back to the host when the kernel finishes. To preserve results, a kernel usually writes them to memory that remains valid after the kernel completes.

A pointer can be used to pass the address of such memory to a kernel. The pointer value is copied as an argument, while the data it points to remains in the accelerator allocation:

```cpp
void kernel(int* data)
{
    int index = /* index calculation */;
    data[index] = /* computation result */;
}

int main()
{
    const unsigned N = 10;

    int* acc_data = nullptr;
    allocate_accelerator_memory(&acc_data, N);

    // Launch the kernel using the programming model's launch mechanism.
    launch_kernel(kernel, acc_data);

    // Wait for the accelerator to finish before using the result.
    wait_for_accelerator();

    // ... do something with the result

    free_accelerator_memory(acc_data);
}
```
In the example the pointer must refer to memory the accelerator can access, and that allocation must remain alive until the kernel has finished writing to it.

What if we want to use some more refined type with reference semantics than a pointer in order to benefit from guarantees of object oriented programming such as [RAII](https://en.wikipedia.org/wiki/Resource_acquisition_is_initialization)? Why not just use standardized smart pointers like `std::shared_ptr` in `c++`?

Kernel arguments are often copied as part of a launch, but the details depend on the programming model. In particular, a programming model may not run a normal C++ destructor for each device-side copy of an argument.
Therefore, portable code must not rely on such a destructor running.

The method of launching kernels on accelerators also introduces an important caveat.
The arguments will not be destroyed via a destructor call but its underlying memory is simply returned.
Therefore, it is imperative that simply releasing the memory of the kernel arguments is the valid way of destroying the arguments.
But `std::shard_ptr` keeps a count of the number of references for the allocation it points to.
Consequently, just releasing the memory a `std::shared_pointer` was constructed in is invalid. It skips the destructor and thus the count of references is not decreased accordingly.
In `c++` a type that can be destroyed by simply releasing the memory is called [trivially destructible](https://en.cppreference.com/cpp/language/destructor#Trivial_destructor).

Thus, in performance portable programming arguments with reference semantics are required to store the output of computations to persistent memory from within the kernel.
This restricts the design of software to not rely on features like RAII for output arguments to kernels.
If reference counting of allocations (like in `std::shared_ptr`) is required, it needs to be disabled when such an object is passed as a kernel argument.
An implementation of this is used in e.g. [`Kokkos::View`](https://kokkos.org/kokkos-core-wiki/API/core/view/view.html)

### Parallel execution order is not guaranteed

**TL:DR In portable programming kernels are potentially parallel and no guarantee on the order is given**

In performance-portable parallel code, you generally cannot assume that work items will execute in a particular order. Multiple work items may also execute concurrently.
This is familiar from multithreaded CPU programming: enforcing an order can require synchronization and limit parallelism.

Consider this sequential `for` loop.
```c++
{
const int N = 10;
int data[N];

data[0] = 0;
data[1] = 1;

// compute Fibonacci sequence up to N
for (int i=2;i<N;++i)
{
    data[i] = data[i-2] + data[i-1];
}
}
```

This algorithm relies on the order or execution in the `for` loop, as `data[i]` depends on `data[i-2]` and `data[i-1]` being processed and written to memory previously.
On accelerators that **execute the loop in arbitrary sequence in parallel** (e.g. via `parallel_for`), this algorithm contains race conditions and is therefore undefined behavior.

As many other important parallel execution patterns like `reduce` and `scan` are implemented via parallel `for` constructs, this requirement applies to many areas of parallel code.
Although, some accelerators can guarantee order of execution, software that strives to be performance portable must avoid relying on execution order in its algorithms.

## Restrictions with respect to performance
If an algorithm violats any of the restrictions in this section, the resulting program is still correct, but the impact on performance can be detrimental.
This can go so far as in the algorithm taking longer on an accelerator than on a single thread executing a serial algorithm.
In the context of performance portability that means the algorighm cannot be ported trivially (without modification to the algorithm) to another accelerator and give reasonable performance.

Although, it might sound like violating restrictions in this sections is ok, this should be done deliberately and informed by performance measurements.
Also future hardware and toolchains might require revisiting algorighms that violate these restrictions.

### Conditionals

**TL:DR In portable programming conditional statements can severely impact performance**

Conditionals include control statements such as `if` statements and conditional expressions such as the ternary operator. Both let a program choose between alternatives. The difference is mostly syntactic: an if statement controls which statements execute, while a conditional expression selects a value. Either form may result in branching in the generated code.

Conditionals are used throughout software to determine what it does in response to values, inputs, signals, and other data. Their performance depends in part on the processor and on how the work is distributed across its execution units.

On CPUs, branches are commonly handled with mechanisms such as branch prediction and speculative execution. Many accelerators, however, execute groups of threads in a SIMT style: threads in a group execute the same instruction on different data. When threads in a group take different branches, the accelerator may need to execute each path separately, with only the threads taking that path active. This is called branch divergence.

Consider a simple example with an `if-else` condition:
```cpp
void kernel(unsigned index)
{
    if (index > 10)
        // compute formula A
    else
        // compute formula B
}
```
Suppose an accelerator executes this code with a group of 32 threads, where each thread has an unique $index \in \{0,1,2,...,31\}$. Threads with an index greater than 10 take one path; the rest take the other.
The group may execute both paths sequentially, with only some threads inactive during each path. The exact behavior depends on the accelerator and compiler.

Branch divergence can reduce performance on hardware that executes threads in groups, especially when the paths do substantial work that differs.
Nevertheless, it does not make the code nonportable and **avoiding divergence is not always faster**.
Refactoring a conditional can, for example, increase the number of memory accesses or make accesses less coalesced. Depending on the kernel’s balance of computation and memory traffic, that cost may outweigh any benefit from reducing divergence.

Measure performance on the target architectures before refactoring. The best choice depends on the workload, compiler, and hardware.
Unfortunately this implies that finding a portable solution with good performance across a wide range of accelerators and compilers is a challenging task.

Furthermore, on architectures without forward progress guarantee, conditionals that need synchronization between the branches can result in deadlocks.
As branch divergence can introduce problems with respect to forward progress guarantee, conditionals are considered as restricted in the context of this website (instead of a mere performance issue).

### Atomic operations

**TL:DR In portable programming atomic operations should be avoided if possible. Contention is the main driver of deteriorating performance**

Atomic operations are used to create a sequence when multiple threads want to read from or write to a memory address.
As unsequenced access can result in race conditions, atomic operations can be used to prevent undefined behavior.

Nevertheless, the sequencing that atomic operations introduce comes at a cost.
Generally, this cost of atomic operations becomes more severe with higher contention (more threads wanting to access the same address).
Furthermore, as architectures have different threadcounts and instructions for executing atomic operations, the performance can differ significantly.

In severe cases atomic operations can degrade performance to the point where using an accelerator is slower than a single thread on a contemporary CPU.
Therefore, it is imperative to measure performance of such kernels and compare to algorithms that reduce or even avoid atomics.

Furthermore, some atomic operations can introduce synchronizations or locks, depending on memory order and scope of the atomic operation.
Therefore, they can introduce correctness issues as outlined in the [forward progress guarantee](#forward-progress-guarantee) section.

### Layouts and iteration mapping

**TL:DR In portable programming `layout` and `iteration mapping` should be matched with workload and accelerator for good performance**

Accelerators can have different memory and thread topologies.
Therefore, most accelerators favor a specific pattern of memory access for consecutive threads.

Consider the following example:
```c++
const int N = 10;
const int M = 100;
int* data = new int [N*M];

// initialize data

int result = 0;
for(int i=0;i<N;++i)
    for(int j=0;j<M;++j)
{
    result += data[i*M+j];
}

delete[] data;
```

Think of data as a two dimensional object like a matrix. The nested loop sums all elements of this matrix.
It is helpful to introduce two concepts here. `Layout` refers to the mapping of the 2D index pair `(i,j)` to a 1D memory address. In this case it is given by the formula `i*M+j`.
The second is `iteration mapping` which maps threads to 2D index pairs `(i,j)`.

When defining an `iteration mapping`, we define the map that maps threads to index pairs `(i,j)` of the nested loop.
In a serial program, the `iteration mapping` maps all index pairs to one thread.

If we are using multiple threads, we have flexibility in specifying which threads get which index pairs.
E.g. using `parallel for` for the outer loop might map consecutive `i` to consecutive threads and be beneficial on some architectures.
But on others using `parallel_for` for the inner loop, mapping consecutive `j` to consecutive threads, might be better.
Therefore, we want to treat the whole nested loop as one, multidimensional parallel construct and have an `iteration mapping` and `layout` that is beneficial for the supplied workload on the target accelerator.
The workload is important here, a thread might not have enough of the work to be efficient, and thus a different `iteration mapping` and `layout` combination might give better performance.

Essentially, `layout` and `iteration mapping` in multidimensional loops must be matched with the workload and the accelerator for good performance.
Therefore, multidimensional data and loop abstractions should be designed such that they allow changing the `iteration mapping` and `layout` without rewriting the code in order to be portable.
Most performance portability libraries provide corresponding abstractions.

Using a different `iteration mapping` and `Layout` than the one favoured by the accelerator does still produce correct code.
Nevertheless, performance can suffer greatly and thus this mismatch should be avoided.

[^1]: Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides, Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley Professional, 1994
