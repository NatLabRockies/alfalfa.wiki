The Alfalfa stack can optionally be run with a historian.  With the historian enabled, the stack is deployed with two extra images: grafana and influxdb.  InfluxDB is the time series data store and Grafana provides a configurable front end for visualizing historical data.

## Deploy with Historian
1. Set the `HISTORIAN_ENABLE` environment variable to `true` in the worker containers. 
1. To deploy with docker-compose: `export HISTORIAN_ENABLE=true && docker-compose -f docker-compose.yml -f docker-compose-historian.yml up --build -d`
1. TODO document Kubernetes deployment
## View Dashboard
1. Navigate to http://mydomain:3000 to view a grafana dashboard. Note that timespans for history data will be based on the time during which the simulation was run (simulation time), not real world time.
1. Only a simple dashboard is supported for now