# Uni ECharts 实现原理分析

## 项目概述

**Uni ECharts** 是一个适用于 uni-app 的 Apache ECharts 组件库，支持 Vue 3，能够在 Web、小程序、APP 等多端运行。项目采用 monorepo 架构，使用 pnpm workspace 管理多个子包。

## 核心架构

### 1. 项目结构

```
packages/
├── core/          # 核心组件包
│   ├── src/
│   │   ├── components/uni-echarts/  # 主组件
│   │   ├── resolver/                # 组件自动导入解析器
│   │   └── vite/                    # Vite 插件
│   └── build.config.ts
├── shared/        # 共享工具包
│   └── src/
│       ├── composables/  # Vue Composition API hooks
│       ├── utils/        # 工具函数
│       └── types/        # TypeScript 类型定义
└── c2e/           # 代码转换工具
```

### 2. 核心实现原理

#### 2.1 Canvas 适配层（UniCanvas）

**核心文件**: `packages/shared/src/utils/canvas.ts`

**实现原理**:
- **UniCanvas 类**: 封装了 uni-app 的 Canvas API，使其兼容 ECharts 的 Canvas 接口
- **上下文适配**: 通过 `_setupContext` 方法，将 uni-app 的 CanvasContext API 转换为标准 Canvas API
  - 属性转换：`fillStyle` → `setFillStyle()`
  - 方法补全：补充缺失的 `strokeText`、`createRadialGradient`、`measureText` 等方法
  - 颜色规范化：处理小程序平台的颜色格式差异（如短十六进制）
- **双模式支持**:
  - **Canvas 2D**: 使用 `type="2d"` 的 canvas，通过 `node.getContext("2d")` 获取上下文
  - **旧版 Canvas**: 使用 `uni.createCanvasContext()` API

```typescript
// 关键实现：将 uni-app CanvasContext 转换为标准 Canvas API
private _setupContext(context: CanvasContext): void {
  // 通过 Object.defineProperty 拦截属性设置
  Object.defineProperty(context, key, {
    set(value) {
      context[`set${upperFirst(key)}`](value);
    }
  });
}
```

#### 2.2 ECharts 平台 API 注册

**核心文件**: `packages/shared/src/utils/canvas.ts` - `setupEchartsCanvas`

**实现原理**:
- 通过 `echarts.setPlatformAPI()` 注册自定义的平台 API
- **createCanvas**: 返回 UniCanvas 实例，作为 ECharts 的 Canvas 对象
- **loadImage**: 
  - 优先使用 Canvas 2D 的 `node.createImage()`（如果支持）
  - 否则使用 `UniImage` 类，通过 `uni.getImageInfo()` 加载图片

```typescript
echarts.setPlatformAPI({
  createCanvas() {
    return canvas as unknown as HTMLCanvasElement;
  },
  loadImage(src, onload, onerror) {
    // 使用 UniImage 或 node.createImage()
  }
});
```

#### 2.3 触摸事件处理

**核心文件**: `packages/shared/src/composables/useEchartsTouch.ts`

**实现原理**:
- **事件转换**: 将 uni-app 的触摸事件转换为 ECharts 的鼠标事件
  - `touchstart` → `mousedown` + `mousemove`
  - `touchmove` → `mousemove`
  - `touchend` → `mouseup` + `click`（如果满足点击条件）
- **坐标转换**: 通过 `getTouch` 函数将触摸坐标转换为相对于 Canvas 的坐标
- **手势处理**: 调用 ZRender 的 `handler.processGesture()` 处理手势事件
- **性能优化**: 使用 `requestAnimationFrame` 节流触摸移动事件

```typescript
function onStart(event: TouchEvent) {
  const touch = getTouch(event, normalizeTouches(event.touches));
  const { handler } = chart.value.getZr();
  UniCanvas.dispatch(handler, "mousedown", touch);
  handler.processGesture(transformTouchesEvent(event), "start");
}
```

#### 2.4 主组件实现

**核心文件**: `packages/core/src/components/uni-echarts/uni-echarts.vue`

**核心流程**:

