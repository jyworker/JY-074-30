# 修复 NumberAxis3D 刻度标签宽度计算

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-30

---

**User**

当 NumberAxis3D 通过 setTickLabelFormatOverride(new DecimalFormat("0.000%")) 自定义刻度标签格式后，autoAdjustRange() 仅基于原始数值估算标签宽度，未考虑格式化后字符串的实际渲染宽度，导致标签溢出轴边界或被截断。请修复自动范围计算逻辑，使用格式化后的实际字符串通过 FontMetrics 计算宽度。

**Assistant**

现在让我更仔细地看一下 `selectTick` 方法，并检查父类中是否有 `autoAdjustRange` 方法：

现在我对这个 bug 有了清晰的了解。让我更新待办事项并实施修复：

现在让我来分析一下这个bug：

**根本原因**：在 [NumberAxis3D.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-30/src/main/java/org/jfree/chart3d/axis/NumberAxis3D.java#L506-L576) 的 `selectTick()` 方法中，PARALLEL 方向分支（第 552 行）使用了 `this.tickSelector.getCurrentTickLabelFormat()` 来格式化数值以估算标签宽度。然而，当用户通过 `setTickLabelFormatter()` 设置了自定义格式化器（例如 `new DecimalFormat("0.000%")`）时，实际渲染的标签使用了自定义格式化器，但宽度估算仍然使用了选择器的默认格式化器——这会生成更短的字符串，例如`"0.12"`而不是`"12.000%"`。这种不匹配导致代码选择了过小的刻度尺寸（密度过高），从而导致标签重叠或溢出。

修复方案：当自定义格式化器生效时，使用 `this.tickLabelFormatter` 进行宽度估算，使用与 `setTickLabelFormatter()` 相同的 `DEFAULT_TICK_LABEL_FORMATTER.equals()` 守卫。

编译成功。我再运行一下现有的测试，以确保没有出现任何问题：

编译和测试均通过。下面是修复的详细说明：

## 问题分析

在 [NumberAxis3D.selectTick()](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-30/src/main/java/org/jfree/chart3d/axis/NumberAxis3D.java#L506-L576) 的 `PARALLEL` 标签方向分支中，估算标签宽度时使用了 `this.tickSelector.getCurrentTickLabelFormat()` 来格式化数值：

```java
Format f = this.tickSelector.getCurrentTickLabelFormat();  // 旧代码
String s0 = f.format(this.range.getMin());
String s1 = f.format(this.range.getMax());
double w0 = fm.stringWidth(s0);
double w1 = fm.stringWidth(s1);
```

`tickSelector` 的格式器产生的是默认短格式字符串（如 `"0.12"`），而用户通过 `setTickLabelFormatter(new DecimalFormat("0.000%"))` 设置的自定义格式器会生成更长的字符串（如 `"12.000%"`）。由于宽度估算基于较短的默认格式，`selectTick()` 会选择过小的刻度间距，导致实际渲染时标签溢出或被截断。

## 修复方案

在 [第 552-554 行](file:///home/jiangyong/ws/bytedance/solo0601/JY-074/JY-074-30/src/main/java/org/jfree/chart3d/axis/NumberAxis3D.java#L552-L554)，将格式器选择逻辑改为：当用户设置了自定义格式器时，使用该格式器进行宽度估算；否则使用选择器的格式器：

```java
Format f = DEFAULT_TICK_LABEL_FORMATTER.equals(this.tickLabelFormatter) 
        ? this.tickSelector.getCurrentTickLabelFormat()
        : this.tickLabelFormatter;
```

这与同方法中第 570-573 行和第 538-541 行保护自定义格式器不被覆盖的守卫逻辑（`DEFAULT_TICK_LABEL_FORMATTER.equals(this.tickLabelFormatter)`）保持一致，确保宽度计算与实际渲染使用相同的格式器，从而通过 `FontMetrics.stringWidth()` 得到准确的渲染宽度。

---

