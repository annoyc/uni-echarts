# 支付宝小程序 Canvas 2D 白屏问题分析

## 问题描述

在部分安卓机器支付宝小程序真机上，使用 `canvas-type="2d"` 时会出现白屏现象，控制台报错 `error 4`。

## 问题根源分析

### 1. 版本检查的局限性

**当前实现** (`packages/shared/src/utils/uni.ts:59-77`):

```typescript
export function canIUseCanvas2d(): boolean {
  if (isMpAlipay) {
    return gte("2.7.0");  // 只检查 SDK 版本
  }
  // ...
}
```

**问题**:
- `canIUseCanvas2d()` 仅检查支付宝小程序 SDK 版本是否 >= 2.7.0
- **没有进行运行时检查**，某些设备即使 SDK 版本支持，实际运行时也可能不支持或存在兼容性问题
- 部分安卓设备可能存在：
  - 系统 WebView 版本过低
  - 硬件加速问题
  - 内存限制
  - Canvas 2D 实现不完整

### 2. 缺少错误处理

**当前实现** (`packages/core/src/components/uni-echarts/uni-echarts.vue:227-228`):

```typescript
if (node != null) {
  canvas = new UniCanvas(canvasId, node.getContext("2d"), node);
}
```

**问题**:
- `node.getContext("2d")` 可能返回 `null` 或抛出异常
- 代码中没有 try-catch 处理
- 如果 `getContext("2d")` 失败，后续的 `echarts.init()` 会失败，导致白屏
- 没有降级机制，无法回退到 legacy Canvas

### 3. 支付宝小程序 Canvas 2D 的兼容性问题

根据支付宝小程序官方文档和社区反馈：

1. **error 4 错误码含义**:
   - 通常表示 Canvas 2D 上下文获取失败
   - 可能原因：
     - Canvas 节点未准备好
     - 系统不支持 Canvas 2D
     - 内存不足
     - WebView 版本过低

2. **安卓设备特殊问题**:
   - 部分低端安卓设备 WebView 版本较低
   - 某些设备硬件加速存在问题
   - 内存限制导致 Canvas 2D 初始化失败

### 4. 代码流程分析

```typescript
// 1. 检查是否使用 Canvas 2D
const useCanvas2D = computed(() => {
  if (!canIUseCanvas2d()) {
    return false;  // 版本检查失败，使用 legacy
  }
  return props.canvasType === "2d";
});

// 2. 获取 Canvas 节点
const { node } = await querySelect(vueThis, `#${canvasId}`, {
  node: useCanvas2D.value  // 如果为 true，会尝试获取 node
});