1. **初始化流程** (`init` 函数):
   ```typescript
   async function init(option) {
     // 1. 延迟初始化（解决某些平台的时序问题）
     await sleep(props.initDelay);
     
     // 2. 获取 Canvas 上下文和尺寸信息
     const context = await getContext();
     
     // 3. 设置 ECharts Canvas 适配
     setupEchartsCanvas(echarts, { canvas, node });
     
     // 4. 初始化 ECharts 实例
     const instance = echarts.init(canvas, theme, {
       devicePixelRatio: dpr,
       renderer: "canvas",
       width, height,
       ...initOptions
     });
     
     // 5. 绑定事件监听器
     // 6. 设置配置项
   }
   ```

2. **Canvas 上下文获取** (`getContext` 函数):
   - 使用 `uni.createSelectorQuery()` 查询 Canvas 元素
   - 根据平台和 Canvas 类型选择不同的获取方式：
     - Canvas 2D: 获取 `node` 对象，使用 `node.getContext("2d")`
     - 旧版: 使用 `uni.createCanvasContext()`
   - 计算设备像素比（DPR），不同平台有不同策略

3. **响应式更新**:
   - 监听 `option` 变化，自动调用 `setOption`
   - 支持 `manualUpdate` 模式，手动控制更新
   - 监听 `theme` 和 `initOptions` 变化，重新初始化

4. **自动调整大小** (`useAutoresize`):
   - 仅在 Web 端使用 `ResizeObserver` 监听容器尺寸变化
   - 支持节流配置，避免频繁触发
   - 小程序端通过页面生命周期或手动调用 `resize()`

#### 2.5 多端兼容策略

**平台检测**:
- 通过条件编译指令区分平台：`#ifdef WEB`、`#ifdef MP-WEIXIN` 等
- 使用 `canIUseCanvas2d()` 检测是否支持 Canvas 2D

**Canvas 类型选择**:
```typescript
const useCanvas2D = computed(() => {
  if (!canIUseCanvas2d()) {
    return false;
  }
  return props.canvasType === "2d";
});
```

**DPR 处理**:
- Web: DPR = 1（由浏览器自动处理）
- 小程序: 根据平台和是否 PC 端决定是否使用设备像素比

#### 2.6 依赖注入系统

**ECharts 实例注入**:
- 使用 Vue 3 的 `provide/inject` 机制
- 通过 `provideEcharts()` 提供 ECharts 核心模块
- 组件通过 `useEcharts()` 获取 ECharts 实例

**配置项注入**:
- 支持通过 `provideEchartsOption()` 在父组件提供配置
- 子组件通过 `optionKey` 关联特定的配置
- 实现配置的层级继承和覆盖

**其他可注入项**:
- `provideEchartsTheme()`: 提供主题配置
- `provideEchartsInitOptions()`: 提供初始化选项
- `provideEchartsUpdateOptions()`: 提供更新选项
- `provideEchartsLoadingOptions()`: 提供加载动画选项

#### 2.7 Composables 工具函数

**useEchartsMouseWheel**:
- 仅在 Web 端 PC 模式下生效
- 监听 `document` 的 `wheel` 事件
- 将滚轮事件转换为 ECharts 的 `mousewheel` 事件
- 支持图表缩放和滚动功能

**useLoading**:
- 响应式控制图表的加载动画状态
- 支持通过 props 或 provide 注入加载选项
- 使用 `watchEffect` 自动响应 loading 状态变化
- 调用 ECharts 的 `showLoading()` 和 `hideLoading()` 方法

**usePublicApi**:
- 将 ECharts 实例的常用 API 封装为组件方法
- 通过 `defineExpose` 暴露给父组件使用
- 包含的 API: `getWidth`、`getHeight`、`getDom`、`getOption`、`dispatchAction`、`convertToPixel`、`convertFromPixel`、`containPixel`、`getDataURL`、`getConnectedDataURL`、`appendData`、`clear`、`isDisposed`、`dispose`
- 提供错误处理，在实例未初始化时抛出错误

**useEchartsOption**:
- 支持通过 props 或 provide 注入配置项
- 实现配置的优先级: props > provide
- 支持 `optionKey` 实现多图表配置隔离

**useEchartsTheme**:
- 处理主题配置的响应式更新
- 支持字符串（主题名）或对象（主题配置）

**useEchartsInitOptions / useEchartsUpdateOptions**:
- 处理初始化和更新选项的响应式更新
- 当这些选项变化时，会重新初始化图表

#### 2.7 事件系统

