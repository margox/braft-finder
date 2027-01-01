# Braft Finder
### Braft Editor的资源管理模块

添加网络资源时，默认支持 `资源名称|资源地址`，只有第一个 `|` 用于分隔名称和地址。
如果地址本身可以包含 `|`，可在创建实例时传入 `new BraftFinder({ parseExternalName: false })`。此时输入内容会完整保留为资源地址，名称使用默认值。
