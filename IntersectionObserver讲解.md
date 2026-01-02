# 我要学习一下js 中的 intersection observer

好的，我们来一起学习一下 JavaScript 中的 `Intersection Observer` API。

### 什么是 Intersection Observer？

`Intersection Observer`（交叉观察器）是一个现代浏览器 API，它提供了一种异步观察目标元素与其祖先元素或顶级文档视窗（viewport）交叉状态变化的方法。 简单来说，你可以用它来监测一个元素是否进入了屏幕的可视区域。

过去，要实现这样的功能，开发者通常需要监听滚动事件 (`scroll`)，并在事件处理函数中调用元素的 `getBoundingClientRect()` 方法来判断其位置。这种做法不仅复杂，而且由于 `scroll` 事件触发频繁，可能会导致性能问题。 `Intersection Observer` 的出现就是为了以更高效、更简洁的方式解决这个问题。

### 为什么要使用 Intersection Observer？

主要优势在于**性能**和**易用性**。

*   **性能更优**：它将繁重的计算任务交由浏览器在后台处理，避免了在主线程上频繁地进行位置计算，从而减少了性能开销，让网页滚动更流畅。
*   **代码简洁**：相比于传统的滚动事件监听，使用 `Intersection Observer` 的代码更加直观和简洁。

### 核心概念

要理解 `Intersection Observer`，你需要了解以下几个核心概念：

1.  **Target（目标元素）**：你想要观察的那个 DOM 元素。
2.  **Root（根元素）**：作为参照物的元素，目标元素将与这个“根元素”的边界发生交叉。 它可以是目标元素的任何一个祖先元素，或者在不指定（或设为 `null`）的情况下，默认为浏览器的视窗。
3.  **Callback（回调函数）**：当目标元素与根元素的交叉状态发生变化时，这个函数就会被执行。
4.  **Intersection Ratio（交叉比例）**：目标元素可见部分的比例，是一个介于 0.0 和 1.0 之间的值。

### 如何使用 Intersection Observer？

使用起来主要分为三步：创建观察器、指定目标、开始观察。

#### 1. 创建观察器

首先，你需要创建一个 `IntersectionObserver` 的实例。它的构造函数接收两个参数：一个回调函数和一个可选的配置对象（options）。

```javascript
let options = {
  root: null, // 根元素，null 表示视窗
  rootMargin: '0px', // 根元素的边距
  threshold: 0.5 // 交叉比例阈值
};

let observer = new IntersectionObserver(callback, options);
```

**配置对象 (options) 解析**：

*   `root`: 指定根元素。默认为浏览器视窗。
*   `rootMargin`: 用来扩大或缩小 `root` 的边界范围，语法类似 CSS 的 `margin` 属性，例如 `"10px 20px 30px 40px"`。 正值会扩大边界，负值会缩小边界。
*   `threshold`: 一个数字或数字数组，范围在 0.0 到 1.0 之间。 它定义了当目标元素的可见比例达到多少时触发回调函数。例如，`0.5` 表示当目标元素至少有 50% 可见时触发回调；`[0, 0.5, 1]` 表示在目标元素刚进入、50% 可见以及完全可见时都会触发回调。

#### 2. 定义回调函数

回调函数会在观察的目标元素进入或离开 `root` 元素设定的边界时被调用。它接收两个参数：`entries` 和 `observer`。

```javascript
let callback = (entries, observer) => {
  entries.forEach(entry => {
    // entry 描述了一个被观察元素的信息
    if (entry.isIntersecting) {
      // 元素进入了可视区域
      console.log('元素可见了:', entry.target);
      
      // 例如，在这里添加动画类
      entry.target.classList.add('visible');

      // 如果只想触发一次，可以停止观察
      observer.unobserve(entry.target);
    } else {
      // 元素离开了可视区域
      console.log('元素不可见了:', entry.target);
    }
  });
};
```

