# Kubernetes Debugging Notes

- Check pod status: `kubectl get pods -o wide`
- Describe problem pod: `kubectl describe pod <name>`
- Container logs: `kubectl logs <pod> -c <container> --tail=50`
- If pod is CrashLoopBackOff, check previous logs: `kubectl logs --previous`
- Events are often clearer: `kubectl get events --sort-by=.lastTimestamp`
- Debug a node with: `kubectl debug node/<node> -it --image=busybox`
- Port forward for local access: `kubectl port-forward pod/<name> 8080:80`
- Image pull issues usually show in describe; verify registry auth and network.
- Config issues: compare `kubectl get cm -o yaml` with the path mounted in the pod.
