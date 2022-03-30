# Graph Optimization

Graph optimization is a collection of optimization passes that happens to convert a general network description into a network-description-for-GPU-execution. It happens in the constructor of `cldnn::program`. In other words, the input of graph optimization is `topology` and output is `program`.

The transformation from original graph into the final graph is quite complicated. The steps are divided into smaller pieces(`pass`). The purpose of this documentation is not to explain every step in detail, but to explain key steps.

For debugging purpose, you can dump the optimized graph after each step. Please see this [link]() for detail.

* 00_init: First step of the optimization. If you want to see first cldnn graph, you can check this.
* 06_prepare_quantization
* 08_prepare_primitive_fusing
* 09_reorder_inputs
* 16_prepare_padding
* 17_remove_redundant_reorders
* 18_propagate_constants
* 19_prepare_buffer_fusing
* 20_add_required_reorders
* 21_add_onednn_optimization_attributes
* 22_compile_graph
* 31_oooq_memory_dependencies