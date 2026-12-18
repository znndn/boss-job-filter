# BOSS 岗位批量助手

在 BOSS 直聘岗位列表中批量读取职位描述，按自定义求职方向调用 DeepSeek 分类，减少逐条打开、阅读和重复筛选的操作。

![BOSS 岗位批量助手 v2.1.2 运行界面](./screenshot.webp)

## 主要功能

- **网页采集**：读取岗位标题、公司、地点及职位描述，核对列表与详情，支持翻页和无限滚动。
- **AI 筛选**：按「优先、可接受、排除」分类。校验模型返回的 JSON 和岗位标识，可恢复的输出错误重试一次，仍失败则保留为待判。
- **断点恢复**：通过 IndexedDB 保存岗位、分类结果和批次进度，支持查看加载日志及导出 JSON。

## 使用方法

1. 在浏览器安装 Tampermonkey，再[安装用户脚本](https://raw.githubusercontent.com/znndn/boss-job-filter/main/boss-job-batch-2.1.2.user.js)。
2. 打开 BOSS 直聘的岗位列表，在油猴菜单中设置自己的 DeepSeek API Key。
3. 在「方向与设置」中填写筛选条件，点击「仅筛选预览」查看结果。

预览模式只筛选岗位。「启动并使用 BOSS 默认招呼」会发起实际沟通。分类时会将岗位标题、职位描述和筛选要求发送至 DeepSeek API。
