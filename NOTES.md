The architecture uses a 4-layer transformer configuration with an expanded hidden size of 192 channels.
Enabling strict weight tying between input token embeddings and the final linear projection layer freed up key parameters.
This saved allocation was reinvested into widening the network capacity to process deeper text patterns.
The optimization loop utilizes AdamW coupled with an intentional Cosine Annealing learning rate decay.
A 100-step linear warmup stage was added to prevent early gradient disruption on the CPU.
The batch context window was doubled to 16 instances per step to process double the training distribution.
Global gradient clipping restricted norm scaling above 1.0 to prevent network updates from destabilizing.
This balanced optimization framework safely fits under the strict 2,000,000 parameter threshold.
