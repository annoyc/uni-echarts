# 支付宝小程序 Canvas 2D 白屏问题修复方案

## 修复代码

### 修改 `getContext()` 函数

在 `packages/core/src/components/uni-echarts/uni-echarts.vue` 文件中，将 `getContext()` 函数修改为：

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

  // 尝试使用 Canvas 2D
  if (node != null && useCanvas2D.value) {
    try {
      const context2d = node.getContext("2d");
      
      // 检查 context 是否有效
      if (context2d != null && typeof context2d === "object") {
        // Canvas 2D 成功，直接返回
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
      } else {
        // context 为 null 或无效
        console.warn("[UniEcharts] Canvas 2D getContext('2d') returned null or invalid, fallback to legacy Canvas");
      }
    } catch (error) {
      // Canvas 2D 初始化失败，记录错误
      console.warn("[UniEcharts] Canvas 2D initialization failed, fallback to legacy Canvas:", error);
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

## 关键改动说明

### 1. 添加 try-catch 错误处理

```typescript
try {
  const context2d = node.getContext("2d");
  if (context2d != null && typeof context2d === "object") {
    // 成功
  } else {
    // 失败，降级
  }
} catch (error) {
  // 异常，降级
}
```

### 2. 验证 context 有效性

不仅检查是否为 null，还检查是否为有效对象，避免使用无效的 context。

### 3. 自动降级机制

当 Canvas 2D 失败时，自动使用 `uni.createCanvasContext()` 创建 legacy Canvas，确保图表能够正常显示。

### 4. 错误日志

添加 `console.warn` 输出，方便调试和问题排查，但不会影响用户体验。

## 测试建议

### 1. 真机测试清单

- [ ] 高端安卓设备（Android 10+）
- [ ] 中端安卓设备（Android 8-9）
- [ ] 低端安卓设备（Android 7 及以下）
- [ ] 不同厂商设备（华为、小米、OPPO、vivo 等）
- [ ] 不同支付宝版本

### 2. 测试场景

1. **正常场景**: Canvas 2D 可用，图表正常显示
2. **降级场景**: Canvas 2D 不可用，自动降级到 legacy，图表正常显示
3. **错误处理**: 验证控制台警告信息是否正确输出
4. **性能测试**: 验证降级后性能是否正常

### 3. 验证点

- ✅ 不再出现白屏
- ✅ 不再报错 error 4
- ✅ 图表能够正常渲染
- ✅ 交互功能正常（触摸、缩放等）
- ✅ 控制台有降级警告（便于排查问题）

## 额外优化建议

### 1. 添加配置项控制降级行为（可选）

如果需要更精细的控制，可以添加 `canvasType` 的 `auto` 选项：

```typescript
canvasType: {
  type: String,
  default: "2d",
  validator: (value: string) => ["2d", "legacy", "auto"].includes(value)
}

// 在 useCanvas2D 中
const useCanvas2D = computed(() => {
  if (props.canvasType === "legacy") {
    return false;
  }
  if (props.canvasType === "auto") {
    // 可以在这里添加运行时检查
    return canIUseCanvas2d();
  }
  if (!canIUseCanvas2d()) {
    return false;
  }
  return props.canvasType === "2d";
});
```

### 2. 添加错误上报（可选）

如果需要统计 Canvas 2D 失败率，可以添加错误上报：

```typescript
catch (error) {
  console.warn("[UniEcharts] Canvas 2D initialization failed, fallback to legacy Canvas:", error);
  
  // 可选：错误上报
  // if (typeof reportError === 'function') {
  //   reportError({
  //     type: 'canvas2d_fallback',
  //     platform: 'mp-alipay',
  //     error: error.message,
  //     deviceInfo: getDeviceInfo()
  //   });
  // }
}
```

## 预期效果

修复后：
1. ✅ 不再出现白屏问题
2. ✅ 自动降级到 legacy Canvas，图表正常显示
3. ✅ 控制台输出警告信息，便于问题排查
4. ✅ 用户体验不受影响（降级对用户透明）

## 注意事项

1. **性能影响**: 降级到 legacy Canvas 后，性能可能略低于 Canvas 2D，但功能完全正常
2. **兼容性**: 此修复向后兼容，不影响现有功能
3. **调试信息**: 生产环境可以考虑移除或降低 `console.warn` 的日志级别
