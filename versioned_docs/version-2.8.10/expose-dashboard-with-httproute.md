# Expose Chaos Dashboard with HTTPRoute

In Chaos Mesh 2.8.9 and later, use the Helm chart's `dashboard.httpRoute` values to expose the Chaos Dashboard through an existing Gateway. The Gateway listener must accept HTTPRoutes from the namespace where Chaos Mesh runs.

Save the following values as `dashboard-httproute.yaml`. Replace the Gateway name, namespace, and hostname with your own.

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

The chart generates an `HTTPRoute` that forwards requests for `chaos.example.com` to the `chaos-dashboard` Service.
