## vue2的响应式原理
好的，面试官您好。Vue 2 的响应式原理，简单来说，就是通过 `Object.defineProperty` 这个 JavaScript 内置的方法来劫持数据的 getter 和 setter，从而在数据发生变化时能够自动通知相关的依赖，并更新视图。

下面我将从以下几个方面详细阐述其工作流程：

**1. 核心：`Object.defineProperty`**

Vue 在初始化实例时，会对 `data` 对象中的每一个属性进行遍历，并使用 `Object.defineProperty` 将它们转换为 getter 和 setter。

*   **Getter（数据读取拦截）**: 当我们访问一个对象的属性时，比如 `vm.message`，实际上会触发该属性的 getter。Getter 除了返回属性值之外，还会进行**依赖收集**。也就是说，它会记录下是哪个“观察者”(Watcher) 在此刻读取了这个数据。
*   **Setter（数据修改拦截）**: 当我们修改一个对象的属性时，比如 `vm.message = 'new value'`，会触发该属性的 setter。Setter 在更新数据之后，会**通知**所有之前收集到的依赖（Watcher），告诉它们：“我变了，你们需要更新了！”

**2. 依赖收集：`Dep` (Dependency)**

为了更好地管理这些依赖关系，Vue 引入了 `Dep` 这个概念。

*   每个响应式属性在 `Object.defineProperty` 定义 getter/setter 时，都会关联一个 `Dep` 实例。
*   当 Watcher 读取数据触发 getter 时，当前的 Watcher 就会被添加到这个 `Dep` 实例的订阅者列表（`subs`）中。

**3. 观察者：`Watcher`**

`Watcher` 是连接数据变化和视图更新的桥梁。主要有以下几种 Watcher：

*   **Render Watcher**: 每个组件实例都会有一个对应的 Render Watcher。当组件渲染时，它会读取组件模板中所用到的响应式数据，从而触发这些数据的 getter，将自身（Render Watcher）添加到这些数据的 `Dep` 中。当这些数据发生变化时，`Dep` 会通知 Render Watcher，Render Watcher 就会调用组件的 `update` 方法，重新渲染视图。
*   **Computed Watcher**: 计算属性也有对应的 Watcher。它会监听其依赖的响应式数据，当依赖数据变化时，它会重新计算值，并通知依赖于该计算属性的其他 Watcher。
*   **User Watcher**: 用户通过 `vm.$watch` API 创建的 Watcher。当监听的数据变化时，执行用户定义的回调函数。

**4. 通知更新流程**

当一个响应式数据被修改时（触发 setter）：

*   Setter 会调用其关联 `Dep` 实例的 `notify()` 方法。
*   `Dep` 的 `notify()` 方法会遍历其订阅者列表（`subs`）中的所有 Watcher。
*   依次调用每个 Watcher 的 `update()` 方法。
*   Watcher 的 `update()` 方法通常不会立即执行更新操作，而是会将更新任务添加到一个异步队列中（Vue 的 nextTick 机制）。这样做是为了避免在同一事件循环中进行多次不必要的 DOM 更新，提高性能。
*   在下一个事件循环“tick”中，Vue 会清空这个异步队列，执行实际的 DOM 更新。

**5. 数组的特殊处理**

对于数组，`Object.defineProperty` 无法直接拦截到通过索引修改数组元素或改变数组长度的操作（例如 `arr = newValue` 或 `arr.length = newLength`）。

Vue 2 的解决方案是：

*   **重写数组方法**: Vue 修改了数组的原型，重写了像 `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse` 这些会改变原数组的方法。当调用这些方法时，除了执行原生的数组操作外，还会额外触发依赖通知，从而更新视图。
*   **`Vue.set` 和 `vm.$set`**: 对于通过索引直接修改数组元素或者向对象添加新属性的情况，需要使用 `Vue.set` (或 `this.$set`) 来确保这些变更也是响应式的。

**总结一下，Vue 2 的响应式原理可以概括为：**

