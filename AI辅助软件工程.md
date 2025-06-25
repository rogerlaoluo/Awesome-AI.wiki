# AI辅助软件工程
- 《AI 辅助软件工程：实践与案例解析》
- 网址：https://github.com/phodal/aise?tab=readme-ov-file

# AI 编程 <a name="index--programming">&nbsp;</a>

### GitHub Copilot <a name="gitub-copilot">&nbsp;</a>

* 简介：AI 辅助编程领域的标杆。由 GitHub 和 OpenAI 共同开发，作为编辑器插件集成到开发环境中，支持 VS Code 和 JetBrains IDE 等主流开发工具。它提供代码补全、智能对话、多文件编辑等功能。2024 年底开放免费套餐。
* 官网：https://github.com/features/copilot
* 定价：https://github.com/features/copilot/plans
	* 免费套餐：功能几乎没有限制，只限制调用次数。
	* 专业版：$10 / 月（第一个月免费试用）
* 推荐书籍：
	* [《AI 辅助编程入门：使用 GitHub Copilot 零基础开发 LLM 应用》](https://github.com/cssmagic/AI-Assisted-LLM-Dev-Book)

### Cursor

* 简介：AI 辅助编程领域的后起之秀。Cursor 是一款编辑器，基于 VS Code 内核。除了基础的代码补全功能以外，它还提供了批量补全、预测下一步操作、智能对话、多文件编辑等高级功能。
* 官网：https://cursor.com/
* 定价：https://cursor.com/pricing
	* 免费版（两周的专业版试用期 + 2000 次补全 + 有限次对话请求）：免费
	* 专业版（无限次补全 + 每月 500 次快速对话请求 + 无限次慢速对话请求）：$20 / 月

### 其他

* AI 编辑器 / 编辑器插件：
	* [Augment Code](https://www.augmentcode.com/product)：AI 编程插件，支持 VS Code 和 JetBrains IDE 等主流开发工具，更强的上下文感知能力。付费套餐 $30 / 月；有免费套餐，含无限次补全、3000 次聊天和 50 次代理调用。
	* [Windsurf](https://codeium.com/windsurf)：Codeium 出品的一款代码编辑器，基于 VS Code 内核，集成了 Agent 能力，支持各种高级的 AI 辅助编程功能。新用户可获得 2 周的专业版套餐试用期。
	* [Cline（原名 Claude Dev）](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev)：VS Code 插件，融合了 Agent 思维，通过对话生成（或修改）项目代码。需自备 LLM API。[已开源](https://github.com/cline/cline)。
	* [Trae](https://www.trae.ai/)：字节跳动出品的 AI 代码编辑器，产品形态类似 Cursor 和 Windsurf，面向海外市场。目前完全免费。暂时只支持 Mac 系统。
	* [CodeGeeX](https://codegeex.cn/)：智谱旗下的智能编程助手。支持 20 多种编程语言，适配 VS Code 和 JetBrains IDE 等主流开发工具。个人用户免费。企业用户可选择私有化部署服务。
	* [MarsCode](https://www.marscode.cn/)：字节跳动豆包大模型旗下的智能编程助手。提供智能补全、智能预测、智能问答等能力，适配 VS Code 和 JetBrains IDE 等主流开发工具。个人用户免费。
	* [通义灵码](https://tongyi.aliyun.com/lingma)：阿里云出品的编辑器插件，支持 VS Code 和 JetBrains IDE 等。个人用户免费。
	* [腾讯云 AI 代码助手](https://cloud.tencent.com/product/acc)：腾讯云出品的编辑器插件。个人用户免费。
	* [文心快码](https://comate.baidu.com/zh)：百度出品的编辑器插件。个人用户免费。
	* [CodeFuse](https://codefuse.alipay.com/welcome/download)：蚂蚁集团出品的编辑器插件。个人用户免费。
	* [Codeium](https://codeium.com/)：编辑器插件，支持 VS Code 和 JetBrains IDE 等。
		* 定价：个人版（代码建议 + 对话）：免费
	* [Tabnine](https://www.tabnine.com/)：编辑器插件，支持 VS Code 和 JetBrains IDE 等。
		* 定价：基础版（基础的代码补全功能）：免费
	* [Amazon CodeWhisperer](https://aws.amazon.com/codewhisperer/)：编辑器插件，支持 VS Code 和 JetBrains IDE 等。
		* 定价：个人版（代码建议 + 参考跟踪 + 安全扫描）：免费
* 网页设计与生成工具：
	* [Bolt.new](https://bolt.new/)：StackBlitz 出品的 AI 编程工具，可在线生成、编辑、运行、部署全栈网站，一站式解决网站开发需求。支持多种基于 JS 的前后端技术栈。
	* [v0.dev](https://v0.dev/)：Vercel 出品的 AI 网页设计开发工具。通过对话生成网页，可一键发布。主力支持 shadcn/ui (React) + Tailwind 技术栈，后续会支持更多前端技术栈。有免费配额。
	* [Wegic](https://wegic.ai/)：AI 驱动的网页 UI 设计和开发工具。通过自然对话快速生成网站，可通过对话持续修改，可一键发布。
	* [OpenUI](https://github.com/wandb/openui)：开源项目，AI 自动生成前端代码。可根据描述生成 UI 界面，且可以持续输入描述进行修改，可输出 HTML、React、Vue 组件等格式。支持输入中文描述。[在线演示](https://openui.fly.dev/)。
* 其他工具：
	* [CopyCoder](https://copycoder.ai/)：把网页设计稿、原型图转换成适合 AI 编程工具处理的提示词，适合与 Cursor、Windsurf、Bolt.new、v0.dev 等工具配合使用。
	* [Devin](https://www.cognition-labs.com/introducing-devin)：Cognition Labs 推出的 AI 编程机器人，有很强的自主学习和工作能力。内测申请排队中，还未正式开放。
	* [Gru.ai](https://gru.ai/)：一款在线的编程助手 AI Agent，根据用户的任务生成代码，支持 Python 和 TS 语言。
* 推荐书籍：
	* [新书《AI 辅助编程 Python 实战》在翻译了，不容错过！](https://www.cssmagic.net/blog/wx/67)

# AI辅助开发
- AutoDevOps-oups 是一个基于AI的软件开发自动化解决方案
https://github.com/Huterox/auto-dev-ops-oups

- PR Agent - 自动化代码审查助手，帮助开发者快速处理Pull Request  
网址：https://github.com/qodo-ai/pr-agent

- Ellipsis - 提升代码审查质量和效率的AI工具  
网址：https://www.ellipsis.dev/

- Cline - 基于AI的代码编辑器，提供智能代码补全和重构建议  
网址：https://github.com/cline/cline


# 测试
- TestSprite - AI驱动的自动化测试平台，支持多种测试类型  
网址：https://www.testsprite.com/

- KushoAI - 智能测试用例生成工具，自动创建测试场景  
网址：https://kusho.ai/


# AI辅助工具
- DeepSider是一款集成于浏览器侧边栏的AI对话工具
网址：https://deepsider.ai/

- AI Base发现最新产品排名  
网址: https://top.aibase.com/
