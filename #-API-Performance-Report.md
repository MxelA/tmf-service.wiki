
## 📊 Table Overview

| Label                                               |   # Samples |   Average |   Min |   Max |   Std. Dev. | Error %   |   Throughput |   Received KB/sec |   Sent KB/sec |   Avg. Bytes |
|:----------------------------------------------------|------------:|----------:|------:|------:|------------:|:----------|-------------:|------------------:|--------------:|-------------:|
| GetService                                          |           1 |         5 |     5 |     5 |        0    | 0.000%    |    200       |            116.8  |         35.94 |        598   |
| GetServiceGraphLookupDepth                          |           1 |         2 |     2 |     2 |        0    | 0.000%    |    500       |            942.87 |         99.12 |       1931   |
| ListService                                         |           1 |       403 |   403 |   403 |        0    | 0.000%    |      2.48139 |             22.1  |          0.4  |       9122   |
| ListServiceSearchByName                             |           1 |         2 |     2 |     2 |        0    | 0.000%    |    500       |            940.92 |         93.26 |       1927   |
| ListServiceSearchByNameAndSelectFields              |           1 |         3 |     3 |     3 |        0    | 0.000%    |    333.333   |            280.92 |         77.15 |        863   |
| ListServiceSearchByNameSelectFieldsGraphLookupDepth |           1 |         3 |     3 |     3 |        0    | 0.000%    |    333.333   |            280.92 |         85.29 |        863   |
| CreateService                                       |           1 |        17 |    17 |    17 |        0    | 0.000%    |     58.8235  |             78.35 |        103.23 |       1364   |
| UpdateServiceJsonMerge                              |           1 |         3 |     3 |     3 |        0    | 0.000%    |    333.333   |            463.22 |        200.85 |       1423   |

---

## 🔍 Data Analysis

1. **Number of tests and samples**
   - Each API endpoint was tested with **a single sample** (`# Samples = 1`).
   - No meaningful statistical variation (`Std. Dev. = 0`).

2. **Response time**
   - Fastest endpoints: `GetServiceGraphLookupDepth`, `ListServiceSearchByName` (2 ms).
   - Slowest endpoint: `ListService` (403 ms).
   - Others range between 3–17 ms.

3. **Throughput**
   - Highest throughput: 500 req/sec (`GetServiceGraphLookupDepth`, `ListServiceSearchByName`).
   - Lowest throughput: 2.48 req/sec (`ListService`).

4. **Data transfer**
   - `ListService` returns the largest payloads (9122 bytes per request).
   - Filtered searches return smaller payloads (~863 bytes).
   - `CreateService` is balanced (1364 bytes, 58 req/sec).

5. **Errors**
   - `Error % = 0.000%` → no errors were reported.

---

## 📌 Conclusions

- **`ListService` is the bottleneck** → slow response time, low throughput, very large payloads.  
- **Optimization is needed** → implement pagination, database indexing, limit returned fields.  
- **Filtered searches are efficient** → backend makes good use of query optimizations.  
- **Stability** → 0% errors, API is stable under this test.  
- **Next step** → run tests with a larger number of samples (1000+ requests) to evaluate performance under load.  

---

## 📈 Graphical Representation (optional)

You can include performance charts here, e.g.:

### Average Response Time
![Average Response Time](average_response_time.png)

### Throughput
![Throughput](throughput.png)

### Average Response Size
![Average Response Size](avg_bytes.png)
