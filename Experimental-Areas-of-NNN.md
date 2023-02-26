## General Direction
During the initial investigation there are a few high level topics being investigated. They may or may not be valid open domains but will get some focus at this time.

### layer widths and connections
A fully connected layer pre-connects all nodes between layers and weights are applied during training to determine the use during inference. However real nerves grow, and connect outward as needed, and are connected too over time.

Earlier network development often involved specific connections being coded, basically hard coding a large part of the training, and development became complex quickly, and models were relatively static initially. Over time the math approach and using reduction gave similar results and network tuning was a matter of training, testing and parameter adjustment.

NNN will investigate network reduction during back propagation, to better understand the end resulting effectiveness of a fully connected network.

NNN will also investigate growing the connectivity and weights of a network dynamically based on stimulation rather than as back propagation. Simulating the natural process more closely. Part of understanding network growth is the physicla clustering of real nerves and the impact on connectivity.

NNN also considers conclusions/decisions/observations from a network to be a parallel process to stimulating and growing the network. This seems more natural. We need to understand this idea better and it's impact on the concept of continual learning.

### Scalability
From a practical perspective, the basic software model by default would require massively parallel processing capability for a scaled up nervous system. Frequently this is done using array processing with GPU resources. However the NNN software model doesn't map well to array processing, and testing has shown even simple models stress a standard hyper threaded processor. As a result, this project will also assess alternative way to handle the on demand massive parallelism required to simulate a large network. One possible approach is to implement using "triggers" in an auto scaled database such as MongoDB. The ability to simply use a DB provides many otehr advantages by simply being persistent by default.