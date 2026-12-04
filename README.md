# API Sentinel

.NET Worker Service concept for monitoring HTTPS endpoint availability and response latency.

## Planned demo capabilities
- Periodic endpoint health checks using BackgroundService
- Configurable URLs and polling intervals
- HTTP status, availability, latency and error history
- HttpClientFactory with request timeouts
- EF Core persistence and indexed probe history
- Future dashboard and alert integrations

## Local setup
Install .NET 10 SDK and SQL Server LocalDB. Restore packages, configure only endpoints you own or are authorized to monitor, then run the worker project.

Portfolio demonstration only. Before production, add versioned migrations, retention cleanup, secure configuration, retry/backoff, distributed scheduling, alerting and automated tests.