*   通过 `Object.defineProperty` 劫持对象属性的 getter 和 setter。
*   在 getter 中进行依赖收集，将 Watcher 添加到 Dep 中。
*   在 setter 中通知 Dep，Dep 再通知所有相关的 Watcher 进行更新。
*   Watcher 负责执行具体的更新操作，通常是重新渲染组件或执行回调。
*   对于数组，通过重写部分原型方法和提供 `Vue.set` 来实现响应式。

这种机制使得开发者只需要关心数据的修改，Vue 会自动完成视图的同步更新，大大简化了数据驱动视图的开发模式。

当然，`Object.defineProperty` 自身也存在一些局限性，比如无法监听到对象属性的新增和删除，以及数组索引和长度的直接修改（这也是为什么需要 `Vue.set` 和 `Vue.delete` 以及重写数组方法的原因）。这些问题在 Vue 3 中通过使用 `Proxy` 得到了更好的解决。

以上就是我对 Vue 2 响应式原理的理解。

## vue3的响应式原理
好的，面试官您好。Vue 3 的响应式原理相较于 Vue 2 有了根本性的改变，它从 `Object.defineProperty` 转向了基于 JavaScript ES6 的 `Proxy` 实现。这带来了更全面、更高效的响应式能力。

下面我将从几个关键点来阐述 Vue 3 的响应式原理：

**1. 核心：ES6 `Proxy`**

Vue 3 使用 `Proxy` 对象来创建响应式数据。`Proxy` 可以理解为在目标对象之前架设一层“拦截”，外界对该对象的访问，都必须先通过这层拦截，因此提供了一种机制，可以对外界的访问进行过滤和改写。

*   **拦截粒度更广**: 与 `Object.defineProperty` 只能劫持对象属性的 `get` 和 `set` 不同，`Proxy` 可以拦截多达 13 种操作，包括属性的读取、设置、删除、`in` 操作符、`for...in` 循环等等。这意味着 Vue 3 可以天然地监听到对象属性的新增和删除，以及数组索引的修改和 `length` 属性的改变，不再需要像 Vue 2 那样使用 `Vue.set` 或 `this.$set` 以及重写数组方法。
*   **直接操作原对象**: `Proxy` 是对整个对象进行代理，而不是像 `Object.defineProperty` 那样需要遍历对象的所有属性分别进行定义。

**2. `Reflect` 的配合**

在 `Proxy` 的拦截器方法 (handler) 中，通常会使用 `Reflect` 对象的方法来完成对原对象的操作。这样做有几个好处：

*   **规范性**: `Reflect` 上的方法与 `Proxy` handler 拦截的方法一一对应，使得代码更易于理解和维护。
*   **确保正确的 `this` 指向**: 某些情况下，直接调用目标对象的方法可能会导致 `this` 指向不正确，而 `Reflect` 方法可以确保 `this` 正确指向代理的目标对象。
*   **默认行为**: `Reflect` 方法提供了目标对象的默认行为，即使我们不进行任何额外操作，也可以通过 `Reflect` 调用来完成原始操作。

**例如，一个简单的 `get` 和 `set` 拦截：**

```javascript
const target = { message: 'hello' };
const handler = {
    get(target, key, receiver) {
        console.log(`Getting property ${key}`);
        // 依赖收集
        track(target, key);
        return Reflect.get(target, key, receiver);
    },
    set(target, key, value, receiver) {
        console.log(`Setting property ${key} to ${value}`);
        const oldValue = target[key];
        const result = Reflect.set(target, key, value, receiver);
        if (result && oldValue !== value) {
            // 触发更新
            trigger(target, key);
        }
        return result;
    }
};
const proxy = new Proxy(target, handler);
```

**3. 依赖收集 (`track`) 与派发更新 (`trigger`)**

Vue 3 的依赖收集和派发更新机制在概念上与 Vue 2 类似，但实现细节有所不同：

*   **`track(target, key)`**: 当在 `Proxy` 的 `get` 拦截器中读取响应式对象的属性时，会调用 `track` 函数。这个函数会记录当前的“副作用函数”（effect，类似于 Vue 2 中的 Watcher）与被读取的 `target` 对象的 `key` 之间的依赖关系。Vue 3 使用 `WeakMap` 来存储目标对象 (`target`) 到其属性依赖 (`Map<key, Set<effect>>`) 的映射。
    *   `targetMap (WeakMap)`: `target` => `depsMap (Map)`
    *   `depsMap (Map)`: `key` => `dep (Set<effect>)`
    *   `dep (Set)`: 存储所有依赖该属性的副作用函数。

