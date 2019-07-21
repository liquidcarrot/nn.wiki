# Neuron Propagation

## Architecture

**Neuron**

| Property | Type | Default |
| --- | --- | --- |
| **`weights`** | `Map` |  |
| **`outgoing`** | `Map` |  |
| **`incoming`** | `Map` |  |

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