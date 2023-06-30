# 引擎架构
## GameObject-Behaviour架构
  采用了桥梁模式的GameObject-Behaviour架构进行开发，通过针对GameObject组合不同的Behaviour进行游戏主体开发。
## ECS框架
  通过引入Entity-Component-System框架优化引擎开发流程，分离数据与逻辑，将逻辑封装到不同的系统之中。
## 序列化与反序列化
  通过.yaml文件存储游戏场景信息。
## 基于Electron的可视化编辑器