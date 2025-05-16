## inline元素的margin，padding会生效吗？
面试官先生/女士，关于 `inline` 元素的 `margin` 和 `padding` 是否生效，情况有些特殊：

**Padding (内边距):**

*   **水平方向 (`padding-left`, `padding-right`): 会生效**，并且会实际推开周围的内联内容。
*   **垂直方向 (`padding-top`, `padding-bottom`): 会生效，并且在视觉上可以看到背景和边框被撑开，但是它**不会**实际推开上下行的内联元素或块级元素。也就是说，它可能会与上下行的内容发生重叠。它不会改变元素的行高 (line-height) 所占据的空间。

**Margin (外边距):**

*   **水平方向 (`margin-left`, `margin-right`): 会生效**，并且会实际推开周围的内联内容。
*   **垂直方向 (`margin-top`, `margin-bottom`): 不会生效**。设置了也没有任何效果。

**总结一下：**

| 属性           | 水平方向 (left/right) | 垂直方向 (top/bottom)               |
| :------------- | :-------------------- | :---------------------------------- |
| **`padding`**  | 生效，推开内容        | 生效 (视觉上)，但不推开其他行/块元素 |
| **`margin`**   | 生效，推开内容        | **不生效**                          |

**为什么会这样？**

这与 `inline` 元素的特性有关。`inline` 元素在文档流中是水平排列的，它们的高度由其内容（以及 `line-height`）决定，并且它们不会打断文本流。

*   水平方向的 `padding` 和 `margin` 符合这种水平流动的特性，所以它们可以有效地推开周围的内容。
*   垂直方向上，如果 `inline` 元素的 `padding` 或 `margin` 能够推开其他行，就会破坏行框 (line box) 的模型和文档的垂直流。因此，规范规定 `inline` 元素的垂直 `margin` 无效，而垂直 `padding` 虽然视觉上有效，但不会影响布局中其他元素的位置。

**如果希望垂直方向的 `margin` 和 `padding` 完全生效并影响布局，通常可以考虑以下方法：**

1.  将元素设置为 `display: inline-block;`：这样元素既有 `inline` 元素的行内排列特性，又能像 `block` 元素一样设置宽高和完整的 `margin`/`padding`。
2.  将元素设置为 `display: block;`：这样元素会独占一行，并且可以完全控制其 `margin` 和 `padding`。

希望这个解释清楚了！

## flex1和flex2区别
面试官先生/女士，`flex: 1` 和 `flex: 2` 是 CSS Flexbox 布局中 `flex` 属性的简写值，它们主要用来控制弹性项目（flex item）如何在其容器（flex container）中分配剩余空间。

要理解它们的区别，首先需要知道 `flex` 这个简写属性通常代表三个子属性：

1.  **`flex-grow`**: 定义项目的放大比例。默认为 `0`，即如果存在剩余空间，也不放大。
2.  **`flex-shrink`**: 定义项目的缩小比例。默认为 `1`，即如果空间不足，项目将缩小。
3.  **`flex-basis`**: 定义在分配多余空间之前，项目占据的主轴空间（main size）。浏览器会先根据这个属性计算项目的初始大小。它可以是一个长度（如 `20%`, `5rem` 等）或关键字 `auto`（项目的本来大小）或 `content`（基于内容自动调整）。

**当 `flex` 属性只设置一个无单位的数字时，例如 `flex: 1` 或 `flex: 2`，它会被解析为：**

*   `flex-grow`: 这个数字本身。
*   `flex-shrink`: `1` (默认值)。
*   `flex-basis`: `0%` (或者在某些旧规范/浏览器中是 `0`，但效果类似，表示项目没有初始尺寸，完全依赖于弹性分配)。

所以：

*   **`flex: 1` 等同于 `flex: 1 1 0%` (或 `flex-grow: 1; flex-shrink: 1; flex-basis: 0%;`)**
*   **`flex: 2` 等同于 `flex: 2 1 0%` (或 `flex-grow: 2; flex-shrink: 1; flex-basis: 0%;`)**

**它们的主要区别在于 `flex-grow` 的值：**

*   **`flex: 1`**: 项目的 `flex-grow` 值为 `1`。
*   **`flex: 2`**: 项目的 `flex-grow` 值为 `2`。

**这意味着：**

当弹性容器（flex container）在其主轴上存在剩余空间时：

