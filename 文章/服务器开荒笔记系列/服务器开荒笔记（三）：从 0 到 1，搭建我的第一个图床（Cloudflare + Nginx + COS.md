
# 服务器开荒笔记（三）：从 0 到 1，搭建我的第一个图床（Cloudflare + Nginx + COS）

> 在前两篇里，我做了两件事：
> - 把终端环境整理顺手
> - 把 DNS / Cloudflare 的“地图”先画清楚
>
> 从这一篇开始，才是真正的「下地干活」。

这篇文章，我会**完整记录**我第一个图床是如何一步步搭起来的。  
不是“最佳方案”，而是一个**在备案期也能跑、结构清晰、可演进**的版本。

---

## 一、目标和前提说明（先把边界说清楚）

在动手之前，先把我的实际前提交代清楚：

- 一台腾讯云服务器（Ubuntu）
- 一个域名，**未备案**
- 服务器 **不能直接对外开放 80 / 443**
- 图片存储使用 **腾讯云 COS**
- 域名 DNS 已托管到 **Cloudflare**

所以，这个图床的核心目标是：

> **在不开放公网端口的情况下，让图片能通过域名访问**

---

## 二、整体架构先行（先知道自己在搭什么）

先给出最终结构，再解释每一块是干嘛的：

```

用户
↓
Cloudflare（橙云）
↓
Cloudflare Tunnel
↓
Nginx（本机）
↓
腾讯云 COS

```

你可以把它理解为：

- Cloudflare：流量入口
- Tunnel：安全隧道（备案期关键）
- Nginx：中转 + 缓存
- COS：真正存图的地方

![图床整体架构示意图](https://cdn.fangenwu.cn/images/blog/image-20260109194204731.png)


---

## 三、准备 COS：图真正存在哪里

图床的第一件事，不是配服务器，而是先想清楚：

> **图片到底存哪？**

我选择的是腾讯云 COS，对象存储只干一件事：  
**稳定、便宜地存文件**。

### 1️⃣ 创建 COS Bucket

- 地域：南京（或你离用户最近的地域）
- 访问权限：私有 / 公有均可（后面通过代理控制）

<img src="https://cdn.fangenwu.cn/images/blog/image-20260109184728319.png" alt="创建存储桶" style="zoom:50%;" />

### 2️⃣ 拿到 COS 访问域名

COS 会给你一个类似这样的地址：

> https://pic-storage-xxxxx.cos.ap-nanjing.myqcloud.com


后面 Nginx 的所有图片请求，都会转发到这个地址。

---

## 四、在服务器上安装并运行 Nginx（中转核心）

接下来进入服务器。

### 1️⃣ 安装 Nginx

```bash
apt update
apt install -y nginx
````

启动后，先别急着对外访问，
我们只是需要它在 **本机监听一个端口**。

---

### 2️⃣ 编写第一个图床 Nginx 配置

我给图床单独写了一个非常干净的配置，只干一件事：

> 把 `/images/` 请求转发给 COS

```nginx
events {}

http {
    include mime.types;
    default_type application/octet-stream;

    proxy_cache_path /tmp/nginx
        levels=1:2
        keys_zone=imgcache:10m
        inactive=7d;

    server {
        listen 80;
        server_name cdn.example.com;

        location /health {
            return 200 "ok";
        }

        location /images/ {
            proxy_pass https://pic-storage-xxxxx.cos.ap-nanjing.myqcloud.com/;
            proxy_set_header Host pic-storage-xxxxx.cos.ap-nanjing.myqcloud.com;

            # 允许图片直接预览
            proxy_hide_header Content-Disposition;
            add_header Content-Disposition "inline";

            # 跨域（方便前端 / Markdown 引用）
            add_header Access-Control-Allow-Origin *;

            # Nginx 本地缓存
            proxy_cache imgcache;
            proxy_cache_valid 200 302 7d;

            # 浏览器缓存
            expires 30d;
            add_header Cache-Control "public, no-transform";

            # 调试用
            add_header X-Proxy-Cache $upstream_cache_status;
        }
    }
}
```

![Nginx 图床配置](https://cdn.fangenwu.cn/images/blog/image-20260109185531568.png)

---

## 五、为什么我需要 Cloudflare Tunnel（重点）

到这里你可能会问：

> “既然 Nginx 已经监听 80 了，为什么我还访问不了？”

答案是：
**域名未备案，80 / 443 不能直接对外提供服务。**

这时，Cloudflare Tunnel 就成了关键角色。

---

## 六、配置 Cloudflare Tunnel（备案期的入口）

Cloudflare Tunnel 的作用只有一个：

> **把 Cloudflare 的流量，安全地“引进”到你服务器本机端口**

### 1️⃣ 创建 Tunnel

```bash
cloudflared tunnel create my-img-server
```

![Tunnel创建](https://cdn.fangenwu.cn/images/blog/image-20260109185712929.png)



---

### 2️⃣ 绑定域名到 Tunnel

我只绑定了一个入口域名：

```
cdn.example.com
```

Tunnel 配置逻辑类似这样：

```yaml
ingress:
  - hostname: cdn.example.com
    service: http://localhost:80
  - service: http_status:404
```

![Tunnel域名绑定](https://cdn.fangenwu.cn/images/blog/image-20260109185834491.png)



---

## 七、Cloudflare DNS 配置（真正对外的那一步）

在 Cloudflare 的 DNS 面板中：

```dns
cdn.example.com
CNAME → xxxxx.cfargotunnel.com
☁️ 橙云
```

这一步的真实含义是：

* 用户访问 cdn.example.com

* 流量进入 Cloudflare

* Cloudflare 通过 Tunnel 转发到你本机 Nginx

  ![Cloudflare DNS 配置](https://cdn.fangenwu.cn/images/blog/image-20260109190139439.png)



---

## 八、最终效果验证

现在，你可以试着访问：

[Bing壁纸-废墟之上，椋鸟群舞](https://cdn.fangenwu.cn/images/wallpapers/bing/2026-01-07/image.jpg)
```
https://cdn.fangenwu.cn/images/wallpapers/bing/2026-01-07/image.jpg
```


如果一切正常：

* 图片能加载
* Header 中能看到 `X-Proxy-Cache`
* COS 中有真实文件

![cdn加速已生效](https://cdn.fangenwu.cn/images/blog/image-20260109195709526.png)
![Bing壁纸](https://cdn.fangenwu.cn/images/blog/image-20260109190633210.png)



---

## 九、这一版图床的优缺点总结

### 优点

* 备案期也能使用
* 服务器 IP 不暴露
* 架构清晰
* 后期可无痛升级

### 缺点

* 国内访问速度一般
* Tunnel 路径较长
* 不适合大规模外部访问

---

## 十、备案通过那一刻，只需要三步：

### ① DNS 改一条

```dns
cdn.fangenwu.cn
A → xxx.xxx.xx.xx
☁️ 橙云
```

（不再指向 cfargotunnel）

### ② 关掉 Tunnel（或保留但不接图床）

```bash
cloudflared stop
```

### ③ Nginx 一行都不用改

因为你现在用的就是：

```
Cloudflare → Nginx → COS
```

只是 **Cloudflare → Nginx 的路径**从 Tunnel 变成了公网。

