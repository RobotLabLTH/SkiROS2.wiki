# Processors
Processors defines the policy that a *compound* skill uses to access its children. We define the following processors:
* **Serial** (->): The default processor. Process children in sequence. Restarts finished (succeeded/failed) skills.Returns on first occurrence of a running skill.
* **Sequential** (->*): Like serial, but keeps memory of which nodes previously succeeded and does not tick them again. The memory index is reset on failure, success or preemption.
* **Selector** (?): Process children in sequence. Skips failed skills. Returns on first occurrence of a running or successful skill.
* **SelectorStar** (?*): Like Selector, but keeps memory of which nodes previously succeeded and do not tick them again. The memory index is reset on failure, success or preemption.
* **ParallelFf** (Parallel First Fail): Process children in parallel. Stop all processes if a child fails.
* **ParallelFs** (Parallel First Stop): Process children in parallel. Stop all processes if a child finishes (succeeded/fail).

# Decorators
Decorators modify the return state of a Processor. The available decorator is currently:
* **NoFail**: Failure state is converted in Success state.