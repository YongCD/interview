# CSS Grid 布局教程

CSS Grid 布局（Grid Layout）是一种强大的二维布局系统，可以让你轻松地创建复杂的网页布局。与 Flexbox（一维布局系统）不同，Grid 布局同时处理行和列。

## 基本概念

*   **网格容器 (Grid Container):** 应用 `display: grid` 或 `display: inline-grid` 的元素。
*   **网格项 (Grid Item):** 网格容器的直接子元素。
*   **网格线 (Grid Line):** 构成网格结构的水平和垂直分隔线。
*   **网格轨道 (Grid Track):** 两条相邻网格线之间的空间（即行或列）。
*   **网格单元格 (Grid Cell):** 两条相邻行网格线和两条相邻列网格线之间的空间，是网格的最小单位。
*   **网格区域 (Grid Area):** 由任意四条网格线包围的矩形区域，可以包含一个或多个网格单元格。

## 创建一个简单的网格

要开始使用 Grid 布局，首先需要将一个元素的 `display` 属性设置为 `grid` 或 `inline-grid`。

```html
<div class="grid-container">
  <div class="grid-item">1</div>
  <div class="grid-item">2</div>
  <div class="grid-item">3</div>
  <div class="grid-item">4</div>
  <div class="grid-item">5</div>
  <div class="grid-item">6</div>
</div>
```

```css
.grid-container {
  display: grid;
  /* 定义列宽 */
  grid-template-columns: auto auto auto; /* 创建三列，宽度自动 */
  /* 定义行高 */
  grid-template-rows: 100px 100px; /* 创建两行，高度为 100px */
  /* 定义列间距 */
  column-gap: 10px;
  /* 定义行间距 */
  row-gap: 10px;
  /* 或者使用 gap 缩写 */
  /* gap: 10px 10px; */ /* row-gap column-gap */
  /* gap: 10px; */ /* 如果行和列间距相同 */
  padding: 10px;
  background-color: #eee;
}

.grid-item {
  background-color: #007bff;
  color: white;
  padding: 20px;
  text-align: center;
  border: 1px solid #ccc;
}
```

## 定义网格结构

*   `grid-template-columns`: 定义网格的列数和宽度。
*   `grid-template-rows`: 定义网格的行数和高度。

你可以使用各种单位来定义轨道大小：
*   像素 (`px`)
*   百分比 (`%`)
*   `auto` (根据内容自动调整)
*   分数单位 (`fr`): 代表网格容器中可用空间的一部分。例如 `1fr 2fr` 表示第二列的宽度是第一列的两倍。
*   `minmax(min, max)`: 定义一个长度范围，表示轨道大小不能小于 `min`，也不能大于 `max`。
*   `repeat(count, size)`: 重复定义轨道。例如 `repeat(3, 1fr)` 等同于 `1fr 1fr 1fr`。
*   `repeat(auto-fill, size)`: 自动填充尽可能多的指定大小的轨道到容器中。当容器宽度变化时，轨道的数量会动态调整，但轨道本身的大小不变。如果剩余空间不足以容纳一个 `size` 的轨道，则该空间会留空。
*   `repeat(auto-fit, size)`: 与 `auto-fill` 类似，也是自动填充尽可能多的轨道。不同之处在于，当容器宽度变化导致出现剩余空间时，`auto-fit` 会将这些空轨道折叠（视为零宽度），并将剩余空间分配给已填充的轨道（如果轨道大小是灵活单位如 `fr`）。如果轨道大小是固定单位，则剩余空间会留在末尾。

**命名网格线:**

你可以在定义 `grid-template-columns` 和 `grid-template-rows` 时，使用方括号 `[]` 为网格线命名。一条线可以有多个名称。

```css
.container {
  display: grid;
  grid-template-columns: [col1-start] 1fr [col2-start] 2fr [col3-start col3-end]; /* 定义列和列线名称 */
  grid-template-rows: [row1-start] 100px [row2-start] auto [row2-end]; /* 定义行和行线名称 */
}
```

命名后，可以在放置网格项时使用这些名称代替数字编号：

```css
.item {
  grid-column-start: col1-start;
  grid-column-end: col3-start;
  grid-row-start: row2-start;
  grid-row-end: row2-end;
  /* 缩写: grid-column: col1-start / col3-start; */
  /* 缩写: grid-row: row2-start / row2-end; */
  /* 缩写: grid-area: row2-start / col1-start / row2-end / col3-start; */
}
```

如果多条线具有相同的名称，你可以通过名称和数字来指定，例如 `col-start 2` 表示第二个名为 `col-start` 的线。你也可以使用 `span` 关键字与命名线结合，例如 `grid-column-end: span 2 col-start;` 表示从当前列线开始，跨越到第二个名为 `col-start` 的线结束。

