# 知识库：本地部署的n8n连国外 + 内网穿透 

---

## 一、环境准备
- **宿主机**：Windows + WSL2（Ubuntu 24.04）  
- **必备软件**：Docker Desktop（WSL2 后端）、Clash（或其他代理客户端）  
- **域名**：任意顶级域名（xyz/top/cn 等，首年 ≈ ¥5–¥10）  
- **Cloudflare 账号**：免费计划即可

---

## 二、WSL2 网络打通代理
1. **获取 Windows 在 WSL2 网段的 IP**  
   ```bash
   ip route | grep -i default | awk '{print $3}'   # 例：172.30.192.1
   ```
2. **Clash 配置**  
   - General → **Allow LAN** 打开  
   - config.yaml 里监听 `0.0.0.0:7890`（必须 `bind-address: 0.0.0.0`）  
   - Windows 防火墙 → 入站允许 TCP 7890
3. **验证代理**  
   ```bash
   curl -x http://172.30.192.1:7890 https://discord.com/api/v10/invites/n8n
   # 应返回 JSON
   ```

---

## 三、n8n 部署（Docker + 数据持久化）
```bash
# 1. 旧容器无卷：先备份
docker start n8n
docker exec n8n tar czf /tmp/n8n-data.tar.gz -C /home/node .n8n
docker cp n8n:/tmp/n8n-data.tar.gz ~/n8n-data.tar.gz
docker stop n8n && docker rm n8n

# 2. 解压到本地目录
mkdir -p ~/n8n-data
tar xzf ~/n8n-data.tar.gz -C ~/n8n-data --strip-components=1

# 3. 启动新容器（挂卷 + 代理环境变量）
docker run -d --name n8n \
  -p 5888:5678 \
  -e HTTP_PROXY=http://172.30.192.1:7890 \
  -e HTTPS_PROXY=http://172.30.192.1:7890 \
  -v ~/n8n-data:/home/node/.n8n \
  n8nio/n8n
```
**端口冲突**：宿主机 5678 被占 → 换 5888（或任意空闲端口）  
**访问**：http://localhost:5888（本地）或 https://n8n.yourdomain.com（穿透后）

---

## 四、Cloudflare Tunnel（永久免费、不限流量）
1. **域名托管**：注册商后台把 NS 改为 Cloudflare 提供的两条 → 等待 ✅ Active
2. **创建 Tunnel**  
   Cloudflare Zero Trust → Networks → Tunnels → Cloudflared → Docker 命令
3. **运行容器**（学校笔记本 WSL2）
   ```bash
   docker run -d --name cloudflared --restart unless-stopped \
     cloudflare/cloudflared:latest \
     tunnel --no-autoupdate run --token <你的token>
   ```
4. **Public Hostname 路由**  
   | 字段 | 值 |
   |---|---|
   | Subdomain | `n8n` |
   | Domain | 你的主域名 |
   | Type | HTTP |
   | URL | `http://host.docker.internal:5888`（WSL2）<br>或 `http://172.30.192.1:5888`（若 502） |
5. **验证**  
   https://n8n.yourdomain.com 打开 n8n 登录页 → OK

---

## 五、Discord Level-1 认证
1. **n8n 里新建 HTTP Request**  
   - Method: POST  
   - URL: `https://internal.users.n8n.cloud/webhook/discord-level1`  
   - Body → JSON: `{"your_id": "你的DiscordID"}`  
   - Settings → Proxy: `http://172.30.192.1:7890`  
2. **Execute** → 返回 200 → 认证完成！

---

## 六、日常维护 & 坑
| 场景 | 操作 |
|---|---|
| 关机/休眠 | Tunnel 断，外网无法访问；长期用保持笔记本联网 |
| 端口再冲突 | `docker ps -a --filter "publish=xxxx"` 查占用 → 停/换端口 |
| 数据备份 | 定期 `tar czf n8n-backup.tar.gz -C ~/n8n-data .` |
| 安全加固 | Cloudflare Access → 加邮箱/OTP 策略，防扫描 |
| 换电脑 | 把 `~/n8n-data` + Tunnel token 迁过去即可 |

---

## 七、一键命令合集（保存即用）
```bash
# 1. 取 WinIP
WinIP=$(ip route | awk '$1=="default"{print $3}')

# 2. 启动 n8n（代理+卷）
docker run -d --name n8n -p 5888:5678 \
  -e HTTP_PROXY=http://$WinIP:7890 \
  -e HTTPS_PROXY=http://$WinIP:7890 \
  -v ~/n8n-data:/home/node/.n8n \
  n8nio/n8n

# 3. 启动 Tunnel（一次性复制Cloudflare给出的命令）
docker run -d --name cloudflared --restart unless-stopped \
  cloudflare/cloudflared:latest \
  tunnel --no-autoupdate run --token <token>
```

---

> 把这份 Markdown 丢进 Obsidian / Notion / 语雀，**以后换电脑、帮同学、二次部署，10 分钟就能复现全套环境**。  
> **有任何步骤报错，直接贴日志，我继续陪你冲！**