*   `entries`：一个数组，包含了所有触发状态变化的目标元素的信息（`IntersectionObserverEntry` 对象）。
*   `IntersectionObserverEntry` 对象的主要属性：
    *   `isIntersecting`: 一个布尔值，如果目标元素与根元素交叉，则为 `true`。 这是最常用的属性。
    *   `target`: 被观察的目标元素。
    *   `intersectionRatio`: 目标元素的可见比例。

#### 3. 指定目标并开始观察

创建好观察器后，你需要告诉它要观察哪个（或哪些）元素。

```javascript
// 假设这是我们想观察的元素
const targetElement = document.querySelector('.my-element');

// 开始观察
observer.observe(targetElement);
```

你也可以使用 `unobserve()` 方法来停止对特定元素的观察，或者使用 `disconnect()` 来停止对所有元素的观察。

### 常见应用场景

`Intersection Observer` 非常实用，常见的应用场景包括：

*   **图片或内容的懒加载 (Lazy Loading)**：当图片滚动到可视区域时才开始加载，以提升页面初始加载速度。
*   **实现无限滚动 (Infinite Scrolling)**：当页面底部的加载提示元素进入可视区域时，加载更多内容。
*   **触发动画效果**：当元素滚动进入视窗时，为其添加 CSS 动画，让页面更具动感。
*   **计算广告的曝光量**：通过监测广告元素的可见性来判断其是否被用户看到。
*   **视频自动播放/暂停**：当视频进入可视区域时自动播放，离开时自动暂停。

# 回调函数 callback 里的第二个参数 observer 和 let observer = ... 是一个东西吗

是的，你说得完全正确！它们是同一个东西。

这是一个非常好的问题，因为它触及了 `Intersection Observer` API 设计的一个关键且非常有用的部分。

简单来说：

*   `let observer = new IntersectionObserver(...)` 这行代码创建了一个 `IntersectionObserver` 的**实例**，并将其存储在 `observer` 这个变量中。
*   回调函数 `callback(entries, observer)` 中的第二个参数 `observer`，是 API 内部在调用该回调时，**传入的对这个实例本身的引用**。

所以，在回调函数内部的 `observer` 和你在外部创建的 `observer` 实例指向的是内存中的同一个对象。

### 为什么这样设计？

将观察器实例自身作为参数传给回调函数，主要目的是为了方便在回调函数内部直接操作这个观察器。

最常见的用例就是：**当某个条件满足后，停止观察该元素**。

这对于只希望触发一次的动画或者懒加载场景非常重要，可以避免不必要的重复计算，从而提升性能。

### 代码示例

让我们来看一个实际的例子，比如当一个元素进入视窗后，为其添加一个动画类，并且之后就不再需要观察它了：

```javascript
// 选取需要观察的目标元素
const target = document.querySelector('.fade-in-element');

// 定义回调函数
const callback = (entries, observer) => {
  entries.forEach(entry => {
    // 检查元素是否进入了视窗
    if (entry.isIntersecting) {
      // 为目标元素添加动画类
      entry.target.classList.add('is-visible');
      console.log('元素可见，动画已触发！');

      // 使用回调函数传入的 observer 参数来停止观察
      // 这样可以确保动画只触发一次
      observer.unobserve(entry.target);
      console.log('已停止观察该元素。');
    }
  });
};

// 1. 创建观察器实例，并将其存储在名为 'myObserver' 的变量中
const myObserver = new IntersectionObserver(callback);

// 2. 开始观察目标元素
myObserver.observe(target);

// 在这个例子中，回调函数里的 'observer' 和外部的 'myObserver' 是完全相同的。
```

在这个例子里，当 `.fade-in-element` 元素进入屏幕时，回调函数被触发。我们添加了 `is-visible` 类，然后立即调用了 `observer.unobserve(entry.target)`。这里的 `observer` 就是我们创建的 `myObserver` 实例，这个调用告诉它：“你已经完成了对这个元素的任务，现在可以不用再管它了。”

# observer 实例常用的属性与方法

`IntersectionObserver` 实例本身非常简洁，其主要功能体现在方法上，而状态信息则通过属性提供。

下面是 `observer` 实例最常用的属性和方法：

### 主要方法

`IntersectionObserver` 实例有三个核心方法，用于控制观察行为。

