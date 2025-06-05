## Introduction

The Ocap Kernel currently operates on a serialized, one-crank-at-a-time execution model, where the kernel mediates every step of a vat's operation. This architecture, while ensuring strict ordering, presents a significant performance bottleneck by preventing concurrent vat execution. This document outlines a strategic refactoring to a more parallelized and efficient model. Under this new design, vats will run more autonomously, managing their own local work queues. Upon completing a task, they will report a "Crank Completion Record", a bundled summary of state changes and side effects, back to the kernel. This shift aims to dramatically improve system throughput and responsiveness by enabling multiple vats to execute their code in parallel, making better use of modern multi-core environments.

---

## Phase 1: Isolate Vat Execution and Syscall Bundling

### 1. Isolate Syscall Handling into a Bundled Operation

*   **Goal:** Modify the vat's syscall handler (`VatSyscall.ts`) to collect all syscalls made during a crank into a bundle instead of processing them immediately.
*   **Key Actions:**
    *   Add a new `VatSyscall` method to retrieve and clear the accumulated bundle.
    *   Update existing syscall handlers to add to this bundle.
    *   Remove `KernelQueue` dependency.
*   **Types Needed:** Basic types for the syscall bundle.

### 2. Enable Vats to Queue and Process Deliveries Locally

*   **Goal:** Refactor `VatHandle.ts` to manage its own internal queue of incoming deliveries (`message`, `notify`, etc.), processing them one-by-one.
*   **Key Actions:**
    *   Add a local delivery queue and processing loop (`#tryProcessNextLocalMessage`) to `VatHandle`.
    *   Update `VatHandle`'s public delivery methods (`deliverMessage`, etc.) to add items to this new local queue instead of executing them directly.
    *   Remove the old `CrankResults` logic and its handler method.
*   **Types Needed:** `VatDelivery`, `VatDeliveryPayload` (for message/notify).

---

## Phase 2: Bridge Vats and Kernel with Asynchronous Communication

### 3. Establish Asynchronous Vat-to-Kernel Communication

*   **Goal:** Create the data structures and interface for `VatHandle` to report completed work back to the `Kernel`.
*   **Key Actions:**
    *   Define a `CrankCompletionRecord` type in `types.ts` to represent the results of a crank (KV store changes, syscall bundle, errors, termination requests).
    *   Define a `KernelInternalAccess` interface type in `types.ts` with a `submitCrankCompletion` method.
    *   Update `VatHandle`'s constructor to accept an object implementing `KernelInternalAccess`.
    *   In `VatHandle`, after processing a local delivery, assemble the `CrankCompletionRecord` (including the syscall bundle from Task 1).
    *   Call the `submitCrankCompletion` method on the `KernelInternalAccess` object.
*   **Types Needed:** `CrankCompletionRecord`, `KVStoreUpdates`, `KernelInternalAccess`.

### 4. Adapt Kernel to Reactively Process Vat Cranks

*   **Goal:** Rework `Kernel` and `KernelQueue` to be reactive. They will no longer drive execution with a run-loop, but will instead process the `CrankCompletionRecord`s submitted by vats.
*   **Key Actions:**
    *   Remove the `run()` loop from `KernelQueue`.
    *   Implement the `KernelInternalAccess` interface on `Kernel.ts`.
    *   Implement a new `processCrankCompletion` method in `KernelQueue` to handle syscalls from the bundle (e.g., a `send` syscall triggers a new delivery to another vat's queue).
    *   Update `Kernel.ts` to call this new `KernelQueue` method when `submitCrankCompletion` is invoked.

---

## Phase 3: Integrate Garbage Collection and Finalize

### 5. Integrate Vat-Side GC Reporting

*   **Goal:** Empower vats to initiate their own GC cycles and report their findings to the kernel.
*   **Key Actions:**
    *   Add GC-related delivery types (`dropExports`, `retireImports`, etc.) to `VatDeliveryPayload` in `types.ts`.
    *   Implement the GC delivery methods (`deliverDropExports`, etc.) in `VatHandle` to enqueue these actions.
    *   Add a mechanism to the `VatHandle`'s local loop (`#tryProcessNextLocalMessage`) to periodically enqueue a `bringOutYourDead` delivery to *itself*, triggering an internal GC scan. The resulting `retireImports`/`retireExports` syscalls will be bundled and sent to the kernel via the `CrankCompletionRecord` (from Task 3).

### 6. Integrate Kernel-Side GC Decision and Finalization

*   **Goal:** Enable the kernel to make final GC decisions based on reports from vats and to command vats to delete finalized objects.
*   **Key Actions:**
    *   In `KernelQueue.processCrankCompletion`, enhance the syscall processing to correctly handle the `retireImports`/`retireExports` syscalls by updating global reference counts in the `KernelStore`.
    *   After processing a crank, add logic to check if any object reference counts have dropped to zero.
    *   If an object is now confirmed to be garbage, the kernel generates a *new* delivery (e.g., `dropExports`) and dispatches it to the owning vat's `VatHandle` queue.

### 7. Deprecate and Remove Legacy `KernelRouter`

*   **Goal:** Eliminate the now-redundant `KernelRouter.ts` and clean up dependencies.
*   **Key Actions:**
    *   Confirm all message routing logic is handled by `Kernel.queueMessage` and `KernelQueue.processCrankCompletion`.
    *   Delete the `KernelRouter.ts` file.
    *   Remove any import or instantiation of `KernelRouter` from `Kernel.ts`.

### 8. Conduct Comprehensive Integration Testing

*   **Goal:** Validate the correctness and performance of the fully refactored kernel.
*   **Key Actions:**
    *   Write new unit and integration tests covering the asynchronous flow, message passing, error handling, and the new two-stage GC process.
    *   Profile the system to confirm performance characteristics.
    *   Fix any bugs and address significant linter errors that were previously bypassed.
