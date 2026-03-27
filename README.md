# LLM Load Balancer

Distribute LLM requests across providers and models — failover, rate limit dodging, cost optimization, latency routing.

## Overview

### Why
- Single provider = single point of failure
- Rate limits hit = requests dropped
- Price changes = cost spikes
- Outages happen = downtime

### Architecture
```
[Your App] → [LLM Load Balancer] → [Provider Pool]
                                      ├─ Anthropic (Claude)
                                      ├─ OpenAI (GPT)
                                      ├─ Google (Gemini)
                                      └─ Self-hosted (Llama)
```

### Routing Strategies
| Strategy | Logic |
|----------|-------|
| Cost-first | Cheapest provider that meets quality |
| Latency-first | Fastest response time |
| Quality-first | Best model regardless of cost |
| Round-robin | Distribute evenly |
| Failover | Primary → secondary → tertiary |
| Rate-aware | Route away from providers near rate limits |

### Features
- Automatic failover on 429/500/timeout
- Per-provider rate limit tracking
- Request queuing during rate limit windows
- Cost tracking per provider per hour
- Unified API (swap providers without code changes)

## Topics

`load-balancer` `llm` `api` `multi-provider` `failover` `rate-limiting` `enterprise`

## License

MIT

## Author

Built by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits)
