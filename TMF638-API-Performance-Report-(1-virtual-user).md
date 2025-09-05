## 🛠 Test Setup (JMeter)

- **Number of threads (virtual users)**: 1  
- **Ramp-up period**: 1 second  
- **Loop count**: 1 (each thread sends 1 request per endpoint)  
- **Database size**: 1,120,164 records  

**Total requests per endpoint**: 1 × 1 = 1 request  
**Total requests across all endpoints**: 10 (as shown in the CSV TOTAL row)  

**Note:** This setup simulates a single-user request scenario, useful for measuring baseline response times without concurrency.

---

## 📊 Data Overview

| Label                                               | # Samples | Average (ms) | Min (ms) | Max (ms) | Std. Dev. | Error % | Throughput (req/sec) | Received KB/sec | Sent KB/sec | Avg. Bytes |
|:----------------------------------------------------|-----------:|-------------:|---------:|---------:|-----------:|:--------|-------------------:|----------------:|------------:|-----------:|
| GetService                                          | 1         | 5            | 5       | 5        | 0.00       | 0.000%  | 200.00            | 116.80         | 35.94       | 598        |
| GetServiceGraphLookupDepth                          | 1         | 2            | 2       | 2        | 0.00       | 0.000%  | 500.00            | 942.87         | 99.12       | 1931       |
| ListService                                         | 1         | 403          | 403     | 403      | 0.00       | 0.000%  | 2.48              | 22.10          | 0.40        | 9122       |
| ListServiceSearchByName                             | 1         | 2            | 2       | 2        | 0.00       | 0.000%  | 500.00            | 940.92         | 93.26       | 1927       |
| ListServiceSearchByNameAndSelectFields              | 1         | 3            | 3       | 3        | 0.00       | 0.000%  | 333.33            | 280.92         | 77.15       | 863        |
| ListServiceSearchByNameSelectFieldsGraphLookupDepth | 1         | 3            | 3       | 3        | 0.00       | 0.000%  | 333.33            | 280.92         | 85.29       | 863        |
| CreateService                                       | 1         | 17           | 17      | 17       | 0.00       | 0.000%  | 58.82             | 78.35          | 103.23      | 1364       |
| UpdateServiceJsonMerge                              | 1         | 3            | 3       | 3        | 0.00       | 0.000%  | 333.33            | 463.22         | 200.85      | 1423       |
| UpdateServiceMergePatch                              | 1         | 2            | 2       | 2        | 0.00       | 0.000%  | 500.00            | 687.99         | 225.10      | 1409       |
| DeleteService                                       | 1         | 3            | 3       | 3        | 0.00       | 0.000%  | 333.33            | 27.02          | 597.66      | 83         |
| **TOTAL**                                           | 10        | 44           | 2       | 403      | 119.64     | 0.000%  | 22.42             | 42.88          | 13.03       | 1958.3     |

---

## 🔍 Data Analysis

1. **Number of tests and samples**  
   - Each endpoint was tested with **1 sample**, consistent with the JMeter configuration.  
   - No variability (Std. Dev. = 0) because only one request per endpoint was executed.

2. **Response time**  
   - Fastest endpoints: `GetServiceGraphLookupDepth` and `ListServiceSearchByName` (2 ms).  
   - Slowest endpoint: `ListService` (403 ms), due to the large dataset.  
   - Other endpoints range from 2–17 ms.

3. **Throughput**  
   - Highest throughput: endpoints with small payloads (200–500 req/sec), due to very fast single-request completion.  
   - Lowest throughput: `ListService` (2.48 req/sec), limited by processing the large dataset.

4. **Data transfer**  
   - `ListService` has the largest payload (9122 bytes per request).  
   - Filtered searches (~863–1931 bytes) are much more efficient.  
   - `DeleteService` has minimal data transfer (83 bytes).

5. **Errors**  
   - `Error % = 0.000%` → all requests were successful.

---

## 📌 Conclusions

- **Bottleneck**: `ListService` → highest response time due to reading over 1 million records.  
- **Filtered searches are efficient** → optimized queries perform well even for a single-user scenario.  
- **CRUD operations are stable**.  
- **Single-user baseline**: provides a reference for minimal load performance before scaling up concurrency.  
- **Recommendation** → test with multiple threads and loop counts to evaluate real-world performance under concurrent load.
