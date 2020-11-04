## Datadog

Installing datadog 
```
DD_AGENT_MAJOR_VERSION=7 DD_API_KEY=2b7db1ecb3381e943a4ce4b92ab78b6c DD_SITE="datadoghq.com" bash -c "$(curl -L https://s3.amazonaws.com/dd-agent/scripts/install_mac_os.sh)"

OR thru docker 

DOCKER_CONTENT_TRUST=1 docker run -d --name dd-agent -v /var/run/docker.sock:/var/run/docker.sock:ro -v /proc/:/host/proc/:ro -v /sys/fs/cgroup/:/host/sys/fs/cgroup:ro -e DD_API_KEY=2b7db1ecb3381e943a4ce4b92ab78b6c -e DD_SITE="datadoghq.com" datadog/agent:7

```