*   **`trigger(target, key)`**: 当在 `Proxy` 的 `set` (或其他修改操作) 拦截器中修改响应式对象的属性时，会调用 `trigger` 函数。这个函数会根据 `target` 和 `key` 找到所有依赖该属性的副作用函数，并依次执行它们，从而实现视图更新或其他响应式行为。

**4. 响应式 API (`reactive`, `ref`, `computed` 等)**

Vue 3 提供了一系列基于 `Proxy` 的响应式 API：

*   **`reactive(object)`**: 接收一个普通对象，返回该对象的响应式代理。这是创建响应式对象的主要方式。返回的是一个 `Proxy` 对象。
*   **`ref(value)`**: 接收一个内部值（可以是基本类型或对象），返回一个响应式的、可变的 `ref` 对象。这个 `ref` 对象有一个 `.value` 属性，指向内部值。对于基本类型数据，Vue 3 使用 `ref` 来创建响应式。如果传入 `ref` 的是一个对象，内部实际上会调用 `reactive`。
    *   `ref` 之所以需要 `.value`，是因为 JavaScript 的 Proxy 只能代理对象，不能代理基本类型。`ref` 通过创建一个包含 `.value` 属性的对象来间接实现对基本类型的响应式追踪。
*   **`computed(getterOrOptions)`**: 创建一个计算属性。它会根据其依赖的响应式数据动态计算值，并且只有在依赖变化时才会重新计算。
*   **`watchEffect(effectFn)`**: 立即执行传入的函数，并响应式追踪其依赖，在依赖变更时重新运行该函数。
*   **`watch(source, callback, options)`**: 侦听一个或多个响应式数据源，并在数据源变化时执行回调函数。它提供了更细粒度的控制，比如惰性执行、深层侦听等。

**5. 性能提升**

*   **按需代理**: `Proxy` 是在访问时才进行代理，并且是懒代理的，只有当对象内部的属性被访问到时，才会进行深层对象的代理（如果需要的话）。
*   **更高效的依赖追踪**: Vue 3 的依赖追踪系统进行了优化，例如，组件级别的更新会更精确，减少了不必要的组件重新渲染。
*   **静态树提升 (Static Tree Hoisting)**: 对于模板中完全静态的部分，Vue 3 编译器会将其提升，这意味着它们只会被创建一次，并在后续的渲染中被复用，减少了虚拟 DOM 的 diff 开销。

**总结一下，Vue 3 的响应式原理可以概括为：**

*   **核心是 `Proxy`**: 利用 `Proxy` 对数据对象进行代理，实现对数据读写、删除等操作的全面拦截。
*   **`Reflect` 辅助操作**: 配合 `Reflect` 对象来安全、规范地执行对原对象的操作。
*   **更完善的依赖收集与派发机制**: 通过 `track` 和 `trigger` 函数，在 `Proxy` 的拦截器中精确地收集副作用函数 (effect) 的依赖，并在数据变化时高效地派发更新。
*   **更友好的 API**: 提供了 `reactive`、`ref` 等 API 来创建不同类型的响应式数据。
*   **性能优化**: `Proxy` 本身的特性以及 Vue 3 内部的优化带来了更好的性能表现。

相比 Vue 2，Vue 3 的响应式系统不仅解决了 `Object.defineProperty` 的一些固有缺陷，提供了更全面的响应能力，而且在性能和开发体验上也有显著提升。

以上就是我对 Vue 3 响应式原理的理解。

## 我怎么理解vue3中常提到的“副作用”？
好的，面试官您好。在 Vue 3 中，当我们谈论“副作用”（Side Effect），通常指的是**一个函数或操作，它在执行过程中，除了计算并返回一个值之外，还会对外部状态产生影响，或者与外部世界进行交互。** 在响应式系统的上下文中，副作用特指那些**依赖于响应式数据，并且当这些数据发生变化时需要重新执行的操作。**

为了更好地理解它，我们可以从以下几个层面来看：