// 3. 获取上下文（问题所在）
if (node != null) {
  canvas = new UniCanvas(canvasId, node.getContext("2d"), node);
  // ❌ 如果 getContext("2d") 返回 null 或抛出错误，没有处理
}
```

**问题流程**:
1. `canIUseCanvas2d()` 返回 `true`（版本检查通过）
2. `querySelect` 成功获取 `node`
3. `node.getContext("2d")` 失败（返回 null 或抛出错误）
4. `UniCanvas` 使用无效的 context 初始化
5. `echarts.init()` 失败
6. 图表白屏，控制台报错 error 4

## 解决方案

### 方案 1: 添加运行时检查和降级机制（推荐）

在 `getContext()` 函数中添加错误处理和降级逻辑：

```typescript
async function getContext() {
  const { top, left, width, height, node } = await querySelect(vueThis, `#${canvasId}`, {
    rect: true,
    size: true,
    node: useCanvas2D.value
  });

  const devicePixelRatio = getWindowInfo().pixelRatio;
  let dpr = devicePixelRatio;
  let canvas;

  if (node != null && useCanvas2D.value) {
    try {
      const context2d = node.getContext("2d");
      if (context2d != null) {
        // Canvas 2D 成功
        canvas = new UniCanvas(canvasId, context2d, node);
        return {
          top,
          left,
          width,
          height,
          node,
          canvas,
          dpr
        };
      }
    } catch (error) {
      // Canvas 2D 失败，记录错误并降级
      console.warn("[UniEcharts] Canvas 2D failed, fallback to legacy:", error);
    }
    // 如果 Canvas 2D 失败，继续执行降级逻辑
  }

  // 降级到 legacy Canvas
  // #ifdef WEB
  dpr = 1;
  // #endif
  // #ifdef MP-ALIPAY || MP-LARK
  dpr = devicePixelRatio;
  // #endif
  // #ifdef MP-TOUTIAO
  dpr = isPc ? 1 : devicePixelRatio;
  // #endif
  // #ifndef WEB || MP-ALIPAY || MP-LARK || MP-TOUTIAO
  dpr = isPc ? devicePixelRatio : 1;
  // #endif

  canvas = new UniCanvas(canvasId, uni.createCanvasContext(canvasId, vueThis), null);
  
  return {
    top,
    left,
    width,
    height,
    node: null,  // legacy 模式下 node 为 null
    canvas,
    dpr
  };
}
```

### 方案 2: 改进 canIUseCanvas2d() 函数

添加运行时检查（需要异步，可能影响性能）：

```typescript
export async function canIUseCanvas2dRuntime(): Promise<boolean> {
  if (!canIUseCanvas2d()) {
    return false;
  }

  // 支付宝小程序运行时检查
  if (isMpAlipay) {
    try {
      // 创建一个测试 Canvas 节点
      const testNode = await new Promise((resolve, reject) => {
        const query = uni.createSelectorQuery();
        query.select('#test-canvas-2d')
          .fields({ node: true })
          .exec((res) => {
            if (res[0] && res[0].node) {
              const ctx = res[0].node.getContext("2d");
              if (ctx != null) {
                resolve(true);
              } else {
                reject(new Error("getContext('2d') returned null"));
              }
            } else {
              reject(new Error("Canvas node not found"));
            }
          });
      });
      return true;
    } catch {
      return false;
    }
  }

  return true;
}
```

**注意**: 这个方案需要预先创建测试 Canvas，可能影响性能，不推荐。

### 方案 3: 添加配置项控制降级行为

允许用户手动指定使用 legacy Canvas：

```typescript
// 在组件 props 中添加
canvasType: {
  type: String,
  default: "2d",
  validator: (value: string) => ["2d", "legacy", "auto"].includes(value)
}

// 在 getContext 中
if (props.canvasType === "auto") {
  // 尝试 Canvas 2D，失败则降级
} else if (props.canvasType === "legacy") {
  // 强制使用 legacy
}
```

## 推荐实现

结合方案 1 和方案 3，提供最佳用户体验：

1. **默认行为**: 尝试使用 Canvas 2D，失败自动降级
2. **用户控制**: 允许用户通过 `canvas-type="legacy"` 强制使用旧版
3. **错误提示**: 在降级时输出警告信息，方便调试

## 测试建议

1. **真机测试**: 在多种安卓设备上测试（特别是低端设备）
2. **错误监控**: 添加错误上报，统计 Canvas 2D 失败率
3. **降级验证**: 确保降级到 legacy Canvas 后功能正常

## 相关代码位置

- `packages/shared/src/utils/uni.ts:59` - `canIUseCanvas2d()` 函数
- `packages/core/src/components/uni-echarts/uni-echarts.vue:214` - `getContext()` 函数
- `packages/core/src/components/uni-echarts/uni-echarts.vue:158` - `useCanvas2D` 计算属性

## 总结

问题的根本原因是：
1. **版本检查不足**: 只检查 SDK 版本，未做运行时检查
2. **缺少错误处理**: `getContext("2d")` 失败时没有处理
3. **缺少降级机制**: 无法回退到 legacy Canvas

建议实现方案 1，在 `getContext()` 中添加 try-catch 和降级逻辑，确保在 Canvas 2D 失败时能够自动回退到 legacy Canvas，避免白屏问题。
