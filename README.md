# 王佳琦 · 竹心的个人主页

我是王佳琦，也用「竹心」记录创作。这个仓库保存我的公开介绍与静态主页，我把个人经历和项目内容放在可持续维护的 Markdown 文件里。

**[查看我的作品集](https://ygtemple.github.io/wangjiaqi-profile/)**

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [profile.md](profile.md) | 个人介绍与经历内容源 |
| [index.html](index.html) | 生成后的静态主页 |
| [scripts/build_site.py](scripts/build_site.py) | 页面生成脚本 |
| [requirements.txt](requirements.txt) | 构建依赖 |

## 使用方法

修改 profile.md 后，在仓库根目录运行：

```sh
python -m pip install -r requirements.txt
python scripts/build_site.py
```

用浏览器检查 index.html，再部署到 GitHub Pages。

## 当前状态

我用 Markdown 维护经历和作品，更新时先改内容源，再生成网页。
