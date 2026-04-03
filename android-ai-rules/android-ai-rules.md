
### **通用Android客户端项目文档方案 (AI与团队友好型 - Groovy版)**

本方案专为使用 **Groovy (build.gradle)** 构建的 Android 项目设计，核心目标是建立一套自动化、强契约且深度集成 AI 工作流的开发体系。

#### **I. 核心思想：文档即代码 & 视觉与逻辑双驱动**

1.  **文档即代码 (Docs as Code)**: 所有的技术决策、UI 状态机、路由跳转及规范均以 Markdown 格式存储在 `docs/` 目录，随代码一同进行版本管理。
2.  **AI-First 设计**: 文档结构高度标准化，确保 AI 助手（如 Cursor, Windsurf）能通过读取 `docs/` 快速理解项目的架构模式、基础类规范及 UI 渲染逻辑。

---

#### **II. 标准化文档结构**

```plaintext
[your-android-project]/
├── docs/
│   ├── standards/                     # 项目标准与规范
│   │   ├── CONTRIBUTING.md            # 开发与代码规范 (Kotlin/Compose/Git)
│   │   └── PR_CHECKLIST.md            # 合并自检清单 (UI走查、内存检查、权限适配)
│   ├── 1_Architecture_Overview.md     # 架构总览 (Clean Architecture, 依赖注入, 技术栈)
│   ├── 2_Navigation_State_Flow.md     # 路由与全局状态流转 (页面跳转图, 深层链接定义)
│   ├── 3_Local_Storage_Design.md      # 本地存储设计 (Room 数据库, DataStore)
│   ├── 4_UI_Component_Library.md      # 核心UI组件规范 (设计系统/设计稿链接)
│   ├── ADR/                           # 架构决策记录 (Architectural Decision Records)
│   ├── local/                         # 本地临时目录 (Git忽略，用于存放草稿)
│   │   └── 功能交互方案初稿.md
│   └── tasks/                         # 任务驱动的开发文档归档 (核心动态文档)
│       └── 20251015-feat-payment-ui/
│           ├── 设计方案.md         # 包含 UI 状态机与 ViewState 定义
│           ├── 实施计划.md             # 分步骤开发计划
│           ├── 实施记录.md             # 开发过程日志
│           └── 视觉验收报告.md         # 截图对比与自测结果
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/ (or kotlin/)
│   │   │   └── assets/
│   │   │       └── schemas/           # Room 自动生成的数据库 Schema JSON
│   └── build.gradle                   # 模块构建文件 (Groovy)
├── .gitignore                         # 必须包含 'docs/local/'
├── build.gradle                       # 项目根构建文件 (Groovy)
├── settings.gradle                    # 项目设置文件 (Groovy)
└── README.md                          # 项目入口，导航至 docs/ 目录
```

---

#### **III. 四层文档体系详解**

##### **第一层：项目入口 (`README.md`)**
*   **内容**: 项目职责描述、开发环境要求（JDK 17+, Gradle 8.x+）、多渠道配置说明。
*   **AI 引导**: 明确指出 `docs/standards/` 目录存放着 AI 助手必须遵守的开发准则。

##### **第二层：高阶设计与契约文档 (`/docs` 目录)**

**1. `docs/standards/` (开发标准)**
*   **内容**: 包含 `CONTRIBUTING.md`。明确定义：
    *   **Groovy 脚本规范**: 依赖项管理的统一方式（如 `ext` 变量或 `libs.versions.toml`）。
    *   **代码风格**: Compose 函数命名、ViewModel 状态管理逻辑。

**2. `1_Architecture_Overview.md` (架构总览)**
*   **内容**: 描述项目的 **Clean Architecture** 实现（Data, Domain, UI）。使用 Mermaid 绘制模块依赖图。

**3. `2_Navigation_State_Flow.md` (路由契约)**
*   **内容**: 结构化记录所有路由。表格列出：`Route Path`, `Required Args`, `Auth Required` 等。

**4. `3_Local_Storage_Design.md` (数据设计)**
*   **内容**: Room 表结构详情。
*   **同步要求**: 每次修改 Entity，必须同步更新此文档中的表格描述，确保其作为“数据真相源”。

##### **第三层：代码级文档 (KDoc & Previews)**

**1. KDoc (Kotlin 注释)**
*   **规范**: 为每个 ViewModel 的 `ViewState`（状态类）和 `UserIntent`（事件类）编写详尽注释。

**2. Compose Previews**
*   **目标**: 无需真机即可预览 UI。为组件编写不同业务状态（Loading, Success, Empty, Error）的 `@Preview` 函数。

##### **第四层：任务驱动的开发归档 (`/docs/tasks/`)**

*   **设计方案.md**: 编码前，由 AI 助手分析需求后生成的具体实现路径，包括 `ViewState` 结构定义。
*   **实施计划.md**: 任务拆解（例如：1. 接口 Mock -> 2. Room 迁移 -> 3. ViewModel 编写 -> 4. UI 联调）。
*   **实施记录.md**: 实时记录开发过程、解决的 Bug、针对不同 Android 版本的兼容性处理。

---

#### **IV. AI 驱动的“文档先行”工作流**

**第一步：需求与初稿 (人类)**
*   在 `docs/local/` 下放入 UI 需求描述或交互图链接。

**第二步：方案分析与建模 (AI)**
*   AI 读取 `docs/local/` 需求，查阅 `docs/1_Architecture_Overview.md` 确认架构规范。
*   AI 在 `docs/tasks/YYYYMMDD-feat-name/` 创建 **`设计方案.md`**。

**第三步：方案核对 (人机)**
*   开发者审核 AI 设计的 `ViewState` 是否冗余，接口调用逻辑是否正确。

**第四步：任务执行 (AI + 人类)**
*   AI 根据方案生成代码。
*   若涉及数据库表结构变更，AI 必须修改 `app/build.gradle` 中的 Room 配置（如增加版本号），并同步更新 `docs/3_Local_Storage_Design.md`。

---

#### **V. 集成化同步检查点**

1.  **构建文件同步**: 修改 `build.gradle` 引入新库后，需在 `docs/1_Architecture_Overview.md` 的技术栈列表中备案。
2.  **数据契约同步**: 任何 Entity 或 DTO 的变更，必须在同一个代码提交中更新 `docs/2_Navigation_State_Flow.md` 或 `docs/3_Local_Storage_Design.md`。
3.  **任务闭环**: 任务完成后，`docs/tasks/` 下的 **`实施记录.md`** 必须包含最终的自测截图或视频链接（如有）。

---

通过此方案，您不仅拥有了清晰的 Groovy 构建环境，还建立了一套完全围绕 `docs/` 目录运行的开发体系，极大地提升了团队协作和 AI 辅助编程的准确度。