#### 1. `observe(target)`
这是最重要的一个方法，用于**开始**对一个特定目标元素的观察。

*   **作用**：将一个 DOM 元素添加到观察器正在监视的目标集合中。
*   **参数**：`target` - 你想要观察的那个 DOM 元素节点。
*   **使用场景**：在你创建了观察器实例后，你需要明确告诉它要去“盯着”哪个元素，这时就调用此方法。你可以对同一个观察器实例多次调用 `observe()` 来监视多个目标元素。

**示例**：
```javascript
const observer = new IntersectionObserver(callback);
const target1 = document.querySelector('#section1');
const target2 = document.querySelector('.lazy-image');

// 开始观察第一个目标
observer.observe(target1);
// 开始观察第二个目标
observer.observe(target2);
```

#### 2. `unobserve(target)`
当某个元素不再需要被观察时，可以使用此方法**停止**对它的观察。

*   **作用**：从观察器的监视目标集合中移除一个特定的 DOM 元素。
*   **参数**：`target` - 你想要停止观察的那个 DOM 元素节点。
*   **使用场景**：
    *   **一次性动画**：当元素进入视窗并触发动画后，就可以停止观察，以节省资源。
    *   **懒加载**：当图片加载完成后，就不再需要观察它了。
    *   **动态移除的元素**：当一个 DOM 元素从页面上被移除时，最好也停止对它的观察，以避免内存泄漏。

**示例**：
```javascript
const callback = (entries, observer) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // 图片加载完成后
      entry.target.src = entry.target.dataset.src;
      // 停止观察该图片
      observer.unobserve(entry.target);
    }
  });
};
```

#### 3. `disconnect()`
这个方法会**完全关闭**观察器，使其停止观察所有目标元素。

*   **作用**：清空观察器的所有监视目标，让它停止工作。
*   **参数**：无。
*   **使用场景**：当页面或组件被销毁时，或者你确定不再需要这个观察器实例的任何功能时调用。这是一种很好的清理实践，可以防止潜在的性能问题和内存泄漏。

**示例**：
```javascript
// 假设在一个单页应用（SPA）中，用户离开了当前页面
// 在组件的销毁生命周期钩子中
function onComponentDestroy() {
  if (observer) {
    observer.disconnect();
  }
}
```

### 只读属性

`IntersectionObserver` 实例还包含一些只读属性，它们反映了你在创建观察器时传入的配置（`options`）。你不能修改这些属性，但可以读取它们来了解观察器的当前配置。

#### 1. `root`
返回创建观察器时指定的**根元素**（`root`）。如果创建时未指定或设为 `null`，则该属性返回 `null`，表示根是顶级文档的视窗。

**示例**：
```javascript
const options = { root: document.querySelector('.scroll-container') };
const observer = new IntersectionObserver(callback, options);

console.log(observer.root); // 输出 <div class="scroll-container">...</div>
```

#### 2. `rootMargin`
一个字符串，返回创建观察器时设置的根元素外边距（`rootMargin`），语法与 CSS 的 `margin` 属性相同。

**示例**：
```javascript
const options = { rootMargin: '50px 0px' };
const observer = new IntersectionObserver(callback, options);

console.log(observer.rootMargin); // 输出 "50px 0px 50px 0px" (浏览器会将其计算为完整的格式)
```

#### 3. `thresholds`
一个按升序排列的数组，包含了创建观察器时设置的所有阈值（`threshold`）。

**示例**：
```javascript
const options = { threshold: [0, 0.5, 1] };
const observer = new IntersectionObserver(callback, options);

console.log(observer.thresholds); // 输出 [0, 0.5, 1]
```

### 总结
总的来说，你最常打交道的是这三个方法：
*   用 **`observe()`** 来添加观察目标。
*   用 **`unobserve()`** 在回调函数内部停止对已完成任务的目标的观察。
*   用 **`disconnect()`** 在组件卸载或页面关闭时进行彻底清理。

# entry对象常用属性

好的，我们来详细解析一下回调函数中的 `entry` 对象。

