## Table of Contents

* [Part 1: Technology](#part-1-technology---back-to-top)
    * [Supporting Browser & Node.js](#supporting-browser--nodejs---back-to-top)
    * [Testing Browser & Node.js](#testing-browser--nodejs---back-to-top)
    * [Threading (Node)](#threading-node---back-to-top)
    * [Threading (Browser)](#threading-browser---back-to-top)
    * [Streaming (Node)](#streaming-node---back-to-top)
    * [Streaming (Browser)](#streaming-browser---back-to-top)
    * [Documentation (Markdown)](#documentation-markdown---back-to-top)
    * [Documentation (HTML)](#documentation-html---back-to-top)
* [Part 2: Architecture](#part-2-architecture---back-to-top)
    * [Connection](#connections---back-to-top)
    * [Neuron](#neurons---back-to-top)
    * [Group](#group---back-to-top)
    * [Network](#network---back-to-top)
    * [Team](#team---back-to-top)
    * [Population](#population---back-to-top)
    * [Environment](#environment---back-to-top)
    * [Data](#data---back-to-top)
    * [Bot](#bot---back-to-top)

# Part 1: Technology - _[Back to Top](#table-of-contents)_

### Supporting Browser & Node.js - _[Back to Top](#table-of-contents)_

**Articles**

- [Writing JavaScript Modules for Both Browser and Node.js](https://www.matteoagosti.com/blog/2013/02/24/writing-javascript-modules-for-both-browser-and-node/)
- [Publishing packages that can be used in browsers and Node](https://zellwk.com/blog/publishing-npm-packages-that-can-be-used-in-browsers-and-node/)
- [JavaScript module to run both in a browser and in Node.js](https://code-maven.com/javascript-module-to-run-in-browser-and-in-node)
- [Exports & Dynamic Dependencies for Node and the Browser](https://medium.com/@RICEaaron/exports-dynamic-dependencies-for-node-and-the-browser-19b0da328acb)

**Examples**

- [Grunt, Browserify, Jasmine, Node Example - Dynamically Importing Modules](https://github.com/amitayd/grunt-browserify-jasmine-node-example/blob/master/src/common/PersistentReaderWriter.js)
- [Highland.js - Streaming in Node.js & The Browser - Dynamically Exporting Modules](https://github.com/caolan/highland/blob/master/lib/global.js)

**Tools**

- [Browserify](http://browserify.org/)

### Testing Browser & Node.js - _[Back to Top](#table-of-contents)_

>TDD is best when implemented early - it saves lives, keeps users happy and secure, cures early-onset balding, reduces team-wide WTF's/minute, and makes your project look cool (i.e. `build | passing` tags).

**Articles**
- [How to Write a Library for Node.js and Browser with Mocha Unit Tests](https://github.com/emn178/blog/issues/3)
- [UI Testing with Puppeteer and Mocha — Part 1 (Getting Started)](https://medium.com/@ankit_m/ui-testing-with-puppeteer-and-mocha-part-1-getting-started-b141b2f9e21)
- [Running Mocha Tests as Native ES6 Modules in a Browser](https://medium.com/dailyjs/running-mocha-tests-as-native-es6-modules-in-a-browser-882373f2ecb0)
- [Using Mocha with Puppeteer](https://checklyhq.com/docs/browser-checks/using-mocha/)
- [Inject jQuery into Puppeteer Page](https://stackoverflow.com/questions/46987516/inject-jquery-into-puppeteer-page)
- [How to separate mocha tests in multiple files](https://www.alxolr.com/articles/how-to-separate-mocha-tests-in-multiple-files)

**Tools**
- https://www.npmjs.com/package/mocha
- https://www.npmjs.com/package/chai
- https://www.npmjs.com/package/puppeteer
- https://www.npmjs.com/package/nodeunit

### Threading (Node) - _[Back to Top](#table-of-contents)_

**Articles**
- [Node.js `cluster` Documentation](https://nodejs.org/dist/latest-v10.x/docs/api/cluster.html#cluster_cluster)
- [Node.js multithreading: What are Worker Threads and why do they matter?](https://blog.logrocket.com/node-js-multithreading-what-are-worker-threads-and-why-do-they-matter-48ab102f8b10/)
- [Multi threading and multiple process in Node.js](https://itnext.io/multi-threading-and-multi-process-in-node-js-ffa5bb5cde98)
- [Is it possible to achieve multithreading in nodejs?](https://stackoverflow.com/questions/40028377/is-it-possible-to-achieve-multithreading-in-nodejs)
- [What are the drawbacks of making a multi-threaded JavaScript runtime implementation?](https://softwareengineering.stackexchange.com/questions/315454/what-are-the-drawbacks-of-making-a-multi-threaded-javascript-runtime-implementat)
- [Optimising* Node.js for Speed: Part 3](https://medium.com/@psiphi75/optimising-node-js-for-speed-part-3-aebd1c37fe6c)

**Tools**
- https://www.npmjs.com/package/worker-farm

### Threading (Browser) - _[Back to Top](#table-of-contents)_

**Articles**
- [Run web worker with a function, rather than external file](http://jsbin.com/xaduhutofe/edit?js,console)
- [MDN `Worker` Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Worker)
- [MDN `navigator.hardwareConcurrency` Documentation](https://developer.mozilla.org/en-US/docs/Web/API/NavigatorConcurrentHardware/hardwareConcurrency)
- [Get number of CPU cores in JavaScript?](https://stackoverflow.com/questions/3289465/get-number-of-cpu-cores-in-javascript)
- [The Basics of Web Workers](https://www.html5rocks.com/en/tutorials/workers/basics/)
- [Naming a Web Worker for Future Reference](https://stackoverflow.com/questions/44885803/can-you-assign-a-name-to-a-web-worker)

**Examples**
- http://jsfiddle.net/unKCK/
- [JavaScript Web Workers in w/ One File](https://stackoverflow.com/questions/5408406/web-workers-without-a-separate-javascript-file#answer-6454685)

**Tools**
- https://www.npmjs.com/package/multithread.js

### Streaming (Node) - _[Back to Top](#table-of-contents)_

**Tools**
- https://github.com/caolan/highland

### Streaming (Browser) - _[Back to Top](#table-of-contents)_

**Tools**
- https://github.com/caolan/highland

### Documentation (Markdown) - _[Back to Top](#table-of-contents)_

**Tools**

- https://www.npmjs.com/package/jsdoc-to-markdown

### Documentation (HTML) - _[Back to Top](#table-of-contents)_

**Articles**

- [How to JSDoc](https://www.akshatsharma.com/posts/how%20to%20jsdoc/index.html)
- [Auto-Generated Documentation Tools for JavaScript](https://dev.to/joelnet/lets-talk-about-auto-generated-documentation-tools-for-javascript-49ol)

**Tools**

- https://www.npmjs.com/package/toast-jsdoc

# Part 2: Architecture - _[Back to Top](#table-of-contents)_

**Serialization vs Parallelization vs Streaming vs Threading Table**

Neural networks consist, primarily, of A LOT of neurons running _dot product_ operations on data or results of "previous" neurons in the network and the _squashing_ said _dot product_ somehow - e.g. sigmoid function, ReLU function, etc. To run neural networks efficiently, we developers try to run operations in parallel using GPUs whenever possible. Here's a table outlining when the different `dot` and `squash` operations can be run in parallel (w/ GPUs).

| Abstraction | Function | Serial | Parallel |
| --- | --- | --- | --- |
| Neuron | `dot` | `true` | `true` |
| Neuron | `squash` | `true` | `false` | 
| Group | `dot` | `true` | `true` |
| Group | `squash` | `true` | `true` |
| Network | `dot` | `true` | `true` |
| Network | `squash` | `true` | `true` |

**Streaming vs ELT**

Much like CPU vs GPU computing streaming and threading are complementary techniques that can further accelerate the speed at which a tool "runs". When using neural networks it's important that we squeeze out every computational resource that we can. Streaming allows us to consume less data and limit the amount of data that we consume per unit of time; threading allows us to process the data faster. Below we have a list of when we can use each technique.

| Abstraction | Streaming | Threading |
| --- | --- | --- |
| Neuron | `false` | `false` |
| Group | `false` | `true` |
| Network | `true` | `true` |

### Connections - _[Back to Top](#table-of-contents)_
>Connections help track relationships between _Neurons_ or _Groups_ and move information among them.

### Neurons - _[Back to Top](#table-of-contents)_
>Neurons are the basic building block of neural networks - and cognition, in general.

### Group - _[Back to Top](#table-of-contents)_
>Groups are an abstraction to handle a collection of _Neurons_ or other_Group_.

### Network - _[Back to Top](#table-of-contents)_
>Networks serve as the first unit of cognition and a collection of _neurons_ and _groups_ tied together.

### Team - _[Back to Top](#table-of-contents)_
>Teams serve as a collection of _networks_ working together to solve a group of problems.

### Population - _[Back to Top](#table-of-contents)_
>Population is an abstraction to handle a collection of _Networks_ or _Teams_.

### Environment - _[Back to Top](#table-of-contents)_
>Environment is standardized API that _Populations_, _Teams_, and _Networks_ can consume to train or learn.

### Data - _[Back to Top](#table-of-contents)_
>Data is a utility API for _Environments_, _Populations_, _Teams_, and _Networks_ to train or learn from data.

### Bot - _[Back to Top](#table-of-contents)_
>Bot is an abstraction of _Data_, _Environment_, _Population_, _Teams_, and _Networks_ that focuses on non-technical ease-of-use.