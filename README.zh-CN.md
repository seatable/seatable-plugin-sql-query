# seatable-plugin-sql-query

[English](README.md)

SQL 查询是 SeaTable Base 插件，用于通过 SQL 查询子表数据。插件将 SQL 发送到 SeaTable API 网关，并按 SeaTable 的字段格式显示结果。

- 新建、重命名、排序和删除查询视图。每个视图最后一次提交的 SQL 保存在当前 Base 的插件设置中。
- 执行查询，在表格中浏览结果，并展开查看单条记录。
- 将成功查询的结果导出为同一 Base 中的新子表。导出需要新建子表的权限。

## 本地开发

### 安装与配置

准备一个浏览器能够访问的 SeaTable 测试 Base，并为该 Base 创建一个 API Token。需要测试保存视图和导出结果时，请使用有读写权限的 Token。

在仓库根目录安装锁定的依赖，并复制本地配置模板。

```sh
npm ci
cp -n src/setting.local.dist.js src/setting.local.js
```

复制命令使用[配置模板](src/setting.local.dist.js)，并保留已有的本地配置。编辑 `src/setting.local.js`，填入测试 Base 的信息。Git 会忽略这个文件，真实 Token 请保存在这里。

```js
export default {
  APIToken: '<base-api-token>',
  server: 'https://seatable.example.com',
  workspaceID: '1',
  dtableName: 'SQL Query Test',
  lang: 'zh-cn',
};
```

| 配置项 | 用途 |
| --- | --- |
| `APIToken` | 为测试 Base 创建的 API Token。SDK 用它换取 Base 访问令牌。 |
| `server` | 测试 Base 所在 SeaTable 实例的根地址，包含协议和必要的端口。插件据此构建 API 网关地址。即使开发页面运行在另一个端口，这里也填写 SeaTable 服务地址。 |
| `workspaceID` | Base 所在工作空间的 ID，填写字符串。SDK 在构建部分 Base 相关地址时会用到它。 |
| `dtableName` | 工作空间中显示的 Base 名称，SDK 在部分 Base 请求中会用到它。要查询的子表由 SQL 指定。 |
| `lang` | 插件界面语言。可选值为 `de`、`en`、`es`、`fr`、`pt`、`ru` 和 `zh-cn`。 |
| `loadVerbose` | 可选。设为 `false` 可以关闭本地配置加载成功时的控制台提示。 |

[`src/setting.js`](src/setting.js) 用本地配置覆盖开发默认值，且在运行 `npm start` 时要求 `src/setting.local.js` 必须存在（生产构建使用 [`src/entry.js`](src/entry.js)，不依赖该文件）。初始化时，SDK 会从 SeaTable 获取 `dtableUuid` 和 `accessToken`。

### 启动与验证

```sh
npm start
```

打开终端中显示的本地地址，默认为 `http://localhost:3000`。如需更换端口，可以执行 `PORT=3001 npm start`。开发页面会直接连接配置的 Base 并打开插件。验证连接时，把下面的 `Table1` 换成测试 Base 中的子表名称，然后点击 **查询** 或按 Enter 键。

```sql
SELECT * FROM `Table1` LIMIT 10
```

### 更新翻译

修改 `public/locale/` 下的翻译源 JSON 文件后，执行以下命令重新生成 `src/locale/lang/` 中的运行时翻译文件：

```sh
npm run translate
```

## 测试

```sh
npm test -- --watchAll=false
```

单元测试覆盖导出时按列 ID 读取结果，以及回退到列 key 的行为。验证集成时，在测试 Base 中执行查询并导出结果。

## 构建与安装

```sh
# 编译生产产物到 build/
npm run build

# 重新构建并清空 plugin-zip/，生成 sql-query-<version>.zip
npm run build-plugin
```

安装包的名称和版本取自 [`plugin-config/info.json`](plugin-config/info.json)。发布新版本时，同步更新这个文件和 [`package.json`](package.json) 中的版本，以及依赖锁文件中的版本。

通过 SeaTable 的插件管理上传 ZIP，然后在已启用插件的 Base 中打开 **SQL 查询**。生产入口负责向 SeaTable 注册插件，并使用浏览器中已打开的 Base。

## 插件目录结构说明

```text
build/ ----------------------------- 生产环境编译产物（构建后生成，Git 忽略）
config/ ---------------------------- Webpack 和测试构建配置
plugin-config/ --------------------- 插件元数据和图标
plugin-zip/ ------------------------ 插件 ZIP 安装包（打包后生成，Git 忽略）
public/ ---------------------------- 本地开发资源与翻译源文件
  index.html ----------------------- 本地开发 HTML 入口页面
  locale/ -------------------------- 翻译源 JSON 文件
  media/ --------------------------- 本地开发使用的界面样式和图标字体
scripts/ --------------------------- 开发、构建、打包和翻译脚本
src/ ------------------------------- 插件源码
  api/ ----------------------------- SQL 查询、关联记录请求和本地查询历史
  assets/ -------------------------- 样式和图片
  components/ ---------------------- 弹窗、单元格格式化及其他界面组件
  constants/ ----------------------- 插件常量
  locale/ -------------------------- 运行时翻译文案
  model/ --------------------------- 查询视图模型
  pages/ --------------------------- 查询视图标签页、SQL 输入和结果表格
  utils/ --------------------------- 单元格值转换、表格布局及其他工具
  app.js --------------------------- 管理查询视图并将结果导出为新子表
  entry.js ------------------------- 插件在 SeaTable 中的入口
  index.js ------------------------- 本地开发入口
  setting.js ----------------------- 加载开发配置
  setting.local.dist.js ------------ 本地配置模板
  setting.local.js ----------------- 开发者创建的本地配置（Git 忽略）
tests/ ----------------------------- 单元测试
```