首先要明确一点：`entry` 对象是一个 **`IntersectionObserverEntry`** 实例。它是一个纯粹的信息载体，只包含**只读属性**，**没有方法**。它描述了在交叉状态发生变化的那一刻，一个被观察的目标元素（target）与根元素（root）的交叉情况。

在回调函数 `(entries, observer) => { ... }` 中，`entries` 是一个包含了所有触发了状态变化的 `entry` 对象的数组。你通常会遍历这个数组来处理每一个发生变化的元素。

下面是 `entry` 对象最常用和最重要的属性：

---

### 1. `isIntersecting`
这是最核心、最常用的属性，没有之一。

*   **类型**：布尔值（`true` 或 `false`）。
*   **描述**：
    *   `true`：表示目标元素与根元素**正在交叉**（即目标元素至少有一个像素在根元素的可见区域内）。简单来说，就是“元素可见了”。
    *   `false`：表示目标元素与根元素**完全分离**（即目标元素已经完全移出根元素的可见区域）。简单来说，就是“元素不可见了”。
*   **使用场景**：绝大多数情况下，你只需要判断这个值是 `true` 还是 `false` 就可以决定要做什么了，比如添加/移除 CSS 类、加载图片等。

**示例**：
```javascript
entries.forEach(entry => {
  if (entry.isIntersecting) {
    // 元素进入了视窗，执行操作
    console.log(`${entry.target.id} 进入了视窗！`);
    entry.target.classList.add('animate');
  } else {
    // 元素离开了视窗，执行另一个操作
    console.log(`${entry.target.id} 离开了视窗！`);
    entry.target.classList.remove('animate');
  }
});
```

---

### 2. `target`
这个属性让你知道当前这个 `entry` 对应的是哪个 DOM 元素。

*   **类型**：DOM 元素节点。
*   **描述**：返回被观察的目标元素。
*   **使用场景**：当你用同一个观察器观察多个元素时，你需要通过 `entry.target` 来准确地操作那个触发了回调的特定元素。

**示例**：
```javascript
const images = document.querySelectorAll('img.lazy');
const observer = new IntersectionObserver((entries, observer) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      // 通过 entry.target 获取到具体的 img 元素
      const image = entry.target;
      image.src = image.dataset.src;
      // 不再观察这个已经加载的图片
      observer.unobserve(image);
    }
  });
});
images.forEach(img => observer.observe(img));
```

---

### 3. `intersectionRatio`
这个属性提供了更精确的可见性信息。

*   **类型**：数字（介于 0.0 和 1.0 之间）。
*   **描述**：表示目标元素的可见区域占其自身总面积的比例。
    *   `0.0` 表示完全不可见。
    *   `1.0` 表示完全可见。
    *   `0.5` 表示元素有 50% 的面积在可见区域内。
*   **使用场景**：当你需要根据元素的可见程度执行不同操作时非常有用。例如，只有当视频元素超过 75% 可见时才开始播放。这通常与 `threshold` 配置项结合使用。

**示例**：

```javascript
const options = { threshold: [0, 0.25, 0.5, 0.75, 1] };
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    console.log(`元素 ${entry.target.id} 的可见比例是: ${entry.intersectionRatio.toFixed(2)}`);
    if (entry.intersectionRatio > 0.75) {
      console.log('元素超过 75% 可见，可以上报广告曝光了！');
    }
  });
}, options);
```

---

### 4. `boundingClientRect`
提供了目标元素的位置和尺寸信息。

*   **类型**：一个 `DOMRectReadOnly` 对象。
*   **描述**：返回一个描述目标元素边界框的对象，其属性（`x`, `y`, `width`, `height`, `top`, `right`, `bottom`, `left`）与调用 `element.getBoundingClientRect()` 的返回值相同。
*   **使用场景**：当你需要知道元素在视窗中的确切位置时使用。

---

### 5. `rootBounds`
提供了根元素的位置和尺寸信息。

*   **类型**：一个 `DOMRectReadOnly` 对象。
*   **描述**：返回一个描述根元素（或视窗）矩形区域的对象。
*   **使用场景**：用于了解作为参照系的“容器”在页面中的位置和大小。

