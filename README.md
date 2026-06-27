# Failover Architecture Patterns

[![AWS](https://img.shields.io/badge/AWS-Failover-FF9900?logo=amazon-aws)](https://aws.amazon.com/)
[![Azure](https://img.shields.io/badge/Azure-Failover-0078D4?logo=microsoft-azure)](https://azure.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Production failover architecture patterns: active-active, active-passive, BGP failover, DNS failover, network path failover, and automated recovery playbooks. Covers AWS, Azure, and hybrid scenarios.

---

## Failover Pattern Comparison

```
PATTERN 1: Active-Passive (Cold Standby)
  Primary → DR (on failure, manual promotion)
  RTO: 1-4 hours  RPO: minutes  Cost: Low (DR idle)
  Use: Low-criticality apps, budget-constrained

PATTERN 2: Active-Passive (Warm Standby)
  Primary → DR (always running at reduced capacity, auto-scales on failover)
  RTO: 15-60 min  RPO: < 15 min  Cost: Medium
  Use: Business-critical, SLA > 99.9%

PATTERN 3: Active-Active (Multi-Region)
  Both regions serve traffic simultaneously
  RTO: < 30 sec  RPO: near-zero  Cost: 2x
  Use: Mission-critical, SLA 99.99%+

PATTERN 4: BGP Network Failover
  Primary path (DX) → Backup path (VPN) via BGP failover
  RTO: < 30 sec  RPO: 0  Cost: Both links active
  Use: Network connectivity resilience
```

---

## Pattern 1 — DNS Failover with Route 53

```
┌──────────────────────────────────────────────────────────────┐
│                   Route 53 Health Checks                      │
│                                                               │
│  api.company.com → PRIMARY (us-east-1 ALB)                   │
│                    Health check: HTTPS /health every 10s      │
│                    Failure threshold: 3 consecutive failures  │
│                                                               │
│  If PRIMARY unhealthy → Route 53 automatically routes to:    │
│  api.company.com → SECONDARY (us-west-2 ALB)                 │
│                                                               │
│  TTL: 60 seconds (DNS propagation delay)                      │
│  Total failover time: 30s (health check) + 60s (TTL) = ~90s  │
└──────────────────────────────────────────────────────────────┘
```

```hcl
# Terraform — Route 53 Failover Routing
resource "aws_route53_health_check" "primary" {
  fqdn              = aws_lb.primary.dns_name
  port              = 443
  type              = "HTTPS"
  resource_path     = "/health"
  failure_threshold = 3
  request_interval  = 10
  measure_latency   = true
  tags = { Name = "primary-health-check" }
}

resource "aws_route53_record" "primary" {
  zone_id        = var.hosted_zone_id
  name           = "api.company.com"
  type           = "A"
  set_identifier = "primary"
  failover_routing_policy { type = "PRIMARY" }
  health_check_id = aws_route53_health_check.primary.id
  alias {
    name                   = aws_lb.primary.dns_name
    zone_id                = aws_lb.primary.zone_id
    evaluate_target_health = true
  }
}

resource "aws_route53_record" "secondary" {
  zone_id        = var.hosted_zone_id
  name           = "api.company.com"
  type           = "A"
  set_identifier = "secondary"
  failover_routing_policy { type = "SECONDARY" }
  # No health check needed on secondary (always receives if primary fails)
  alias {
    name                   = aws_lb.secondary.dns_name
    zone_id                = aws_lb.secondary.zone_id
    evaluate_target_health = true
  }
}
```

---

## Pattern 2 — BGP Network Path Failover

```
Network failover via BGP — Dual-path Direct Connect + VPN backup

PRIMARY PATH (Direct Connect — preferred)
  On-prem → DX (1Gbps) → AWS
  BGP LOCAL_PREF: 200 on DX routes
  Latency: ~5ms

BACKUP PATH (Site-to-Site VPN — automatic failover)
  On-prem → VPN (1.25Gbps) → AWS
  BGP LOCAL_PREF: 100 on VPN routes
  Latency: ~30ms

FAILOVER MECHANISM:
  DX BGP session drops →
  VPN BGP advertises same prefixes with LOCAL_PREF 100 →
  AWS TGW route table flips to VPN path →
  Traffic resumes via VPN in < 30 seconds

RETURN PATH:
  AWS to on-prem: DX route has shorter AS_PATH (preferred)
  VPN has AS_PATH prepend (65001 65001 65001 → less preferred)
```

```bash
# BGP config for BFD on Direct Connect (fast failure detection)
router bgp 65001
 neighbor 169.254.0.1 remote-as 64512     ! AWS ASN
 neighbor 169.254.0.1 fall-over bfd       ! BFD for sub-second detection
 neighbor 169.254.0.1 route-map RM-DX-IN in
 !
 ! DX route map — HIGH LOCAL_PREF (preferred)
route-map RM-DX-IN permit 10
 set local-preference 200
 set community 65001:200 additive

 ! VPN neighbor — LOW LOCAL_PREF (backup)
 neighbor 169.254.100.1 remote-as 64512   ! VPN tunnel BGP
 neighbor 169.254.100.1 route-map RM-VPN-IN in
route-map RM-VPN-IN permit 10
 set local-preference 100
 set community 65001:100 additive
```

---

## Pattern 3 — Azure Traffic Manager Failover

```
Azure Traffic Manager — DNS-based global load balancing

Profile: tm-company.trafficmanager.net
Routing method: Priority (failover)

Endpoint 1 (Priority 1 — Primary)
  Type: Azure endpoint → App Service (East US)
  Health check: HTTPS /health
  
Endpoint 2 (Priority 2 — Backup)
  Type: Azure endpoint → App Service (West US)
  Health check: HTTPS /health

Failover time: TTL (60s) + health probe interval (30s) = ~90s
```

```hcl
resource "azurerm_traffic_manager_profile" "this" {
  name                = "tm-company-prod"
  resource_group_name = var.resource_group
  traffic_routing_method = "Priority"

  dns_config {
    relative_name = "company-prod"
    ttl           = 60
  }

  monitor_config {
    protocol     = "HTTPS"
    port         = 443
    path         = "/health"
    interval_in_seconds          = 30
    timeout_in_seconds           = 10
    tolerated_number_of_failures = 3
  }
}

resource "azurerm_traffic_manager_azure_endpoint" "primary" {
  name               = "endpoint-eastus"
  profile_id         = azurerm_traffic_manager_profile.this.id
  target_resource_id = azurerm_app_service.primary.id
  priority           = 1
}

resource "azurerm_traffic_manager_azure_endpoint" "secondary" {
  name               = "endpoint-westus"
  profile_id         = azurerm_traffic_manager_profile.this.id
  target_resource_id = azurerm_app_service.secondary.id
  priority           = 2
}
```

---

## Automated Failover Runbook

```bash
#!/usr/bin/env bash
# Automated failover script — run when primary health check fails
set -euo pipefail

PRIMARY_REGION="us-east-1"
DR_REGION="us-west-2"
HOSTED_ZONE_ID="Z1234567890"
SNS_TOPIC="arn:aws:sns:us-east-1:123456789:failover-alerts"

echo "=== FAILOVER INITIATED: $(date -u) ==="

# Step 1: Verify primary is actually down (not false alarm)
HEALTH=$(curl -s -o /dev/null -w "%{http_code}" \
  --max-time 10 https://api.company.com/health || echo "000")
if [[ "$HEALTH" == "200" ]]; then
  echo "Primary appears healthy ($HEALTH). Aborting failover."
  exit 0
fi
echo "Primary unhealthy ($HEALTH). Proceeding with failover."

# Step 2: Promote DR database if needed
if [[ "${PROMOTE_DB:-false}" == "true" ]]; then
  aws rds promote-read-replica-db-cluster \
    --db-cluster-identifier company-dr \
    --region $DR_REGION
  echo "RDS promotion started. Polling..."
  until [[ $(aws rds describe-db-clusters \
    --db-cluster-identifier company-dr \
    --region $DR_REGION \
    --query 'DBClusters[0].Status' --output text) == "available" ]]; do
    sleep 15; echo "  Waiting for RDS promotion..."
  done
  echo "RDS promoted to writer"
fi

# Step 3: Scale DR ECS services
aws ecs update-service \
  --cluster company-dr \
  --service company-api \
  --desired-count 10 \
  --region $DR_REGION

# Step 4: Notify team
aws sns publish \
  --topic-arn $SNS_TOPIC \
  --message "FAILOVER COMPLETE: Traffic moved to $DR_REGION at $(date -u)" \
  --subject "Failover Activated"

echo "=== FAILOVER COMPLETE ==="
```

## License

MIT License
