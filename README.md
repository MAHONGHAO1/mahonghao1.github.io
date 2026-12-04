# mahonghao1.github.io

具身智能数据工程作品集。纯静态页面，GitHub Pages 托管，不起后端。

**在线**：<https://mahonghao1.github.io/>

## 里面有什么

| 路径 | 内容 |
| --- | --- |
| `/` | 首页：RoboData（v0.18.0）、Agent Shared Workspace（PyPI）、两套脱敏内部系统，以及早期副项目 Fund Lens 入口 |
| `/robodata/` | RoboData 深度页：八节点流水线图、质检门禁交互演示、工作台视图与验证边界 |
| `/demo/` | Fund Lens 离线只读演示：固定净值快照，无需安装 Python |
| `resume-mahonghao.pdf` | 简历 |

## 本地预览

```bash
python -m http.server 8000
# 打开 http://127.0.0.1:8000/
```

页面只依赖静态资源，没有构建步骤，改 `index.html` 直接生效。

## 边界

- 不跑后端服务：各项目的真实本地服务需在对应仓库克隆运行，这里仅提供静态截图与交互演示
- 所有工作台截图取自本机真实运行，真实视频抽帧单独标注；历史界面标明版本
- 不使用第三方统计脚本；不收集访客信息
