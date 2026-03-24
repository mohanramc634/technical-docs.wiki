```
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update
```
```
helm install falco falcosecurity/falco \
  --namespace falco \
  --set tty=true \
  --set driver.kind=modern_ebpf
```
```
helm install falco falcosecurity/falco \
  --namespace falco \
  --set tty=true \
  --set driver.kind=modern_ebpf \
  --set falcosidekick.enabled=true \
  --set falcosidekick.webui.enabled=true
```

 /etc/falco/rules.d/custom_rules.yaml

```
 cat /etc/shadow
 grep -r "BEGIN RSA PRIVATE" /etc/
 grep -r "aws_access_key_id" /etc/
 ln -s /etc/shadow /tmp/shadow_link
 curl -k https://kubernetes.default.svc.cluster.local
```