# Backpropagation
>_"the sum of parts is greater than the whole"_

## Concept

**Summary**

Neural networks help computers "think" like people; backpropagation helps these "neural networks" achieve this feat. 

Back-propagation is an algorithm that helps many small parts (neurons) learn to work together to perform tasks more complicated than they could otherwise achieve individually (i.e. brains) through "supervised learning". 

Though backpropagation tries to mimic the way that our brain networks information to learn from teachers, parents, and books (i.e. "supervised learning"), it can be applied to non-neural networks - _i.e. try to see where you can implement this in your day-to-day life_.

**Introduction**

Conceptually, backpropagation is a rather simple algorithm which takes previous information and experience to teach someone - or something 😜 - how to perform a task.

Using some "broad strokes" here, it looks something like this:

1) Given a situation, do something.
2) Given the action taken, a "supervisor" will mention what should have been done.
3) Given the "right answer", figure out what could have been interpreted - or done - differently to achieve something closer to the "right answer" given the same situation again.

Though it's not the best algorithm, it's a pretty good start - it was one of the first algorithms that allowed us to train computer to do things with data, instead of code - _i.e. I need you to [INSERT SUPER BORING, MONOTONOUS, &  TIME-CONSUMING  JOB HERE] before this Friday's meeting, everything you need to know is in that 34 story building of back-to-back file cabinets; figure it out_.

The beauty of backpropagation is it:

a) could be run on a computer, which is a ~1000x faster than people
b) it could - in theory - perform better than any person (not just faster)
c) you can now free up a person's time - in theory - to focus on harder or newer problems

However, today many drawbacks have come to the surface.

**Drawbacks**

1. 

## Architecture

**Neuron**

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| **`bias`** | `number` | `Math.random() * 2 - 1` |  |
| **`output`** | `number` |  | Last output from `neuron.activate()` |
| **`derivative`** | `number` |  |  Derivative of `output` |
| **`weights`** | `Map` | `Math.random() * 2 - 1` | A list of connection weights to/from `incoming` | 
| **`outgoing`** | `Map` | `Map {}` | List of all target neurons (i.e. outgoing connections) - _Map Search is `O(1)` vs Array Search which is `O(n)`_ |
| **`incoming`** | `Map` | `Map {}` | List of all targeting neurons (i.e. incoming connections) - _Map Search is `O(1)` vs Array Search which is `O(n)`_ |

| Functions | Description |
| --- | --- |
| **`update(target_id)`** | Update weight of incoming `neuron` |
| **`learn([target])`** | Learns from feedback or critiques from outgoing `neurons` |
| **`activate([input])`** | Fires a signal from `input` stimulus or incoming `neurons` |

## Lifecycle

The following is a proposal for a backpropagation architecture (i.e. execution order and state life-cycle throughout propagation).

<table>
<thead>
  <tr>
    <th colspan="2">Step 1 - Stasis</th>
  <tr>
</thead>
<tbody>
  <tr>
    <td>Without any external stimulus a neuron should remain exclusively as an *in-memory* object; in other words, no functions should be executing without (in)direct external stimulus (e.g. a function call).</td>
    <td><img src="https://i.imgur.com/1mCcsQr.png" alt="Imgur" /></td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="2">Step 2 - Incoming Critiques</th>
  <tr>
</thead>
<tbody>
  <tr>
    <td>All external entities - albeit other neurons or the environment - have generated critiques of the central neuron and have, or are ready to, forward those critiques backwards through the network.</td>
    <td><img src="https://i.imgur.com/BrNBFQa.png" alt="Imgur" /></td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="2">Step 3 - Internalizing Critiques</th>
  <tr>
</thead>
<tbody>
  <tr>
    <td>Having received critiques from all external variables, the central neuron can begin to calculate it's own blame for the network's inaccuracy in the previous state.</td>
    <td><img src="https://i.imgur.com/bQxF8Kr.png" alt="Imgur" /></td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="2">Step 4 - Accepting Blame</th>
  <tr>
</thead>
<tbody>
  <tr>
    <td>Central neuron accepts the blame from the critiques and established it as its own error.</td>
    <td><img src="https://i.imgur.com/rLsE3Nn.png" alt="Imgur" /></td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="2">Step 5 - Forwarding Error & Triggering Weight Updates</th>
  <tr>
</thead>
<tbody>
  <tr>
    <td>Using its own error the central neuron can now allow previous neurons to update their weights and forward its error backwards through the network.</td>
    <td><img src="https://i.imgur.com/ggwIwIp.png" alt="Imgur" /></td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="2">Step 6 - Updating Weights</th>
  <tr>
</thead>
<tbody>
  <tr>
    <td>As neurons finish interpreting the central neuron's error, it's weights get updated.</td>
    <td><img src="https://i.imgur.com/48VTtXg.png" alt="Imgur" /></td>
  </tr>
</tbody>
</table>

<table>
<thead>
  <tr>
    <th colspan="2">Step 7 - Completion</th>
  <tr>
</thead>
<tbody>
  <tr>
    <td>At this point the central neuron is stable and updated - now ready for another round.</td>
    <td><img src="https://i.imgur.com/roAuIqx.png" alt="Imgur" /></td>
  </tr>
</tbody>
</table>