# 个人主页

基于 [Minimal Light](https://github.com/yaoyao-liu/minimal-light) 主题（CC0），布局参考 zhang-yingyi.github.io。

## 改哪里

| 内容 | 文件 |
| --- | --- |
| 姓名、职位、学校、邮箱、社交链接、头像 | `_config.yml` |
| 自我介绍、实习、学术服务、其他论文 | `index.md` |
| 新闻 | `_data/news.yml` |
| 奖项 | `_data/awards.yml` |
| 教育经历 | `_data/education.yml` |
| 论文列表 | `_data/publications.yml` |
| 头像 / 论文配图 / 校徽 / 简历 | `assets/img/`、`assets/img/covers/`、`assets/img/badges/`、`assets/files/` |

## 发布到 GitHub Pages

1. 在 GitHub 新建仓库，名字必须是 `<你的用户名>.github.io`。
2. 把本文件夹内容推送到该仓库的 `main` 分支。
3. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
4. 一两分钟后访问 `https://<你的用户名>.github.io/`。

## 本地预览

```bash
bundle install
bundle exec jekyll serve
```
