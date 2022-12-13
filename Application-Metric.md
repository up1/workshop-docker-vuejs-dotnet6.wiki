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

## Step 2 :: Start [prometheus](https://prometheus.io/) (metric server)
```
$docker container run -p 9090:9090 --link demo-metric:demo-metric -v $(pwd)/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
```

Open url=http://localhost:9090/ in browser