---

### 6. `intersectionRect`
提供了目标元素与根元素交叉区域的位置和尺寸信息。

*   **类型**：一个 `DOMRectReadOnly` 对象。
*   **描述**：返回一个描述目标元素可见部分（即交叉区域）的矩形对象。如果 `isIntersecting` 为 `false`，这个矩形的尺寸通常为零。
*   **使用场景**：比较高级的用法，例如你想在元素可见的部分绘制一个高亮框。

### 总结

在日常开发中，你最需要关注的是前三个属性：

*   **`isIntersecting`**：用于判断“是否可见”。
*   **`target`**：用于获取“是哪个元素”。
*   **`intersectionRatio`**：用于判断“可见了多少”。

这三个属性已经可以满足 99% 的需求，比如懒加载、无限滚动和触发动画等。其他属性则为需要进行更复杂位置计算的场景提供了便利。

# 用 intersectionObserver 实现一个 图片或内容的懒加载 (Lazy Loading)

当然！使用 `Intersection Observer` 实现图片或内容的懒加载是其最经典、最有效的应用场景之一。这种方法性能极高，代码也比传统的监听 `scroll` 事件要简洁得多。

下面是一个完整、可运行的示例，包含 HTML、CSS 和 JavaScript，并附有详细的步骤讲解。

### 示例：实现图片懒加载

我们将实现一个效果：页面上的图片在滚动到视窗（或靠近视窗）之前，不会加载，从而加快页面初始加载速度。

---

#### 第 1 步：HTML 结构

首先，我们需要准备好 HTML。关键点在于：
1.  `<img>` 标签的 `src` 属性不指向真实的图片地址，而是指向一个极小的占位符（比如一个 1x1 像素的透明 GIF，或者留空）。
2.  将真实的图片地址存储在一个自定义的 `data-*` 属性中，通常是 `data-src`。
3.  给所有需要懒加载的元素添加一个共同的类名，例如 `lazy`，方便我们用 JavaScript 选中它们。

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>图片懒加载示例</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>向下滚动查看图片懒加载效果</h1>
  <div class="container">
    <p>一些文本内容...</p>
    
    <!-- 图片1 -->
    <img class="lazy" 
         src="placeholder.gif" 
         data-src="https://picsum.photos/600/400?random=1" 
         alt="Random Image 1"
         width="600" height="400">

    <div class="spacer"></div>

    <!-- 图片2 -->
    <img class="lazy"
         src="placeholder.gif" 
         data-src="https://picsum.photos/600/400?random=2" 
         alt="Random Image 2"
         width="600" height="400">
         
    <div class="spacer"></div>

    <!-- 也可以懒加载内容块 -->
    <div class="lazy content-box">
      <h2>这是一个懒加载的内容块</h2>
      <p>这部分内容在进入视窗后才应用样式。</p>
    </div>

    <div class="spacer"></div>
    
    <!-- 图片3 -->
    <img class="lazy"
         src="placeholder.gif" 
         data-src="https://picsum.photos/600/400?random=3"
         alt="Random Image 3"
         width="600" height="400">
  </div>

  <script src="script.js"></script>
</body>
</html>
```
> **注意**：`width` 和 `height` 属性很重要，它们可以在图片未加载时就撑开空间，防止页面在图片加载后出现布局抖动。

---

#### 第 2 步：CSS 样式 (可选，但建议)

添加一些 CSS 可以让加载效果更平滑，比如一个淡入的动画。

`style.css`
```css
body {
  font-family: sans-serif;
  background-color: #f4f4f4;
}

