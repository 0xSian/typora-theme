# Antigravity Light 主题效果预览

本文档用于验收 **Antigravity Light** 主题在 Typora 中的渲染效果，包含流程图、列表、行内代码、代码块、表格和提示块。

```mermaid
flowchart TD
    A["1. 用户点击快速部署"] --> B["2. Deploy Controller 通过 SSH 连上目标 CVM<br/>复用同一条 ssh_session"]
    B --> C["3. 创建空壳容器<br/>docker run ... -v /data/projects/项目:/app/data ... tail -f /dev/null"]
    C --> D["4. 拉代码 / 装依赖 / 构建（前台命令）<br/>ssh_execute_stream 逐行读回 stdout+stderr"]
    D --> E["写入中控内存 _deploy_progress<br/>阶段切换时落库 MySQL deploy_events（部署日志）"]
    D --> F["5. 后台启动业务进程<br/>docker exec -d 容器 '启动命令 > /app/service.log 2>&1'"]
    F --> G["业务日志持续写入容器内 /app/service.log（启动/运行日志）"]
    F --> H["6. 健康检查（HTTP 轮询端口）"]
    H -->|成功| I["部署完成，SSH 断开<br/>容器继续运行"]
    H -->|失败| J["提前 tail /app/service.log 尾部记入 MySQL<br/>随后 docker rm -f 销毁失败容器"]
```

### 为什么两类日志的处理方式不同？

**1. 装依赖 / 构建阶段（部署日志）：**

- `npm install`、`npm run build` 是一次性前台命令，跑完就会退出。
- **中控用** Python `asyncssh` 的 `ssh_execute_stream`（见 [ssh_client.py](https://example.com)）挂在 SSH 管道另一端，边执行、边一行一行读回输出：
  - **实时先拼接在中控内存** `_deploy_progress`（供前端轮询进度展示）；
  - **每当切换阶段**（如 `installing → building → starting`）时，把上一阶段缓冲内容 flush 写进 MySQL `deploy_events.chunk`。
- **类比**：就像你自己在电脑上 `ssh root@服务器` 后敲 `npm install`，日志一行行滚在你自己屏幕上，远端服务器并没有把这份输出存成文件。

**2. 启动业务阶段（启动 / 运行日志）：**

- `python app.py`、`node server.js` 这类业务服务是**后台常驻进程**，启动后不会自己退出。
- 因此中控必须用 `docker exec -d` 把启动命令放到后台跑，并用 `> /app/service.log 2>&1` 把正常日志和错误日志全部重定向写进容器内的 `/app/service.log`。

---

### 表格样式

| 阶段 | 日志来源 | 存储位置 | 读取方式 |
| --- | --- | --- | --- |
| 装依赖 / 构建 | `ssh_execute_stream` 实时流 | `_deploy_progress` / `deploy_events` | 前端轮询接口 |
| 业务启动 / 运行 | 容器内 `/app/service.log` | 容器文件系统 | 临时 SSH 执行 `tail` |
| 部署失败诊断 | 销毁前抓取尾部日志 | MySQL `deploy_events` | 部署详情页展示 |

### 代码块样式

```python
async def stream_command(conn, command: str) -> int:
    """Execute a foreground command and yield output line by line."""
    async with conn.create_process(command) as proc:
        async for line in proc.stdout:
            buffer.append(line.rstrip("\n"))
        return proc.exit_status or 0
```

### 提示块样式（需开启 GitHub Style Alerts）

> [!NOTE]
> 在 Typora 中勾选 **设置 → Markdown → GitHub Style Alerts** 后，提示块会呈现柔和的浅底色卡片样式。

> [!TIP]
> 如果某个流程图需要自定义节点颜色，直接写 Mermaid `style A fill:#e0f2fe` 依然会生效，不会被主题强行覆盖。

> [!WARNING]
> 更改主题后，若已打开的文档中 Mermaid 折线未立即刷新，重新打开文档或重启 Typora 即可触发重新渲染。
