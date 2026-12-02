# 月帆群岛 · GitHub Pages 回退练习

[线上首页](https://carloyoung01.github.io/bali-pages-rollback-demo/) · [静态 CSS](https://carloyoung01.github.io/bali-pages-rollback-demo/style.css) · [部署记录](https://github.com/carloyoung01/bali-pages-rollback-demo/actions)

发布源为 `main` 的根目录。月帆群岛、景点和宣传文案均为虚构。

| 阶段 | GitHub 提交 | 页面主标题 |
| --- | --- | --- |
| 首发 HTML 和 CSS | [`0897791`](https://github.com/carloyoung01/bali-pages-rollback-demo/commit/0897791621929f58c25627d0e430f5bc78ec292b) | 第一次去月帆群岛 |
| 修改标题 | [`a0c5f2f`](https://github.com/carloyoung01/bali-pages-rollback-demo/commit/a0c5f2f8b1affa64feb95cf01f80fc091d0e1763) | 月帆群岛周末特刊 |
| 回退标题 | [`335a2dc`](https://github.com/carloyoung01/bali-pages-rollback-demo/commit/335a2dcf9a6d2cddb3da4dbb47c51645452fac16) | 第一次去月帆群岛 |

演练时在本地执行 `git revert --no-edit a0c5f2f8b1affa64feb95cf01f80fc091d0e1763` 生成反向提交。随后用已登录的 GitHub 网页提交相同反向改动，将原提交号写进回退提交正文。标题更新和回退各保留一条 GitHub 历史记录。