**事件分类**:
1. **ECharts 原生事件**: `click`、`legendselectchanged` 等
2. **ZRender 事件**: `zr:click`、`zr:mousemove` 等
3. **原生 DOM 事件**: `native:click`、`native:touchstart` 等
4. **组件事件**: `inited`

**事件绑定**:
- ECharts 事件直接绑定到实例
- ZRender 事件通过 `instance.getZr().on()` 绑定
- 所有事件通过 `emit` 向上传递

## 关键技术点

### 1. Canvas API 兼容层

通过 `UniCanvas` 类实现了 uni-app Canvas API 到标准 Canvas API 的转换，这是整个库的核心。主要转换包括：
- 属性设置器转换（`fillStyle` → `setFillStyle()`）
- 方法补全和适配
- 事件系统模拟（使用 mitt 实现）

### 2. 触摸事件到鼠标事件的映射

由于 ECharts 基于鼠标事件设计，需要将触摸事件转换为鼠标事件：
- 触摸坐标转换为 Canvas 相对坐标
- 触摸事件序列映射为鼠标事件序列
- 手势识别和点击检测

### 3. 平台 API 注册

通过 `echarts.setPlatformAPI()` 注册自定义的 Canvas 和 Image 创建方法，使 ECharts 能够使用 uni-app 的 Canvas。

### 4. 响应式系统集成

充分利用 Vue 3 的响应式系统：
- 使用 `watch` 监听配置变化
- 使用 `computed` 计算派生状态
- 使用 `shallowRef` 优化性能

### 5. 性能优化

- **节流**: 触摸移动事件使用 `requestAnimationFrame` 节流
- **延迟初始化**: 支持 `initDelay` 解决时序问题
- **按需更新**: 支持 `manualUpdate` 模式，避免不必要的更新
- **渐进渲染**: 设置 `progressive: 0` 禁用渐进渲染（小程序不支持）

## 构建系统

### 多入口构建

使用 `unbuild` 构建三个入口：
1. **主入口**: `uni-echarts` - 组件和共享工具
2. **Resolver**: `uni-echarts/resolver` - 自动导入解析器
3. **Vite 插件**: `uni-echarts/vite` - Vite 插件

### 条件编译

通过 uni-app 的条件编译机制，在不同平台编译不同的代码：
- Web 端: 使用 `ResizeObserver`、`requestAnimationFrame` 等 Web API
- 小程序端: 使用 `uni.createCanvasContext()`、`uni.createSelectorQuery()` 等

## 开发工具支持

### 0. C2E 工具 (CommonJS to ESM)

**核心文件**: `packages/c2e/src/index.ts`

**功能**: 将 CommonJS 格式的代码转换为 ESM 格式，并处理平台 API 的兼容性

**实现原理**:
- 使用 Rollup 打包工具进行代码转换
- 使用 `@rollup/plugin-commonjs` 将 CJS 转换为 ESM
- 自定义插件 `wx-to-uni` 将微信小程序的 `wx` 对象检测替换为 `uni` 对象
- 支持两种模式：
  - **写入模式**: 从文件读取，转换后写入文件
  - **生成模式**: 从代码字符串转换，返回转换后的代码

**使用场景**:
- 将 ECharts 的 CJS 版本转换为 ESM 版本
- 处理某些依赖库的平台兼容性问题

**关键实现**:
```typescript
// 将 wx 检测替换为 uni 检测
renderChunk(code) {
  const match = code.match(
    /"object"==typeof wx&&"function"==typeof wx\.getSystemInfoSync/
  );
  if (match) {
    ms.update(start, end, 
      `"object"==typeof uni&&"function"==typeof uni.getSystemInfoSync`
    );
  }
}
```

### 1. 自动导入解析器 (Resolver)

**核心文件**: `packages/core/resolver/index.ts`

**功能**: 为 `@uni-helper/vite-plugin-uni-components` 提供组件和工具函数的自动导入支持

**实现原理**:
- 实现 `ComponentResolver` 接口
- 提供组件名到导入路径的映射：
  - `UniEcharts` → `uni-echarts`
  - `provideEcharts` → `uni-echarts/shared`
  - 其他 provide 函数 → `uni-echarts/shared`
- 支持过滤配置，可以排除某些文件

**使用示例**:
```typescript
// vite.config.ts
import { UniEchartsResolver } from 'uni-echarts/resolver'

UniComponents({
  resolvers: [UniEchartsResolver()]
})
```

