# Vue 计算器
基于 Vue3 + Vite 实现的简易计算器，参考 Windows 计算器交互，采用增量开发，每一个功能单独提交，可查看完整开发流程。

## 技术栈
- Vue 3
- Vite
- JavaScript

## 功能清单
1. 数字输入、小数点防重复
2. C 全清、CE 清除当前输入、退格删除
3. 内存功能：MC、MR、MS、M+、M-
4. 四则运算、正负切换、百分比、平方、平方根、倒数
5. 异常处理：除零、负数开方提示、超长输入限制
6. 样式模拟 Win11 计算器视觉效果

## 项目启动
```bash
# 安装依赖
npm install
# 启动开发服务
npm run dev
# 打包静态文件
npm run build

## 开发说明

本项目一共 24 个 commit，每次提交只新增一个功能点：

- step1：计算器组件布局骨架
- step2：App 引入渲染组件
- step3～step23：依次实现输入、清除、内存、运算、异常校验逻辑
- step24：美化样式

查看提交时序：

```
git log --oneline --reverse
```

## 补充

仓库不含 `node_modules`，拿到源码后自行安装依赖运行。

```

### .gitignore
```

node_modules/
dist/
.DS_Store
*.log

```

两个文件保存好，放到项目根目录，再执行：
```powershell
git add .
git commit -m "add README and gitignore"
git push
```