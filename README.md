# Spring Boot 3.5 → 4.0 Migration: Payment Orchestration Platform

This repository contains a real-world style Payment Orchestration Platform 
that demonstrates how to migrate from **Spring Boot 3.5 to Spring Boot 4.0** 
with focus on:

- Resilience (native @Retryable, @CircuitBreaker, @RateLimiter)
- Concurrency Limits (@ConcurrencyLimit)
- HttpInterface client (replacement for RestTemplate/Feign)
- Observability improvements (Micrometer 2 / OTel)
- Spring Batch upgrades (for settlements)
- Faster, more stable test slices
- Cleaner configuration using Boot 4 modularity

