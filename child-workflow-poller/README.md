# Efficient child workflow polling example

This is a relatively complex example showing the process of spawning child
workflows from a parent workflow and then efficiently polling for their
completion.

A poller task is used instead of workflow-state xtriggers as it is a lot less
resource intensive, especially when you have many child workflows active at
once. This is primarily because it polls sequentially rather than in parallel,
so there is only ever one polling attempt active at once.

[Custom task outputs][custom_outputs] are used to ensure that tasks downstream
of the poller only need to wait for the child workflow they are interested in,
rather than them all completing.
So in the graph, the `use_child_workflow_output_???` tasks will be run as soon
as their child workflow completes, without waiting for the others.

![ Graph of this workflow, with child workflows all spawned, then a single
   poller task, then per-variable downstream tasks. ](parent-graph.svg)

This pattern can be useful if you need to do multi-dimensional cycling or need
to orchestrate many workflows that might also be used on their own, but most
use cases are better served with a single workflow and using [parametrised
tasks][param_tasks] within it.

Written for Cylc 8.7.

[custom_outputs]: https://cylc.github.io/cylc-doc/stable/html/user-guide/writing-workflows/scheduling.html#custom-outputs
[param_tasks]: https://cylc.github.io/cylc-doc/stable/html/tutorial/runtime/configuration-consolidation/parameters.html
