# Redis (Caching Layer)

Single-instance Redis for now (fine for a `products` list cache-aside
pattern — see `app/backend/src/cache.js`). For production HA, swap this
Deployment for either:
- **ElastiCache for Redis** (managed, AWS-native — add an `elasticache`
  module alongside `terraform/modules/rds/`), or
- **Redis Sentinel/Cluster** via the Bitnami Helm chart, if self-hosting.

Backend connects via `REDIS_HOST`/`REDIS_PORT` env vars (see
`helm/backend/templates/configmap.yaml` — add these two keys there too).
Cache TTL is 60s on the products list; invalidated on every new order.
