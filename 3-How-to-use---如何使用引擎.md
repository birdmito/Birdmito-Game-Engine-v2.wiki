# 可视化编辑器功能

## 查看游戏场景Hierarchy
  左侧窗口提供当前场景Hierarchy信息。

## 查看编辑/预览窗口
  中间窗口提供游戏场景的编辑/预览状态时的场景。

## Inspector
  右侧窗口提供查看Hierarchy选中GameObject/Behaviour的属性信息以及添加Behaviour功能。

## 编辑/预览/运行模式
  **编辑：** 无Behaviour生命周期，供开发者进行可视化编辑游戏场景。
  **预览：** 有Behaviour生命周期，供开发者在编辑器运行场景进行预览。
  **运行：** 有Behaviour生命周期，新建游戏窗口供开发者查看实际运行结果。

## 保存
  将当前场景文件保存至.yaml文件中。

# 创建Behaviour
1. 新建someBehaviour.ts文件，主要包含如下结构：
```Javascript
import { Behaviour } from "../engine/Behaviour";

export class _DemoBehaviour extends Behaviour {
    onStart(): void {
    }

    onUpdate(): void {
    }
}
```
  类似于Unity引擎，`onStart()`于开始时调用，`onUpdate()`于每帧调用，在相应函数中编辑代码逻辑即可。
2. 公开需要编辑的变量
  通过在someBehaviour类为需要公开的成员变量添加`@string()`或`@number()`修饰符实现。例如：
```
    @string()
    someString = "hello world";
```
```
    @number()
    someNumber = 10;
```
3. 在可视化编辑器中为GameObject添加someBehaviour或者在场景的.yaml文件中添加。
* 在.yaml文件中添加例子：
```yaml
id: Root
behaviours:
  - type: Transform
    properties:
      x: 0
      y: 0
      scaleX: 1
      scaleY: 1
      rotation: 0
```