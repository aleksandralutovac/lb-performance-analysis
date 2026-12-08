# Load Balancing Algorithms: Performance Analysis

Analysis of load balancing experiments from my MSc thesis (University of Belgrade, School of Electrical Engineering, 2025): Round Robin, Least Connections and souce/destination IP hash, tested on F5 BIG-IP VE and Citrix NetScaler VPX in a virtualized VMware lab. 

## Question
How do load balancing algorithms differ in response time, throughput and fairness when backend servers respond at equal vs. unequal speeds?

## Data
The dataset was transcribed from the JMeter HTML Dashboard summary tables reported in the thesis. Per-request logs (.jtl) are not included, so the analysis works with aggregated statistics per test. 

| File | Rows | Description |
|---|---|---|
| `lb_summary_metrics.csv` | 10 | One row per test: response time statistics, throughput and network rate |
| `lb_server_distribution.csv` | 40 | Number of requests handled by each backend server in each test (10 tests × 4 servers) |
### Columns

| Column | Description |
|---|---|
| `test_id` | Test identifier (1–10), shared by both files |
| `load_balancer` | `F5` (BIG-IP VE) or `NetScaler` (Citrix NetScaler VPX) |
| `method` | Load balancing algorithm: `round_robin`, `least_connections`, `src_dst_ip_hash` |
| `port` | Target application: `8081` = all servers fast, `8082` = 2 fast + 2 slow servers |
| `scenario` | Text label of the server setup: `all_fast` or `2_fast_2_slow` |
| `samples`, `errors` | Total requests sent and failed requests |
| `mean_ms`, `median_ms`, `min_ms`, `max_ms` | Response time statistics (ms) |
| `p90_ms`, `p95_ms`, `p99_ms` | Response time percentiles (ms) |
| `throughput_tps` | Completed requests per second |
| `received_kbps`, `sent_kbps` | Data received from / sent to the servers (KB/s) |
| `server` | Backend server ID (`srv1`–`srv4`) |
| `server_speed` | `fast` (immediate response) or `slow` (5s artificial delay) |
| `responses` | Number of requests the server handled in that test |

## Experiment setup

- **Environment:** virtualized lab on VMware vSphere; clients, routers,
  load balancers and servers all run as virtual machines.
- **Load balancers:** F5 BIG-IP VE and Citrix NetScaler VPX, tested separately
  with the same backend pool.
- **Backend servers:** 4 Windows servers running IIS, each hosting two web apps:
  - port `8081`: static page, all 4 servers respond immediately
  - port `8082`: `srv2` and `srv4` respond immediately, `srv1` and `srv3`
    wait 5s before responding
- **Load generation:** Apache JMeter, Ultimate Thread Group with
  5 virtual users (10s ramp-up, 30s steady state, 10s ramp-down).
  Each user sends 4 parallel HTTP GET requests per iteration,
  so up to 20 requests are in flight at the same time.
- **Tests:** each combination of load balancer, method and port was run once
  (10 tests in total; the IP hash method was tested on port 8081 only).

## Progress
- [x] Data exploration
- [ ] Derived metrics and aggregation
- [ ] Fairness analysis (Jain's index)
- [ ] Visualization
- [ ] Rebuilding the experiment in Docker to collect raw per-request data

## First observations