1.  **`flex-basis: 0%`** 使得这些项目在计算空间分配时，初始大小被认为是 `0`。因此，容器中所有的剩余空间都会被用来分配给这些设置了 `flex-grow` 大于 `0` 的项目。
2.  **`flex-grow`** 的值决定了它们如何按比例分配这些剩余空间。
    *   如果一个容器内有两个项目，一个设置了 `flex: 1`，另一个设置了 `flex: 2`，那么：
        *   剩余空间会被分成 `1 + 2 = 3` 份。
        *   设置了 `flex: 1` 的项目会得到其中的 `1/3`。
        *   设置了 `flex: 2` 的项目会得到其中的 `2/3`。
    *   因此，设置了 `flex: 2` 的项目在分配剩余空间时，会比设置了 `flex: 1` 的项目分到两倍的空间（假设它们的 `flex-basis` 都是 `0%` 且 `flex-shrink` 行为一致）。

**举个例子：**

```html
<div style="display: flex; width: 600px; height: 100px; border: 1px solid black;">
  <div style="background-color: lightblue; flex: 1;">Item 1 (flex: 1)</div>
  <div style="background-color: lightcoral; flex: 2;">Item 2 (flex: 2)</div>
  <div style="background-color: lightgreen;">Item 3 (no flex grow)</div>
</div>
```

在这个例子中：
*   Item 3 没有设置 `flex-grow`（默认为0），所以它会占据其内容的自然宽度。
*   假设 Item 3 占据了 100px。那么剩余空间是 `600px - 100px = 500px`。
*   这 500px 的剩余空间会按照 `flex-grow` 的比例分配给 Item 1 和 Item 2。
*   Item 1 (`flex-grow: 1`) 会得到 `(1 / (1+2)) * 500px = 166.67px`。
*   Item 2 (`flex-grow: 2`) 会得到 `(2 / (1+2)) * 500px = 333.33px`。

**总结一下区别：**

*   **核心区别：** 在于它们定义了项目在弹性容器中**分配剩余空间的比例不同**。
*   **`flex: 1`** 表示项目将以 `1` 的比例因子参与剩余空间的分配。
*   **`flex: 2`** 表示项目将以 `2` 的比例因子参与剩余空间的分配，因此在同样条件下，它会比 `flex: 1` 的项目获得两倍的剩余空间。
*   两者都暗示了 `flex-shrink: 1` 和 `flex-basis: 0%`。

在实际应用中，`flex: 1` 常用于让一个或多个项目平均分配剩余空间（如果所有项目的 `flex-grow` 都为 `1`），或者让某个项目占据所有可用的剩余空间。而 `flex: 2` (或其他大于1的数字) 则用于实现更细致的按比例分配。

## css 垂直居中有什么方法？
CSS 垂直居中的方法有很多，适用于不同的场景。下面是一些常用且全面的方法：

**现代布局方法 (推荐)**

1.  **Flexbox (弹性盒子)**
    *   **原理**: 将父容器设置为 `display: flex`，然后使用 `align-items: center`。
    *   **优点**: 非常灵活，代码简洁，是现代布局的首选方案之一。可以轻松处理单个或多个子元素，子元素高度未知也没问题。
    *   **缺点**: 需要注意浏览器兼容性 (IE10+ 部分支持，IE11+ 良好支持)。
    *   **HTML**:
        ```html
        <div class="parent-flex">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-flex {
          display: flex;
          align-items: center; /* 垂直居中 */
          /* justify-content: center; /* 如果也需要水平居中 */
          height: 300px; /* 父容器需要有高度 */
          background-color: lightgray;
        }
        .child {
          width: 100px;
          height: 100px;
          background-color: lightcoral;
        }
        ```

2.  **Grid (网格布局)**
    *   **原理**: 将父容器设置为 `display: grid`，然后使用 `align-items: center` 或 `place-items: center` (同时垂直和水平居中)。
    *   **优点**: 非常强大，专为二维布局设计，代码简洁。
    *   **缺点**: 浏览器兼容性比 Flexbox 稍差 (IE 不支持，Edge 16+ 支持)。
    *   **HTML**:
        ```html
        <div class="parent-grid">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-grid {
          display: grid;
          align-items: center;    /* 垂直居中 */
          /* justify-items: center; /* 如果也需要水平居中 */
          /* 或者使用 place-items: center; (垂直和水平居中简写) */
          height: 300px; /* 父容器需要有高度 */
          background-color: lightgray;
        }
        .child {
          width: 100px;
          height: 100px;
          background-color: lightseagreen;
        }
        ```

**传统但仍然有效的方法**

