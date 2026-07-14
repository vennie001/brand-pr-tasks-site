# 品牌公关部 · 周任务看板

品牌公关部每周例会使用的任务进度看板，按分类展示全部任务，支持搜索、筛选、添加、编辑、删除和状态管理。

## 部署方式

### 方式一：GitHub Pages（推荐，免费）

1. 打开 [github.com](https://github.com) 并登录
2. 点右上角 `+` → **New repository**
3. **Repository name** 填 `brand-pr-tasks`（或其他名字），设为 **Public**
4. 创建后，在仓库页面点 **Add file** → **Upload files**
5. 把本目录下的 `index.html` 文件拖进去，点 **Commit changes**
6. 进入仓库 **Settings** → 左侧 **Pages**
7. **Branch** 选 `main`，**文件夹**选 `/ (root)`，点 **Save**
8. 等一两分钟，你的网站就会出现在 `https://你的用户名.github.io/brand-pr-tasks/`

### 方式二：Netlify（拖拽即用，免费）

1. 打开 [netlify.com](https://app.netlify.com) 并登录
2. 把本文件夹的 `index.html` 拖到 Netlify 的部署区域
3. 等几秒，Netlify 会自动生成一个可公开访问的网址

## 数据说明

所有任务数据存储在浏览器的本地缓存中，换设备不共享。如需迁移数据，可以在页面上使用"导出"功能下载 JSON 备份。

## 功能

- 按 6 个分类展示任务（重点项目、社媒、PR、设计、视频、常规）
- 搜索、分类筛选
- 添加、编辑、删除任务
- 状态一键切换（进行中→已完成→中断→待开始）
- 顶部统计数据总览
- 团队各人任务量卡片
- 折叠/展开分类
- 数据导出/导入备份