**示例:**

```css
.grid-container {
  display: grid;
  /* 创建三列，第一列 100px，第二列自动，第三列占剩余空间的 1 份 */
  grid-template-columns: 100px auto 1fr;
  /* 创建两行，高度自动 */
  grid-template-rows: auto auto;
  gap: 15px;
}

.grid-container-auto-fill {
  display: grid;
  /* 容器宽度允许的情况下，尽可能多地填充 100px 宽的列 */
  grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  gap: 10px;
  border: 1px solid red; /* 方便观察 */
  padding: 5px;
}

.grid-container-auto-fit {
  display: grid;
  /* 与 auto-fill 类似，但会拉伸现有轨道以填充剩余空间 */
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 10px;
  border: 1px solid blue; /* 方便观察 */
  padding: 5px;
}
```

## 放置网格项

默认情况下，网格项会自动放置在可用的单元格中。你也可以手动指定网格项的位置和跨度。

*   `grid-column-start`, `grid-column-end`: 定义网格项在哪条列网格线开始和结束。
*   `grid-row-start`, `grid-row-end`: 定义网格项在哪条行网格线开始和结束。
*   `grid-column`: `grid-column-start` 和 `grid-column-end` 的缩写。
*   `grid-row`: `grid-row-start` 和 `grid-row-end` 的缩写。
*   `grid-area`: 可以同时指定行和列的开始/结束线，或者引用一个命名网格区域。

**使用 `span` 关键字:**

除了指定具体的网格线编号，你还可以使用 `span` 关键字来定义网格项应该跨越多少个轨道（列或行）。

*   `grid-column-end: span <number>`: 从 `grid-column-start` 定义的线开始，向右跨越 `<number>` 个列轨道。
*   `grid-row-end: span <number>`: 从 `grid-row-start` 定义的线开始，向下跨越 `<number>` 个行轨道。
*   `grid-column: span <number>`: 如果只提供 `span`，它通常与 `grid-column-start: auto` 结合，意味着从自动放置的位置开始跨越 `<number>` 列。
*   `grid-row: span <number>`: 类似地，从自动放置的位置开始跨越 `<number>` 行。
*   `grid-column: <start-line> / span <number>`: 从指定的 `<start-line>` 开始，跨越 `<number>` 列。
*   `grid-row: <start-line> / span <number>`: 从指定的 `<start-line>` 开始，跨越 `<number>` 行。

**示例 (使用网格线编号和 span):**

```css
.item1 {
  /* 从第 1 条列线开始，到第 3 条列线结束 (跨越两列) */
  grid-column-start: 1;
  grid-column-end: 3;
  /* 从第 1 条行线开始，到第 2 条行线结束 (占据第一行) */
  grid-row-start: 1;
  grid-row-end: 2;
  /* 缩写: grid-column: 1 / 3; grid-row: 1 / 2; */
  /* 更简洁的缩写: grid-area: 1 / 1 / 2 / 3; (row-start / col-start / row-end / col-end) */
}

.item2 {
  /* 从第 3 条列线开始，跨越 2 列 */
  grid-column-start: 3;
  grid-column-end: span 2; /* 等同于 grid-column-end: 5; */

  /* 从第 2 条行线开始，跨越 1 行 */
  grid-row-start: 2;
  grid-row-end: span 1; /* 等同于 grid-row-end: 3; */
}

.item3 {
  /* 从自动放置的位置开始，跨越 3 列 */
  grid-column: span 3;
}
```

## 命名网格区域 (grid-template-areas)

使用 `grid-template-areas` 属性可以为网格布局定义命名的区域，使布局更直观。

```css
.grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  grid-template-rows: auto auto auto;
  gap: 10px;
  grid-template-areas:
    "header header header"
    "sidebar main main"
    "footer footer footer";
}

.header { grid-area: header; background-color: lightblue; }
.sidebar { grid-area: sidebar; background-color: lightcoral; }
.main { grid-area: main; background-color: lightgreen; }
.footer { grid-area: footer; background-color: lightsalmon; }
```

```html
<div class="grid-container">
  <div class="header">Header</div>
  <div class="sidebar">Sidebar</div>
  <div class="main">Main Content</div>
  <div class="footer">Footer</div>
</div>
```

## 自动放置流程 (grid-auto-flow)

`grid-auto-flow` 属性控制着没有明确指定位置的网格项（自动放置项）是如何被放入网格布局中的。

