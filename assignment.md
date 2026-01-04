# Debug Operations in Kubernetes

Debug operations in Kubernetes help you identify, investigate, and resolve issues in Kubernetes resources using built-in command-line interface (CLI) tools. The `kubectl` CLI communicates with the Kubernetes API server to interact and debug these resources.

## Commonly Used kubectl Commands

This section describes commonly used `kubectl` commands for debugging Kubernetes resources.

#### `kubectl get pods --namespace <namespace>`
**Description:** Lists all pods in the specified namespace.  
**Example:**
```shell
kubectl get pods --namespace default
```
**Output:**
```shell
NAME                     READY   STATUS    RESTARTS   AGE
nginx-66686b6766-pspc8   1/1     Running   0          67m
```

#### `kubectl logs <pod-name>`
**Description:** Displays logs of a pod.
**Example:**
```shell
kubectl logs nginx-66686b6766-pspc8
```
**Output:**
```shell
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/01/02 01:19:16 [notice] 1#1: using the "epoll" event method
2026/01/02 01:19:16 [notice] 1#1: nginx/1.29.4
2026/01/02 01:19:16 [notice] 1#1: built by gcc 14.2.0 (Debian 14.2.0-19)
2026/01/02 01:19:16 [notice] 1#1: OS: Linux 6.6.87.2-microsoft-standard-WSL2
2026/01/02 01:19:16 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2026/01/02 01:19:16 [notice] 1#1: start worker processes
2026/01/02 01:19:16 [notice] 1#1: start worker process 29
2026/01/02 01:19:16 [notice] 1#1: start worker process 30
2026/01/02 01:19:16 [notice] 1#1: start worker process 31
2026/01/02 01:19:16 [notice] 1#1: start worker process 32
2026/01/02 01:19:16 [notice] 1#1: start worker process 33
2026/01/02 01:19:16 [notice] 1#1: start worker process 34
2026/01/02 01:19:16 [notice] 1#1: start worker process 35
2026/01/02 01:19:16 [notice] 1#1: start worker process 36
```

#### `kubectl exec -it <pod-name> -- /bin/bash`
**Description:** Opens an interactive shell inside a running container in the specified pod. This allows you to inspect the container environment, issue commands, and troubleshoot issues interactively.  
**Example:**
```shell
kubectl exec -it nginx-66686b6766-pspc8 -- /bin/bash
```
**Output:** Opens a shell prompt inside the container, for example:
```shell
root@nginx-66686b6766-pspc8:/#
```
Issue the required command, for example:
```shell
root@nginx-66686b6766-pspc8:/# ls
bin  boot  dev  docker-entrypoint.d  docker-entrypoint.sh  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@nginx-66686b6766-pspc8:/# exit
exit
```

#### `kubectl debug <pod-name> [flags]`

**Description:**  
Used to troubleshoot Kubernetes resources by attaching a temporary debug container or by creating a copy of an existing pod. This command enables interactive debugging without modifying the original container image.
**Example:**
```shell
kubectl debug nginx-66686b6766-pspc8 -it --image=busybox
```
**Output:**
```shell
--profile=legacy is deprecated and will be removed in the future. It is recommended to explicitly specify a profile, for example "--profile=general".
Defaulting debug container name to debugger-lp6wp.
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
/ # ls
bin    dev    etc    home   lib    lib64  proc   root   sys    tmp    usr    var
```
**Note:**
Use `kubectl debug --help` to review all options available in your Kubernetes version.


## References

- [What is Kubernetes](https://kubernetes.io/docs/concepts/overview/)
- [kubectl Command Reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands/)
- [Kubernetes on cloud providers - Azure](https://github.com/kubernetes-sigs/cloud-provider-azure)
