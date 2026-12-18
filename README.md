# Paper Radar 个人数据

这里保存研究设置、论文记录和日报。程序源码及安装说明见 [Paper Radar](https://github.com/totok22/paper-radar)。

- 在本机控制台修改研究方向与运行计划，保存后点「推送到云端」。
- 云端定时任务调用官方程序。密钥保存在本机或本仓库的 GitHub Actions Secrets 中。
- 本机下载的论文、缓存和密钥文件不纳入版本管理。

程序和数据目录并列放置时，可在程序目录启动控制台。

```bash
.venv/bin/python -m paper_radar -c ../paper-radar-personal/config.yaml ui
```