### 2. Vite 插件 (自动注入 provideEcharts)

**核心文件**: `packages/core/vite/index.ts`、`packages/core/vite/transform.ts`

**功能**: 自动检测使用了 `UniEcharts` 组件的 Vue 文件，自动注入 `provideEcharts(echarts)` 调用

**实现原理**:
1. **AST 解析**: 使用 `oxc-parser` 解析 Vue SFC 的 script 和 scriptSetup 块
2. **模板检测**: 检测模板中是否使用了 `<UniEcharts>` 或 `<uni-echarts>` 组件
3. **导入检测**: 检查是否已导入 `echarts` 和 `provideEcharts`
4. **代码注入**:
   - **scriptSetup**: 自动添加导入和 `provideEcharts(echarts)` 调用
   - **script (Options API)**: 在 `provide` 选项中注入 `[ECHARTS_KEY]: echarts`

**关键实现**:
```typescript
// 检测模板中是否使用了组件
if (!/<(?:UniEcharts|uni-echarts)/.test(sfc.template.content)) {
  return;
}

// 检测是否已导入
const { hasImportEcharts, hasImportProvide } = 
  findEChartsProvideImports(staticImports, {...});

// 自动注入代码
if (!hasImportEcharts) {
  imports.push(`import * as echarts from "${echarts.provide}";`);
}
if (!hasCallProvide) {
  ms.appendLeft(appendImportsIndex, `\nprovideEcharts(echarts);`);
}
```

**使用示例**:
```typescript
// vite.config.ts
import { UniEcharts } from 'uni-echarts/vite'

export default {
  plugins: [
    UniEcharts({
      echarts: {
        provide: 'echarts/core',  // 或 true (默认 'echarts/core')
        importType: 'namespace'   // 或 'default'
      }
    })
  ]
}
```

**优势**:
- 减少样板代码，无需手动调用 `provideEcharts`
- 支持 Options API 和 Composition API
- 智能检测，避免重复注入

## 使用流程示例

```typescript
// 1. 提供 ECharts 实例
provideEcharts(echarts);

// 2. 使用组件
<uni-echarts :option="chartOption" />

// 3. 组件内部流程
// - 创建 Canvas 元素
// - 获取 Canvas 上下文
// - 创建 UniCanvas 适配层
// - 注册平台 API
// - 初始化 ECharts
// - 绑定事件
// - 设置配置项
```

## 类型系统

### TypeScript 类型定义

项目提供了完整的 TypeScript 类型支持：

**核心类型**:
- `EChartsType`: ECharts 实例类型
- `ChartOption`: 配置项类型（从 ECharts 的 `setOption` 参数推导）
- `ChartTheme`: 主题类型
- `InitOptions`: 初始化选项类型
- `UpdateOptions`: 更新选项类型
- `LoadingOptions`: 加载动画选项类型

**组件类型**:
- `UniEchartsProps`: 组件 Props 类型定义
- `UniEchartsEmits`: 组件事件类型定义
- `UniEchartsInst`: 组件实例类型（通过 `ref` 获取）

**注入类型**:
- 所有 provide/inject 的类型都通过 `Injection<T>` 包装
- 支持 `MaybeRefOrGetter<T>` 类型，允许传入 ref、getter 或普通值

**类型推导**:
- 从 ECharts 核心类型推导出所有相关类型
- 确保类型与 ECharts 官方类型保持一致
- 支持类型提示和类型检查

## 总结

Uni ECharts 的核心实现原理是**通过适配层将 uni-app 的 Canvas API 转换为 ECharts 能够使用的标准 Canvas API**，主要技术点包括：

1. **UniCanvas 适配层**: 封装 uni-app Canvas，提供标准 Canvas 接口
2. **平台 API 注册**: 让 ECharts 使用自定义的 Canvas 和 Image 创建方法
3. **事件转换**: 将触摸事件转换为鼠标事件
4. **多端兼容**: 通过条件编译和平台检测实现多端支持
5. **响应式集成**: 深度集成 Vue 3 响应式系统
6. **开发体验**: 提供自动导入、自动注入等开发工具支持
7. **类型安全**: 完整的 TypeScript 类型定义

这种设计使得 ECharts 能够在 uni-app 的各个平台上运行，同时保持了与 Vue ECharts 类似的使用体验，并且提供了更好的开发体验和类型安全。
