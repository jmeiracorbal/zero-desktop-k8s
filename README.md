## Zero Desktop k8s example

- Simple sceneario: enterpruse who needs virtual multi-desktops for his developers.
- Install ingress (nginx):

### Update hosts

```bash
nano /etc/hosts
```

```text
127.0.0.1 dev0.zero-desktop.local
127.0.0.1 dev1.zero-desktop.local
127.0.0.1 dev2.zero-desktop.local
127.0.0.1 dev3.zero-desktop.local
127.0.0.1 dev4.zero-desktop.local
```

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

Apply kustomization:

```bash
kubectl apply -k kustomization
```