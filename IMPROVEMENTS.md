# 需求实现

1. 区块基本信息表格 缺少 Confirmations、Miner、Difficulty 三行的数据 接口中没找到对应字段 亦或需要前端计算求得
1. 区块基本信息表格 缺少鼠标移上去之后的 Tooltip 显示 缺少 Hash 复制按钮 缺少 USD/BTC 单位切换 Tab
1. 区块基本信息表格 缺少顶部汇总性文字说明段
1. 区块交易记录列表 缺少`(317.793 sat/vByte - 294 virtual bytes)`这行数据的计算方法
1. 区块交易记录列表 缺少中间右向箭头
1. 区块交易记录列表 缺少`OP_RETURN`和`COINBASE (Newly Generated Coins)`这种数据的呈现
1. 区块交易记录列表 缺少蓝色绿色 地球图标 用以呈现该项资金的 spent/unspent 状态
1. 区块交易记录列表 address 列缺少超过 10 条后折叠为`Load more inputs... (123 remaining)`的交互
1. 区块交易记录列表 缺少点击绿色 BTC 金额 Button 切换当前货币单位的交互
1. 区块交易记录列表 不理解`WU`的含义

# 其他问题

1. 由于时间关系，测试未写，代码的规范性并未给予重视：
   1. 混用了内联样式和全局样式，应当引入`StyledComponents`或`Utility CSS + Processors`来管理样式
   1. 需要划分出：`BlockHashInput`、`BlockInfoTable`和`BlockTranscationList`三个组件
   1. Computed Values 应当在 JSX 之外进行计算并`useMemo`，减少不必要的重绘
1. 随着工程规模扩大，应当引入 State Management，`useState`过于单薄
1. 可以考虑引入当今比较流行的 Dark Mode 或是其他 Theming 实现
1. 可以考虑实现当今比较流行的 Concurrent Mode，利用非阻塞式的渲染提升用户体验
   1. Deferred Values 包裹于`Suspense`之中并提供适当的加载提示
   1. 利用 Error Boundaries，在网络请求和表单验证等场景中呈现适当的错误提示
1. 可以考虑引入本地缓存机制进而实现离线模式/PWA
1. 可以利用`Workers`把计算任务移到另外的线程，从而让主线程更专注于渲染
1. 可以利用`Preact`等轻`React`库和 Lazy 加载来获得更好的首屏加载速度
1. 可以考虑使用`Flutter`重写整套代码从而更丝滑更优雅的实现响应式 UI 和动画
