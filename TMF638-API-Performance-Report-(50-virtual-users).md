## 🛠 Test Setup (JMeter)

- **Number of threads (virtual users)**: 50  
- **Ramp-up period**: 1 second (all users start almost simultaneously)  
- **Loop count**: 1 (each thread sends 1 request per endpoint)  
- **Database size**: 1,120,164 records  

**Total requests per endpoint**: 50 threads × 1 loop = 50 requests  
**Total requests across all endpoints**: 500 (as shown in the CSV TOTAL row)  

**Note:** This setup simulates a medium-scale, high-parallel load with a very short ramp-up. The large dataset affects endpoints that return full datasets, especially `ListService`.

---

## 📊 Data Overview

| Label                                               | # Samples | Average (ms) | Min (ms) | Max (ms) | Std. Dev. | Error % | Throughput (req/sec) | Received KB/sec | Sent KB/sec | Avg. Bytes |
|:----------------------------------------------------|-----------:|-------------:|---------:|---------:|-----------:|:--------|-------------------:|----------------:|------------:|-----------:|
| GetService                                          | 50        | 8            | 1       | 193      | 26.75      | 0.000%  | 49.31             | 28.80          | 8.86        | 598        |
| GetServiceGraphLookupDepth                          | 50        | 9            | 1       | 75       | 14.95      | 0.000%  | 47.62             | 89.80          | 9.44        | 1931       |
| ListService                                         | 50        | 2219         | 571     | 3254     | 575.44     | 0.000%  | 14.15             | 126.07         | 2.28        | 9122       |
| ListServiceSearchByName                             | 50        | 17           | 2       | 116      | 23.86      | 0.000%  | 17.22             | 32.41          | 3.21        | 1927       |
| ListServiceSearchByNameAndSelectFields              | 50        | 6            | 1       | 74       | 11.59      | 0.000%  | 17.27             | 14.55          | 4.00        | 863        |
| ListServiceSearchByNameSelectFieldsGraphLookupDepth | 50        | 8            | 2       | 53       | 9.04       | 0.000%  | 17.27             | 14.55          | 4.42        | 863        |
| CreateService                                       | 50        | 4            | 1       | 22       | 3.94       | 0.000%  | 17.42             | 23.20          | 30.56       | 1364       |
| UpdateServiceJsonMerge                              | 50        | 6            | 2       | 49       | 8.39       | 0.000%  | 17.43             | 24.22          | 10.50       | 1423       |
| UpdateServiceMergePatch                              | 50        | 3            | 1       | 15       | 3.36       | 0.000%  | 17.45             | 24.01          | 7.86        | 1409       |
| DeleteService                                       | 50        | 4            | 1       | 28       | 4.85       | 0.000%  | 17.46             | 1.42           | 31.30       | 83         |
| **TOTAL**                                           | 500       | 228          | 1       | 3254     | 688.25     | 0.000%  | 140.81            | 269.28         | 81.86       | 1958.3     |

---

## 🔍 Data Analysis

1. **Number of tests and samples**  
   - Each endpoint was tested with **50 samples**, consistent with the JMeter configuration.  
   - Standard deviation is higher for `ListService` (575.44 ms), showing variability due to large payloads and database size.

2. **Response time**  
   - Fastest endpoints: `CreateService` (4 ms) and `UpdateServiceMergePatch` (3 ms).  
   - Slowest endpoint: `ListService` (2219 ms average), a clear bottleneck caused by returning full data from over 1 million records.  
   - Other endpoints range between 6–17 ms on average.

3. **Throughput**  
   - Highest throughput: CRUD and filtered search endpoints (~17–49 req/sec).  
   - Lowest throughput: `ListService` (14.15 req/sec), limited by data size and processing time.

4. **Data transfer**  
   - `ListService` has the largest payload (9122 bytes per request).  
   - Filtered searches (~863–1927 bytes) are much more efficient.  
   - `DeleteService` has minimal data transfer (83 bytes).

5. **Errors**  
   - `Error % = 0.000%` → all requests were successful.

---

## 📌 Conclusions

- **Bottleneck**: `ListService` → high response time and lower throughput due to retrieving over 1,120,164 records.  
- **Filtered searches are efficient** → optimized queries perform well with large datasets.  
- **CRUD operations are stable**.  
- **Medium-parallel load**: 50 threads with 1-second ramp-up shows how the API handles moderate simultaneous traffic.  
- **Recommendation** → implement pagination, limit returned fields, and consider larger thread tests to evaluate performance under higher loads.
