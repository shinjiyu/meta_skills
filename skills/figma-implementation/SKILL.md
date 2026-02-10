# Figma 设计实现工作流

## 第一步：功能分析

### 1.1 获取设计信息

```
输入: Figma URL
示例: https://www.figma.com/design/{fileKey}/{fileName}?node-id={nodeId}

提取参数:
- fileKey: URL 中 /design/ 后的字符串
- nodeId: node-id 参数值 (将 "-" 转换为 ":")
```

### 1.2 设计预览

| 工具调用 | 目的 | 输出 |
|----------|------|------|
| `get_screenshot(fileKey, nodeId)` | 查看整体视觉效果 | 截图 |
| `get_metadata(fileKey, nodeId)` | 获取图层结构 | XML 节点树 |

### 1.3 图层结构分析

从 metadata 识别节点类型:

| 节点类型 | Figma 标签 | 用途 |
|----------|------------|------|
| 布局容器 | `frame`, `group` | 对应 div 结构 |
| 背景/边框 | `rectangle`, `rounded-rectangle` | 背景图或 CSS |
| 图标/装饰 | `vector`, `boolean-operation` | 导出为图片 |
| 文本 | `text` | CSS 文字 |
| 蒙版 | `Mask group` | 裁切效果 |
| 图片 | 带图片填充的矩形 | 导出资源 |

### 1.4 功能点识别

分析设计稿中的交互元素:

```
- 按钮 → 点击事件
- 列表 → v-for 循环
- 状态指示 → 条件渲染 (v-if/v-show)
- 动态数据 → 绑定变量
- 动画效果 → CSS transition/animation
```

---

## 第二步：实现设计

### 2.1 矢量合并分析 ⭐

**目的**: 简化节点树，确定哪些图层需要合并导出

**合并规则**:

| 特征 | 处理方式 | 理由 |
|------|----------|------|
| 多个 `vector` 组成图标 | 导出父节点 | CSS 无法重现复杂路径 |
| `boolean-operation` | 导出该节点 | 布尔运算结果需整体导出 |
| 装饰性边框/花纹 | 导出父 frame | 多图层叠加效果 |
| 渐变/阴影叠加 | 导出合成图 | 复杂视觉效果 |
| 纯布局容器 | 保留结构 | 用 div 实现 |
| 文本层 | 不导出 | 用 CSS 实现 |
| 需要动态变化的元素 | 单独导出 | 运行时切换 |

**分析示例**:

```
原始图层树:
├── Frame "Card"
│   ├── Rectangle "bg-1"
│   ├── Rectangle "bg-2"
│   ├── Vector "decoration-1"
│   ├── Vector "decoration-2"
│   ├── Frame "icon-group"
│   │   ├── Vector "icon-part-1"
│   │   └── Vector "icon-part-2"
│   └── Text "title"

合并决策:
├── Frame "Card" → div.card
│   ├── [bg-1 + bg-2 + decoration-*] → 合并导出 card-bg.png
│   ├── Frame "icon-group" → 合并导出 icon.png
│   └── Text "title" → CSS 文字
```

### 2.2 资源导出

```
对每个需要导出的节点:

1. 调用 get_design_context(fileKey, nodeId)
2. 从返回的 assets 中提取 URL
3. 使用 curl 下载到 src/assets/{feature}/
4. 验证文件格式 (file *.png)
```

**命名规范**:

```
src/assets/{feature}/
├── {component}-bg.png      # 背景
├── {component}-icon.png    # 图标
├── {element}.png           # 独立元素
└── {state}-{element}.png   # 状态变体
```

### 2.3 简化节点树

基于合并分析，输出最终实现结构:

```
合并后节点树:
├── div.container
│   ├── img.background (或 background-image)
│   ├── div.content
│   │   ├── img.icon
│   │   └── span.text
│   └── div.overlay (可选)
```

### 2.4 代码结构设计

**Vue 组件模板**:

```vue
<template>
  <div class="component-name">
    <!-- 静态背景层 -->
    <div class="bg"></div>
    
    <!-- 内容层 -->
    <div class="content">
      <img :src="iconSrc" class="icon" />
      <span class="text">{{ text }}</span>
    </div>
    
    <!-- 交互/状态层 -->
    <div v-if="hasState" class="badge"></div>
  </div>
</template>
```

**样式实现**:

```scss
.component-name {
  // 1. 定位 (来自 metadata 的 x, y)
  position: absolute;
  left: {x}px;
  top: {y}px;
  
  // 2. 尺寸 (来自 metadata 的 width, height)
  width: {width}px;
  height: {height}px;
  
  // 3. 背景 (导出的资源)
  .bg {
    background-image: url('~@/assets/{feature}/{name}.png');
    background-size: cover;
  }
}
```

### 2.5 实现清单

| 步骤 | 操作 | 文件 |
|------|------|------|
| 1 | 创建资源目录 | `src/assets/{feature}/` |
| 2 | 下载图片资源 | `*.png` |
| 3 | 创建组件文件 | `src/components/{Name}.vue` |
| 4 | 编写模板结构 | `<template>` |
| 5 | 编写样式 | `<style>` |
| 6 | 编写逻辑 | `<script>` |
| 7 | 注册/引用组件 | 父组件 |
| 8 | 添加国际化文案 | `src/locale/lang/*.json` |

---

## 工具调用参考

### get_screenshot

```
用途: 获取节点截图
参数: fileKey, nodeId
返回: 图片
```

### get_metadata

```
用途: 获取图层结构
参数: fileKey, nodeId
返回: XML 格式的节点树 (id, name, x, y, width, height)
```

### get_design_context

```
用途: 获取代码提示和资源链接
参数: fileKey, nodeId
返回: 
  - 代码建议
  - assets: { [name]: downloadUrl }
```

---

## 注意事项

1. **矢量合并优先**: 先分析哪些需要合并，再导出资源
2. **父节点导出**: 请求父节点会自动合成所有子图层
3. **动态元素分离**: 需要运行时变化的元素要单独导出
4. **文本不导出**: 文字用 CSS 实现，便于国际化
5. **验证格式**: 下载后用 `file` 命令检查实际格式
6. **资源复用**: 检查是否有可复用的现有资源