*   `row` (默认值): 自动放置的网格项会优先填充每一行，必要时添加新行。
*   `column`: 自动放置的网格项会优先填充每一列，必要时添加新列。
*   `dense`: "密集"打包算法。如果后面出现了较小的网格项，它会尝试去填充布局中较早出现的空白单元格。这可能会导致网格项的显示顺序与其在 DOM 中的顺序不同。

**示例:**

```css
.grid-container-row {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  grid-template-rows: repeat(2, 100px);
  grid-auto-flow: row; /* 默认行为 */
  gap: 5px;
}

.grid-container-column {
  display: grid;
  /* 注意：为了更好地展示 column flow，通常需要显式定义行数或让行自动增长 */
  grid-template-columns: repeat(2, 100px);
  grid-template-rows: repeat(3, 100px); 
  grid-auto-flow: column;
  gap: 5px;
}

.grid-container-dense {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  grid-template-rows: repeat(2, 100px);
  grid-auto-flow: row dense; /* 优先填行，并尝试填充空隙 */
  gap: 5px;
}

.grid-item-span2 {
  grid-column: span 2;
  background-color: lightcoral; /* 仅为区分 */
  color: white;
}

/* HTML 结构 (示例) */
/* 
<div class="grid-container-dense">
  <div class="grid-item">1</div>
  <div class="grid-item grid-item-span2">2 (spans 2 cols)</div>
  <div class="grid-item">3</div> 
  <div class="grid-item">4</div> 
</div> 
*/
/* 在 dense 模式下，项 3 和 4 可能会尝试填充由项 2 在第一行留下的空隙 */
```

## 对齐

Grid 布局提供了强大的对齐功能，可以在网格容器内对齐所有网格项，也可以在单元格内对齐单个网格项。

*   **容器内对齐 (适用于所有项):**
    *   `justify-content`: 沿行轴（主轴）对齐网格。
    *   `align-content`: 沿列轴（交叉轴）对齐网格。
    *   `place-content`: `align-content` 和 `justify-content` 的缩写。第一个值设置 `align-content`，第二个值设置 `justify-content`。如果只提供一个值，则同时设置两者。
        *   语法: `place-content: <align-content> [<justify-content>]?`
        *   示例: `place-content: center space-between;` (等同于 `align-content: center; justify-content: space-between;`)
        *   示例: `place-content: center;` (等同于 `align-content: center; justify-content: center;`)
*   **单元格内对齐 (适用于所有项):**
    *   `justify-items`: 沿行轴对齐单元格内容。
    *   `align-items`: 沿列轴对齐单元格内容。
    *   `place-items`: `align-items` 和 `justify-items` 的缩写。第一个值设置 `align-items`，第二个值设置 `justify-items`。如果只提供一个值，则同时设置两者。
        *   语法: `place-items: <align-items> [<justify-items>]?`
        *   示例: `place-items: center start;` (等同于 `align-items: center; justify-items: start;`)
        *   示例: `place-items: center;` (等同于 `align-items: center; justify-items: center;`)
*   **单个项对齐 (覆盖容器设置):**
    *   `justify-self`: 沿行轴对齐单个网格项。
    *   `align-self`: 沿列轴对齐单个网格项。
    *   `place-self`: `align-self` 和 `justify-self` 的缩写。第一个值设置 `align-self`，第二个值设置 `justify-self`。如果只提供一个值，则同时设置两者。
        *   语法: `place-self: <align-self> [<justify-self>]?`
        *   示例: `place-self: end center;` (等同于 `align-self: end; justify-self: center;`)
        *   示例: `place-self: center;` (等同于 `align-self: center; justify-self: center;`)

**常用值:** `start`, `end`, `center`, `stretch` (默认值), `space-around`, `space-between`, `space-evenly`.

**示例:**

```css
.grid-container {
  display: grid;
  grid-template-columns: 100px 100px;
  grid-template-rows: 100px 100px;
  height: 300px; /* 需要容器有确定高度才能看到 align-content/place-content 效果 */
  width: 300px; /* 需要容器有确定宽度才能看到 justify-content/place-content 效果 */
  gap: 5px;

  /* 在容器内居中整个网格 (使用缩写) */
  place-content: center;

  /* 单元格内容居中 (使用缩写) */
  place-items: center;
}

.special-item {
  /* 单独设置此项在单元格内右下角对齐 (使用缩写) */
  place-self: end;
}
```

## 总结

CSS Grid 布局是一个非常强大的工具，适用于创建复杂的二维布局。通过理解其核心概念并掌握相关属性，你可以构建出灵活且响应式的网页界面。建议多加练习，并查阅 MDN 等文档以获取更详细的信息。
