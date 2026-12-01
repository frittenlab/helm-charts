# unifi-controller

![Version: 0.7.0](https://img.shields.io/badge/Version-0.7.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

A Helm Chart for the [UniFi WiFi Controller](https://ui.com/).

## Installing the Chart

```shell
helm upgrade --install unifi-controller frittenlab/unifi-controller
```

## Complex values

### ingress

```yaml
ingress:
  enabled: true
  hostname: chart-example.local
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: HTTPS
```

### httproute

Deploys a [Gateway API](https://gateway-api.sigs.k8s.io/) `HTTPRoute` for the chart's Service. It attaches to an **existing** `Gateway` via `parentRefs`; the chart does not create a Gateway. Requires the Gateway API CRDs to be installed.

```yaml
httproute:
  enabled: true
  backendport: 8443
  parentRefs:
    - name: my-gateway
      namespace: gateway-namespace
      sectionName: https
  hostnames:
    - chart-example.local
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| image.repository | string | `"frittenbude/unifi"` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.tag | string | `"v10.6.101"` |  |
| namespaceOverride | string | `nil` | Override the release namespace for multi-namespace deployments in combined charts |
| serviceAccount.create | bool | `true` | Specifies whether a service account should be created |
| serviceAccount.name | string | `"unificontroller"` | The name of the service account to use. If not set and create is true, a name is generated using the fullname template |
| updateStrategy.type | string | `"Recreate"` | Update strategy of the Deployment |
| securityContext | object | `{}` | Configure the pod security context |
| resources | object | `{}` | Resource and limits configuration |
| tcpService.annotations | object | `{}` | Annotations for the TCP Service |
| tcpService.type | string | `"ClusterIP"` | Type of the TCP Service |
| tcpService.loadBalancerIP | string | `{}` |  |
| tcpService.loadBalancerSourceRanges | list | `[]` |  |
| tcpService.externalTrafficPolicy | string | `{}` |  |
| udpService.annotations | object | `{}` | Annotations for the UDP Service |
| udpService.type | string | `"ClusterIP"` | Type of the UDP Service |
| udpService.loadBalancerIP | string | `{}` |  |
| udpService.loadBalancerSourceRanges | list | `[]` |  |
| udpService.externalTrafficPolicy | string | `{}` |  |
| ingress.enabled | bool | `false` | Generate an Ingress resource |
| ingress.ingressClassName | string | `nil` | Specify an ingressClassName |
| ingress.hostname | string | `nil` | Ingress hostname |
| ingress.annotations | object | `{}` | Annotations for the ingress |
| ingress.path | string | `"/"` |  |
| ingress.pathType | string | `"Prefix"` |  |
| ingress.tls | list | `[]` | TLS configuration for the ingress |
| httproute.enabled | bool | `false` | Enable a Gateway API HTTPRoute. It only attaches to an existing Gateway via parentRefs, the chart does not create a Gateway. Requires the Gateway API CRDs to be installed. |
| httproute.annotations | object | `{}` | Annotations to add to the HTTPRoute resource |
| httproute.additionalLabels | object | `{}` | Additional labels for the HTTPRoute resource |
| httproute.backendport | int | `8443` | Port of the Service to route traffic to (8443 is the UniFi web UI) |
| httproute.parentRefs | list | `[]` | Existing Gateways to attach this route to. The Gateway is not created by this chart. |
| httproute.hostnames | list | `["chart-example.local"]` | Hostnames the route should match |
| httproute.rules | list | `[{"matches":[{"path":{"type":"PathPrefix","value":"/"}}]}]` | Rules of the route, see https://gateway-api.sigs.k8s.io/api-types/httproute/ |
| persistentVolumeClaim.enabled | bool | `false` | Set to true to use a PVC |
| persistentVolumeClaim.accessModes | list | `["ReadWriteOnce"]` | Access modes of the PVC |
| persistentVolumeClaim.size | string | `"1Gi"` | Size of the PVC |
| persistentVolumeClaim.storageClass | string | `nil` | Set a storageClass, otherwise the default class is used |
