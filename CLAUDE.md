# Simple-OTEL
You are starting from a Next.JS template. Your goal is to create an combined application that can collect OpenTelemetry and Loki Compatiable logs as well as being able to do basic queries on these and visualizations. Think Grafana but removing the step of having to send data to Prometheus and then into Grafana because Simple-OTEL aims to be both. 

# Design decisions 
- Use a time series DB, influxDB is a good choice
- CSR the visualizations, otherwise SSR for speedy renders is preferred
- Use well-known and battle tested libraries. Do not reinvent the wheel. The OpenTelemetry libraries are an example of something you should use.