1.  **概念来源与含义**
    *   “副作用”这个词来源于函数式编程。在纯函数中，函数的输出完全由其输入决定，并且不会改变任何外部状态。而有副作用的函数则不同，它们可能会修改全局变量、修改传入的参数（如果参数是引用类型）、执行 I/O 操作（如打印到控制台、发起网络请求、操作 DOM）等。
    *   在 Vue 的响应式系统中，当响应式数据发生变化时，我们希望某些代码能够自动重新运行以响应这些变化。这些需要自动重新运行的代码，就是所谓的“副作用”。

2.  **Vue 3 中副作用的具体表现**
    最典型的副作用就是**组件的渲染**：
    *   组件的 `render` 函数（或模板编译后的渲染函数）会读取响应式数据（如 `props`、`data`、`computed`）。
    *   当这些响应式数据发生变化时，`render` 函数需要重新执行，以生成新的虚拟 DOM，并最终更新到真实 DOM 上。这个“重新渲染”的过程就是一个副作用。

    除了组件渲染，还有其他常见的副作用：
    *   **`watchEffect(callback)`**: `callback` 函数本身就是一个副作用。它会立即执行一次，并在执行过程中追踪其依赖的响应式数据。当任何依赖数据变化时，`callback` 会被重新执行。
    *   **`watch(source, callback)`**: 当侦听的 `source` 数据发生变化时，执行的 `callback` 函数也是一个副作用。
    *   **`computed(getter)`**: `getter` 函数在首次计算或其依赖变化导致重新计算时，其执行过程也可以看作是为了产生一个新值的副作用（尽管它的主要目的是返回值，但其执行是由依赖变化驱动的）。

3.  **副作用函数 (Effect Function) 如何工作？**
    Vue 3 内部有一个核心的“副作用函数” (`effect` function) 的概念，它是实现响应式的基础。

    *   **注册与依赖收集 (`track`)**: 当我们定义一个副作用（比如一个 `watchEffect` 的回调，或者一个组件的渲染函数）时，Vue 会将其包装成一个特殊的“副作用函数”。当这个副作用函数首次执行时，它会读取响应式数据。这个读取操作会触发响应式对象的 `Proxy` 的 `get` 拦截器。在 `get` 拦截器中，Vue 会调用 `track` 函数，把当前正在执行的这个“副作用函数”收集起来，作为该响应式数据的一个依赖。
    *   **触发与重新执行 (`trigger`)**: 当某个响应式数据被修改时（例如 `proxy.foo = 'new value'`），会触发 `Proxy` 的 `set` 拦截器。在 `set` 拦截器中，Vue 会调用 `trigger` 函数。`trigger` 函数会查找所有依赖于刚刚被修改的数据的“副作用函数”，并重新执行它们。

4.  **与 Vue 2 的 `Watcher` 的关系**
    您可以将 Vue 3 中的“副作用函数”（effect）理解为 Vue 2 中 `Watcher` 的一个更底层、更通用的版本。Vue 2 中的 `Render Watcher`、`Computed Watcher`、`User Watcher` 都是特定场景下的依赖追踪和响应执行单元。Vue 3 的 `effect` 为这些提供了统一的基础。

5.  **为什么要关注“副作用”？**
    理解“副作用”的概念有助于我们理解 Vue 3 响应式系统是如何工作的：
    *   **明确性**: 它清楚地定义了哪些代码是需要对数据变化做出反应的。
    *   **自动化**: Vue 负责在正确的时间自动执行这些副作用，开发者无需手动管理更新。
    *   **性能**: Vue 可以通过精确追踪依赖，确保只有真正需要更新的副作用才会被执行，从而优化性能。

**总结一下：**

在 Vue 3 中，“副作用”是指那些**依赖于响应式数据并在这些数据变化时需要自动重新执行的函数或操作**。最典型的例子就是组件的渲染更新。Vue 通过 `Proxy` 拦截数据访问，使用 `track` 收集副作用的依赖，并在数据变化时通过 `trigger` 来重新执行这些副作用，从而构成了整个响应式系统的核心驱动力。

理解了“副作用”，就能更好地理解 Vue 是如何将数据变化与 DOM 更新、用户自定义逻辑等联系起来的。