3.  **绝对定位 + transform (子元素高度未知)**
    *   **原理**: 父容器相对定位，子元素绝对定位，`top: 50%`，然后通过 `transform: translateY(-50%)` 将其向上移动自身高度的一半。
    *   **优点**: 子元素高度未知时非常有用，兼容性良好 (transform 需要注意旧浏览器的前缀)。
    *   **缺点**: `transform` 可能会影响某些元素的渲染 (例如模糊)，或创建新的堆叠上下文。
    *   **HTML**:
        ```html
        <div class="parent-absolute-transform">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-absolute-transform {
          position: relative;
          height: 300px;
          background-color: lightgray;
        }
        .child {
          position: absolute;
          top: 50%;
          transform: translateY(-50%);
          /* left: 50%; transform: translate(-50%, -50%); /* 如果也需要水平居中 */
          width: 100px;
          /* height: 100px; /* 高度可以不固定 */
          background-color: lightpink;
        }
        ```

4.  **绝对定位 + 负 margin (子元素高度已知)**
    *   **原理**: 父容器相对定位，子元素绝对定位，`top: 50%`，然后通过 `margin-top: -(子元素高度/2)` 将其向上移动自身高度的一半。
    *   **优点**: 兼容性非常好。
    *   **缺点**: **必须知道子元素的精确高度**。
    *   **HTML**:
        ```html
        <div class="parent-absolute-margin">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-absolute-margin {
          position: relative;
          height: 300px;
          background-color: lightgray;
        }
        .child {
          position: absolute;
          top: 50%;
          height: 100px; /* 子元素高度必须已知 */
          margin-top: -50px; /* -(高度/2) */
          width: 100px;
          background-color: lightgoldenrodyellow;
        }
        ```

5.  **绝对定位 + `margin: auto` (子元素有固定宽高)**
    *   **原理**: 父容器相对定位，子元素绝对定位，设置 `top: 0; bottom: 0; margin-top: auto; margin-bottom: auto;` (或者简写 `margin: auto;` 如果同时水平居中)。
    *   **优点**: 代码简洁。
    *   **缺点**: **子元素必须有明确的 `height`** (或 `max-height` 且内容撑开)。父容器必须有高度。
    *   **HTML**:
        ```html
        <div class="parent-absolute-auto-margin">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-absolute-auto-margin {
          position: relative;
          height: 300px;
          background-color: lightgray;
        }
        .child {
          position: absolute;
          top: 0;
          bottom: 0;
          left: 0; /* 如果需要水平居中 */
          right: 0;/* 如果需要水平居中 */
          margin: auto; /* 垂直和水平居中 */
          /* 或者 margin-top: auto; margin-bottom: auto; 仅垂直 */
          width: 100px;
          height: 100px; /* 子元素高度必须已知 */
          background-color: lightblue;
        }
        ```

6.  **`display: table-cell`**
    *   **原理**: 将父元素设置为 `display: table`，子元素设置为 `display: table-cell` 并使用 `vertical-align: middle`。
    *   **优点**: 非常稳健，兼容性好，即使子元素高度未知也能工作。
    *   **缺点**: 如果有多个子元素，它们会像表格单元格一样并排。可能会需要额外的 HTML 包装元素。`table-cell` 的一些行为（如对 `margin` 的处理）可能与预期不同。
    *   **HTML**:
        ```html
        <div class="parent-table">
          <div class="child-cell">
            <div class="child">内容</div>
          </div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-table {
          display: table;
          width: 100%; /* table 默认宽度是内容宽度，可能需要指定 */
          height: 300px;
          background-color: lightgray;
        }
        .child-cell {
          display: table-cell;
          vertical-align: middle;
          /* text-align: center; /* 如果子元素内的文本也需要水平居中 */
        }
        .child {
          width: 100px;
          height: 100px;
          background-color: lightsalmon;
          margin: 0 auto; /* 如果 child-cell 设置了 text-align: center，并且 child 是块级，则需要这个来水平居中 child 本身 */
        }
        ```
        *简化版 (如果父元素直接作为 table，子元素作为 table-cell)*
        ```html
        <div class="parent-table-simple">
          <div class="child">内容</div>
        </div>
        ```
        ```css
        .parent-table-simple {
          display: table-cell; /* 父元素直接作为 table-cell */
          vertical-align: middle;
          width: 300px;  /* table-cell 需要宽度和高度才能表现像容器 */
          height: 300px;
          background-color: lightgray;
          text-align: center; /* 居中 inline 或 inline-block 的子元素 */
        }
        .child {
          display: inline-block; /* 或保持块级，但需要额外处理水平居中 */
          width: 100px;
          height: 100px;
          background-color: lightsalmon;
          /* 如果 child 是块级, .parent-table-simple 的 text-align:center 不起作用,
             需要在 child 上用 margin: 0 auto; (前提是父元素有宽度) */
        }
        ```

