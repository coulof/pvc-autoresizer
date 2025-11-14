# Integration with a Secured Prometheus

Prometheus can be secured with [TLS Encryption](https://prometheus.io/docs/guides/tls-encryption/) & [Authentication](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#http_config).

A popular method with Kubernetes is to use `ServiceAccount` to protect


```
helm install --create-namespace --namespace pvc-autoresizer pvc-autoresizer pvc-autoresizer/pvc-autoresizer --set "controller.args.prometheusURL=https://prometheus-k8s-openshift-monitoring.apps.clustername.domain]/" --set "controller.args.bearerToken=[YOUR_BEARER_TOKEN]"
kubectl get pods -n pvc-autoresizer
```

## TODO
[ ] Support proper TLS not just `InsecureSkipVerify: true`
[ ] Add support for other authentication method than bearer token
[ ] Move token to environment variables