.container {
  max-width: 600px;
  margin: 20px auto;
  padding: 20px;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.spacer {
  height: 800px; /* 用来撑开页面，制造滚动效果 */
}

/* 懒加载元素的初始样式 */
.lazy {
  opacity: 0;
  transition: opacity 0.5s ease-in-out;
  background-color: #e0e0e0; /* 图片未加载时的背景色 */
  display: block; /* 确保内容块也能正常显示 */
}

/* 加载完成后的样式 */
.lazy.loaded {
  opacity: 1;
  background-color: transparent; /* 移除背景色 */
}

.content-box {
  padding: 20px;
  border: 2px dashed #ccc;
}
```

---

#### 第 3 步：JavaScript 逻辑

这是实现懒加载的核心。我们将使用 `Intersection Observer` 来监视所有带有 `lazy` 类的元素。

`script.js`
```javascript
document.addEventListener("DOMContentLoaded", () => {
  // 1. 选中所有需要懒加载的元素
  const lazyElements = document.querySelectorAll('.lazy');

  // 2. 创建 Intersection Observer 的配置对象
  const options = {
    // root: null, // 使用默认的视窗作为根
    rootMargin: '0px 0px 200px 0px', // 在元素距离底部 200px 时就开始加载，提前准备
    threshold: 0.01 // 元素可见度超过 1% 就触发
  };

  // 3. 定义回调函数
  const lazyLoadCallback = (entries, observer) => {
    entries.forEach(entry => {
      // 如果元素进入了交叉区域（可见了）
      if (entry.isIntersecting) {
        const element = entry.target;

        // --- 处理图片 ---
        if (element.tagName === 'IMG') {
          // 将 data-src 的值赋给 src
          element.src = element.dataset.src;
          // 图片加载完成后再添加 'loaded' 类
          element.onload = () => {
            element.classList.add('loaded');
          };
        }
        
        // --- 处理其他内容块 ---
        else {
          element.classList.add('loaded');
        }

        // 4. 操作完成后，停止观察该元素，这是非常重要的一步！
        // 它可以节省资源，因为我们不需要再关心这个已经加载的元素了。
        observer.unobserve(element);
      }
    });
  };

  // 5. 创建并启动观察器
  const observer = new IntersectionObserver(lazyLoadCallback, options);

  // 6. 让观察器开始观察每一个懒加载元素
  lazyElements.forEach(element => {
    observer.observe(element);
  });
});
```

### 代码工作流程解析

1.  **获取目标**：首先，我们获取页面上所有带有 `.lazy` 类的元素。
2.  **配置观察器**：
    *   `rootMargin: '0px 0px 200px 0px'` 是一个优化技巧。它会扩大视窗的底部边界 200px，这意味着当图片距离进入视窗还有 200px 时，我们就会提前开始加载它。这样用户滚动页面时，很可能图片已经加载好了，体验更流畅。
    *   `threshold: 0.01` 表示只要元素有 1% 进入了视窗，就触发回调。
3.  **定义回调**：`lazyLoadCallback` 是核心逻辑所在。
    *   当一个被观察的元素满足了 `options` 设定的条件（进入了我们定义的“视窗”），这个函数就会执行。
    *   `entry.isIntersecting` 判断元素是否可见。
    *   如果是 `<img>` 标签，我们就把 `data-src` 的真实 URL 赋值给 `src`，浏览器就会开始下载图片。我们还监听了 `onload` 事件，确保在图片完全加载后再添加 `loaded` 类，以实现平滑的淡入效果。
    *   如果是其他元素（比如我们的 `content-box`），我们直接添加 `loaded` 类。
4.  **停止观察**：`observer.unobserve(element)` 是一个至关重要的性能优化。一旦图片或内容被加载，我们就没有必要再继续监视它了。调用此方法可以告诉观察器“这个任务完成了，不用再管它了”，从而释放资源。
5.  **启动观察**：最后，我们创建一个观察器实例，并用 `forEach` 循环让它开始 `observe` 我们选中的所有懒加载元素。

### 总结优势

*   **高性能**：浏览器在后台高效地处理交叉计算，完全不会阻塞主线程，使得页面滚动如丝般顺滑。
*   **代码简洁**：相比于监听 `scroll` 事件并手动计算元素位置，`Intersection Observer` 的代码更加声明式和易于维护。
*   **更省流量**：对于移动端用户，只有当他们真正滚动到内容区域时才加载图片，可以节省大量不必要的数据流量。
*   **配置灵活**：通过 `rootMargin` 和 `threshold`，你可以非常精确地控制加载时机。