**特定场景的方法**

7.  **`line-height` (单行行内/行内块元素)**
    *   **原理**: 将子元素的 `line-height` 设置为与父容器的 `height` 相同。
    *   **优点**: 非常简单。
    *   **缺点**: **只适用于单行文本或单行行内/行内块元素**。多行文本会被拉伸。
    *   **HTML**:
        ```html
        <div class="parent-line-height">
          <span class="child-inline">单行文本</span>
          <img src="icon.png" class="child-inline-block" alt="icon">
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-line-height {
          height: 50px;
          line-height: 50px; /* 关键 */
          background-color: lightgray;
          text-align: center; /* 顺便水平居中行内内容 */
        }
        .child-inline {
          background-color: lightcyan;
        }
        .child-inline-block {
          vertical-align: middle; /* 确保图片基线对齐 */
          background-color: lightyellow;
        }
        ```

8.  **`vertical-align: middle` (配合辅助元素)**
    *   **原理**: 针对行内块 (`inline-block`) 元素。通过一个高度为 100% 的伪元素或实际的辅助 `inline-block` 元素，将行框撑开，然后让目标元素 `vertical-align: middle`。
    *   **优点**: 当你需要将一个 `inline-block` 元素与父容器的垂直中线对齐时有用。
    *   **缺点**: 需要额外的元素或伪元素，理解起来可能稍复杂。
    *   **HTML**:
        ```html
        <div class="parent-va">
          <span class="helper"></span><div class="child-ib">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-va {
          height: 300px;
          background-color: lightgray;
          text-align: center; /* 水平居中 inline-block 元素 */
        }
        .helper {
          display: inline-block;
          height: 100%;
          vertical-align: middle;
        }
        .child-ib {
          display: inline-block;
          vertical-align: middle;
          width: 100px;
          height: 100px;
          background-color: mediumpurple;
        }
        ```

**总结与选择**

*   **现代项目首选**: **Flexbox** 和 **Grid**。它们是为复杂布局而设计的，垂直居中只是其众多功能之一，代码通常更简洁、更易维护。
*   **子元素高度未知**:
    *   `Flexbox` / `Grid`
    *   绝对定位 + `transform`
    *   `display: table-cell`
*   **子元素高度已知**:
    *   除了上述方法，还可以用绝对定位 + 负 `margin`。
    *   绝对定位 + `margin: auto` (子元素需要固定宽高)。
*   **单行文本/行内元素**: `line-height` 是最简单直接的方法。
*   **兼容性要求高**:
    *   绝对定位 + 负 `margin` (如果高度已知)
    *   `display: table-cell`
    *   `line-height` (单行)

选择哪种方法取决于具体的布局需求、子元素特性（高度是否已知、是行内还是块级等）以及项目对浏览器兼容性的要求。

## css 水平垂直居中有什么方法？
好的，CSS 水平垂直居中的方法很多，这里将它们结合起来，介绍一些常见且全面的方案：

**现代布局方法 (首选推荐)**

1.  **Flexbox (弹性盒子)**
    *   **原理**: 父容器 `display: flex`，然后 `justify-content: center` (水平居中) 和 `align-items: center` (垂直居中)。
    *   **优点**: 非常灵活，代码简洁，处理单/多子元素、子元素尺寸未知都非常方便。
    *   **缺点**: 注意浏览器兼容性 (IE10+ 部分支持，IE11+ 良好支持)。
    *   **HTML**:
        ```html
        <div class="parent-flex">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-flex {
          display: flex;
          justify-content: center; /* 水平居中 */
          align-items: center;    /* 垂直居中 */
          height: 300px;          /* 父容器需要有高度 */
          width: 300px;           /* 父容器需要有宽度 (或者占满) */
          background-color: lightgray;
        }
        .child {
          width: 100px;
          height: 100px;
          background-color: lightcoral;
        }
        ```

