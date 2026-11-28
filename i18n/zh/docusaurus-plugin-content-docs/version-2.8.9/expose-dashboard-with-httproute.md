# 使用 HTTPRoute 暴露 Chaos Dashboard

从 Chaos Mesh 2.8.9 开始，可以通过 Helm Chart 的 `dashboard.httpRoute` 配置，使用已有的 Gateway 暴露 Chaos Dashboard。Gateway 监听器需要允许来自 Chaos Mesh 所在命名空间的 HTTPRoute。

将以下配置保存为 `dashboard-httproute.yaml`，并将其中的 Gateway 名称、命名空间和主机名替换为你的实际值。

```yaml
dashboard:
  httpRoute:
    enabled: true
    parentRefs:
      - name: public-gateway
        namespace: gateway-system
    hostnames:
      - chaos.example.com
```

Chart 会生成一条 `HTTPRoute`，将发往 `chaos.example.com` 的请求转发到 `chaos-dashboard` Service。
