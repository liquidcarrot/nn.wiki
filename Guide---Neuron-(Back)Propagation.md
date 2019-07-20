# Neuron Propagation

## Lifecycle

The following is a proposal for a backpropagation architecture (i.e. execution order and state life-cycle throughout propagation). 

**Step 1 - Stasis**

Without any external stimulus a neuron should remain exclusively as an *in-memory* object; in other words, no functions should be executing without (in)direct external stimulus (e.g. a function call).

![Imgur](https://i.imgur.com/1mCcsQr.png)

**Step 2 - Incoming Critiques**

All external entities - albeit other neurons or the environment - have generated critiques of the central neuron and have, or are ready to, forward those critiques backwards through the network.

![Imgur](https://i.imgur.com/BrNBFQa.png)

**Step 3 - Internalizing Critiques**

Having received critiques from all external variables, the central neuron can begin to calculate it's own blame for the network's inaccuracy in the previous state. 

![Imgur](https://i.imgur.com/bQxF8Kr.png)

**Step 4 - Accepting Blame**



![Imgur](https://i.imgur.com/rLsE3Nn.png)
![Imgur](https://i.imgur.com/ggwIwIp.png)
![Imgur](https://i.imgur.com/ggwIwIp.png)
![Imgur](https://i.imgur.com/48VTtXg.png)
![Imgur](https://i.imgur.com/roAuIqx.png)