2.  **Grid (网格布局)**
    *   **原理**: 父容器 `display: grid`，然后可以使用 `place-items: center` (同时水平和垂直居中)，或者分别设置 `justify-items: center` 和 `align-items: center` (如果子元素自己没有撑满网格单元，则需要 `justify-self: center` 和 `align-self: center` 在子元素上，或者更简单地在父元素上使用 `place-content: center` 如果只有一个网格项且想让它在父容器中心)。最简单的是 `place-items: center;`
    *   **优点**: 专为二维布局设计，非常强大，代码简洁。
    *   **缺点**: 浏览器兼容性比 Flexbox 稍差 (IE 不支持，Edge 16+ 支持)。
    *   **HTML**:
        ```html
        <div class="parent-grid">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS (最常用方法)**:
        ```css
        .parent-grid {
          display: grid;
          place-items: center; /* 水平垂直居中 */
          height: 300px;      /* 父容器需要有高度 */
          width: 300px;       /* 父容器需要有宽度 */
          background-color: lightgray;
        }
        .child {
          width: 100px;
          height: 100px;
          background-color: lightseagreen;
        }
        ```
    *   **CSS (另一种 Grid 方法，当只有一个子元素时)**:
        ```css
        .parent-grid-content {
          display: grid; /* 也可以是 inline-grid */
          place-content: center; /* 使内容区域在网格容器中居中 */
          height: 300px;
          width: 300px;
          background-color: lightgray;
        }
        .child {
          width: 100px;
          height: 100px;
          background-color: lightseagreen;
        }
        ```

**传统但仍然有效的方法**

3.  **绝对定位 + transform (子元素尺寸未知)**
    *   **原理**: 父容器相对定位，子元素绝对定位，`top: 50%; left: 50%`，然后 `transform: translate(-50%, -50%)` 将其向左上移动自身宽高的一半。
    *   **优点**: 子元素尺寸未知时非常有用，兼容性良好 (transform 需要注意旧浏览器的前缀)。
    *   **缺点**: `transform` 可能会影响某些元素的渲染或创建新的堆叠上下文。
    *   **HTML**:
        ```html
        <div class="parent-absolute-transform">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-absolute-transform {
          position: relative;
          height: 300px;
          width: 300px;
          background-color: lightgray;
        }
        .child {
          position: absolute;
          top: 50%;
          left: 50%;
          transform: translate(-50%, -50%);
          width: 100px; /* 宽度可以不固定 */
          height: 100px;/* 高度可以不固定 */
          background-color: lightpink;
        }
        ```

4.  **绝对定位 + 负 margin (子元素尺寸已知)**
    *   **原理**: 父容器相对定位，子元素绝对定位，`top: 50%; left: 50%`，然后 `margin-top: -(子元素高度/2)` 和 `margin-left: -(子元素宽度/2)`。
    *   **优点**: 兼容性非常好。
    *   **缺点**: **必须知道子元素的精确宽高**。
    *   **HTML**:
        ```html
        <div class="parent-absolute-margin">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-absolute-margin {
          position: relative;
          height: 300px;
          width: 300px;
          background-color: lightgray;
        }
        .child {
          position: absolute;
          top: 50%;
          left: 50%;
          width: 100px;  /* 子元素宽度必须已知 */
          height: 100px; /* 子元素高度必须已知 */
          margin-top: -50px;  /* -(高度/2) */
          margin-left: -50px; /* -(宽度/2) */
          background-color: lightgoldenrodyellow;
        }
        ```

5.  **绝对定位 + `margin: auto` (子元素有固定宽高)**
    *   **原理**: 父容器相对定位，子元素绝对定位，设置 `top: 0; bottom: 0; left: 0; right: 0; margin: auto;`。
    *   **优点**: 代码简洁。
    *   **缺点**: **子元素必须有明确的 `width` 和 `height`** (或 `max-width`/`max-height` 且内容撑开)。父容器必须有尺寸。
    *   **HTML**:
        ```html
        <div class="parent-absolute-auto-margin">
          <div class="child">内容</div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-absolute-auto-margin {
          position: relative;
          height: 300px;
          width: 300px;
          background-color: lightgray;
        }
        .child {
          position: absolute;
          top: 0;
          bottom: 0;
          left: 0;
          right: 0;
          margin: auto; /* 关键 */
          width: 100px;  /* 子元素宽度必须已知 */
          height: 100px; /* 子元素高度必须已知 */
          background-color: lightblue;
        }
        ```

6.  **`display: table-cell` (结合 `text-align` 和 `vertical-align`)**
    *   **原理**: 将父元素设置为 `display: table` (或 `inline-table`)，中间包装一层或直接将子元素设置为 `display: table-cell`，使用 `vertical-align: middle` 垂直居中。对于水平居中，如果子元素是 `inline` 或 `inline-block`，可以在 `table-cell` 元素上设置 `text-align: center`；如果子元素是块级，则在该子元素上设置 `margin: 0 auto`。
    *   **优点**: 非常稳健，兼容性好，即使子元素高度未知也能垂直居中。
    *   **缺点**: 结构可能稍复杂，`table-cell` 的一些行为与普通块级元素不同。
    *   **HTML (子元素是 inline-block 或需要额外 wrapper)**:
        ```html
        <div class="parent-table">
          <div class="child-cell"> <!-- 这一层是 table-cell -->
            <div class="child">内容</div> <!-- 实际内容，可以是 block 或 inline-block -->
          </div>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-table {
          display: table;
          width: 300px;
          height: 300px;
          background-color: lightgray;
        }
        .child-cell {
          display: table-cell;
          vertical-align: middle; /* 垂直居中 */
          text-align: center;    /* 水平居中 (对 inline/inline-block 子元素有效) */
        }
        .child {
          display: inline-block; /* 或者 block，但 text-align:center 对 block 无效 */
          width: 100px;
          height: 100px;
          background-color: lightsalmon;
          /* 如果 .child 是 display: block，则 text-align: center 需要去掉，
             并在 .child 上加 margin: 0 auto; */
        }
        ```
    *   **更简洁的方式 (如果子元素本身可以设为 inline-block)**:
        ```html
        <div class="parent-table-direct">
            <span class="child-inline-block">内容</span>
        </div>
        ```
        ```css
        .parent-table-direct {
            display: table-cell; /* 父级直接作为table-cell */
            vertical-align: middle;
            text-align: center;
            width: 300px;
            height: 300px;
            background-color: lightgray;
        }
        .child-inline-block {
            display: inline-block; /* 必须是inline-block才能响应text-align */
            width: 100px;
            height: 100px;
            background-color: lightsalmon;
        }
        ```

**特定场景的方法 (通常只适用于单行文本或行内元素)**

7.  **`line-height` + `text-align` (单行行内/行内块元素)**
    *   **原理**: 父容器的 `line-height` 设置为与 `height` 相同，实现垂直居中。`text-align: center` 实现水平居中。
    *   **优点**: 非常简单。
    *   **缺点**: **只适用于单行文本或单行行内/行内块元素**。多行文本会被拉伸或错位。
    *   **HTML**:
        ```html
        <div class="parent-line-height">
          <span class="child-inline">单行文本居中</span>
        </div>
        ```
    *   **CSS**:
        ```css
        .parent-line-height {
          height: 50px;
          width: 200px;
          line-height: 50px;   /* 关键: 垂直居中 */
          text-align: center;  /* 关键: 水平居中 */
          background-color: lightgray;
          border: 1px solid #ccc;
        }
        .child-inline {
          background-color: lightcyan;
          /* display: inline-block; 如果需要设置宽高 */
        }
        ```

**总结与选择**

*   **现代项目首选**: **Flexbox** 和 **Grid**。它们功能强大，代码清晰，易于维护。
*   **子元素尺寸未知**:
    *   `Flexbox` / `Grid`
    *   绝对定位 + `transform`
    *   `display: table-cell` (垂直居中较好，水平居中依赖子元素类型)
*   **子元素尺寸已知**:
    *   除了上述方法，还可以用绝对定位 + 负 `margin` 或绝对定位 + `margin: auto`。
*   **单行文本/行内元素**: `line-height` + `text-align` 是最简单直接的方法。
*   **兼容性要求极高**:
    *   绝对定位 + 负 `margin` (如果尺寸已知)
    *   `display: table-cell` (需注意其特性)
    *   `line-height` + `text-align` (单行)

在选择时，优先考虑使用 Flexbox 或 Grid，因为它们是为现代 Web 布局而设计的。如果需要兼容非常旧的浏览器，再考虑传统方法。

## 绝对定位、相对定位，它们相对的是父元素还是根元素？

*   **绝对定位 (absolute)**: 相对的是最近的已定位的父元素 (即 `position` 不为 `static` 的元素)。如果没有这样的父元素，则相对的是根元素 (`<html>` 或 `<body>`).
*   **相对定位 (relative)**: 相对的是元素自身的原始位置。它不会影响其他元素的布局，只是为其子元素提供一个新的定位上下文。
