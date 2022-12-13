# Workshop with Application metric
* .Net 6
* Libraries
  * [prometheus-net](https://github.com/prometheus-net/prometheus-net)
  * [prometheus-net.AspNetCore](https://www.nuget.org/packages/prometheus-net.AspNetCore)
* Softwares
  * [Prometheus](https://prometheus.io/)
  * [Grafana](https://grafana.com/)

## Step 1 :: Setup project
* Add [prometheus-net](https://github.com/prometheus-net/prometheus-net) to project

Edit file `Program.cs`
```
using Prometheus;


app.UseHttpMetrics();
app.UseMetricServer();

```

Build and Run project
* https://localhost:7174/metrics

Step server !!

## Step 2 :: Start [prometheus](https://prometheus.io/) (metric server)
```
$docker-compose build

$docker-compose up -d

$docker-compose ps
NAME                      COMMAND                  SERVICE             STATUS              PORTS
demo-api-prometheus-1     "/bin/prometheus --c…"   prometheus          running             0.0.0.0:9090->9090/tcp
demo-api-user_service-1   "dotnet user_service…"   user_service        running             0.0.0.0:88
```

* Open url=http://localhost:9090/ in browser

### Call api and metric
* http://localhost:8888/metrics
* http://localhost:8888/v1/users
* http://localhost:8888/v1/users/1

