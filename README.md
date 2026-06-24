# Python 函数大冒险 🐍✨

一份给小学生学习 Python 函数知识的闯关式教学网页。手绘温暖明亮风格，6 关递进，闯关答题解锁下一关。

## 🎮 包含的关卡

1. 📦 认识函数 — 魔法盒子比喻
2. 🦸 函数的本领 — 写一次用无数次
3. ✨ 创造函数 — `def` 三件套
4. 🎁 参数是什么 — 礼物比喻
5. 🤝 实参与形参 — 演员 vs 角色
6. 🚀 参数的传递方式 — 位置 / 关键字 / 默认参数

## 🚀 部署到 GitHub Pages

仓库推送到 GitHub 后：

1. 进入仓库 **Settings → Pages**
2. **Source** 选择 `Deploy from a branch`
3. **Branch** 选择 `main` / `(root)`
4. 保存后等待 1-2 分钟，即可通过类似地址访问：
   `https://你的用户名.github.io/python-hanshu-zhishi/`

## 💻 本地预览

```bash
# 任一方式
python3 -m http.server 8000
# 或
npx serve .
```

然后浏览器打开 `http://localhost:8000/`。

## 📂 文件结构

- `index.html` — 入口（自动跳转到主页面）
- `python函数知识.html` — 主教学页面
- `.nojekyll` — 关闭 Jekyll 处理，确保中文文件名正常访问
