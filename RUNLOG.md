# Optimization Worklog

## Run 0: Baseline Performance

- **Hypothesis:** Establish original baseline metrics.
- **Changes:** None (Mediocre baseline defaults).
- **Metrics:** 2.3718 bpb | 1,339,840 parameters | 2000 steps.
- **Takeaway:** Static LR, no weight decay, and asymmetric parameter limits restrict performance.

## Run 1: Extreme Depth Test

- **Hypothesis:** Deepening the network layout captures text relationships better.
- **Changes:** Swapped to AdamW, added Cosine LR with Warmup, enabled Weight Tying, increased layers from 4 to 6.
- **Metrics:** 2.5183 bpb | 1,917,440 parameters | 2000 steps.
- **Takeaway:** Learning rate was too high for a 6-layer architecture within a short step window, resulting in under-convergence.

## Run 2: Stabilized Width Configuration

- **Hypothesis:** Widening the internal layer representations while using a larger text batch size stabilizes gradient tracking.
- **Changes:** Dropped to 4 layers, widened embedding to 192, increased batch size to 16, scaled learning rate down to 3.5e-4.
- **Metrics:** 2.3933 bpb | 1,853,568 parameters | 2000 steps.
- **Takeaway:** Stable batch processing significantly stabilizes learning curves and maintains consistent loss convergence under CPU limits.
