## 🛠 Test Setup (JMeter)

- **Number of threads (virtual users)**: 10  
- **Ramp-up period**: 1 second (all users start almost simultaneously)  
- **Loop count**: 1 (each thread sends 1 request per endpoint)  
- **Database size**: 1,120,164 records  

**Total requests per endpoint**: 10 threads × 1 loop = 10 requests  
**Total requests across all endpoints**: 100 (as shown in the CSV TOTAL row)  

**Note:** This setup simulates a small-scale, high-parallel load with a very short ramp-up. The large number of database records has a direct impact on the performance of endpoints that return full datasets, especially `ListService`.

---

## 📊 Data Overview

| Label                                               | # Samples | Average (ms) | Min (ms) | Max (ms) | Std. Dev. | Error % | Throughput (req/sec) | Received KB/sec | Sent KB/sec | Avg. Bytes |
|:----------------------------------------------------|-----------:|-------------:|---------:|---------:|-----------:|:--------|-------------------:|----------------:|------------:|-----------:|
| GetService                                          | 10        | 2            | 1       | 5        | 1.28       | 0.000%  | 11.09             | 6.47           | 1.99        | 598        |
| GetServiceGraphLookupDepth                          | 10        | 2            | 1       | 3        | 0.70       | 0.000%  | 11.10             | 20.93          | 2.20        | 1931       |
| ListService                                         | 10        | 297          | 270     | 341      | 21.35      | 0.000%  | 8.40              | 74.80          | 1.35        | 9122       |
| ListServiceSearchByName                             | 10        | 3            | 2       | 4        | 0.54       | 0.000%  | 10.87             | 20.45          | 2.03        | 1927       |
| ListServiceSearchByNameAndSelectFields              | 10        | 2            | 2       | 3        | 0.50       | 0.000%  | 10.88             | 9.17           | 2.52        | 863        |
| ListServiceSearchByNameSelectFieldsGraphLookupDepth | 10        | 2            | 2       | 4        | 0.78       | 0.000%  | 10.89             | 9.18           | 2.79        | 863        |
| CreateService                                       | 10        | 2            | 2       | 4        | 0.67       | 0.000%  | 10.89             | 14.51          | 19.12       | 1364       |
| UpdateServiceJsonMerge                              | 10        | 3            | 2       | 4        | 0.63       | 0.000%  | 10.92             | 15.17          | 6.58        | 1423       |
| UpdateServiceMergePatch                              | 10        | 2            | 2       | 3        | 0.49       | 0.000%  | 10.94             | 15.05          | 4.93        | 1409       |
| DeleteService                                       | 10        | 1            | 1       | 3        | 0.54       | 0.000%  | 10.95             | 0.89           | 19.64       | 83         |
| **TOTAL**                                           | 100       | 31           | 1       | 341      | 88.64      | 0.000%  | 82.44             | 157.66         | 47.93       | 1958.3     |

---

## 🔍 Data Analysis

1. **Number of tests and samples**  
   - Each endpoint was tested with **10 samples**, consistent with the JMeter configuration.  
   - Standard deviation is low for most endpoints, except `ListService` (21.35 ms), reflecting the effect of the large dataset.

2. **Response time**  
   - Fastest endpoint: `DeleteService` (1 ms average).  
   - Slowest endpoint: `ListService` (297 ms average), a clear bottleneck due to retrieving data from over 1 million records.  
   - Other endpoints are very fast (2–3 ms).

3. **Throughput**  
   - Highest throughput: filtered and CRUD endpoints (~10–11 req/sec).  
   - Lowest throughput: `ListService` (8.4 req/sec), limited by payload and database size.

4. **Data transfer**  
   - `ListService` has the largest payload (9122 bytes per request).  
   - Filtered searches (~863–1927 bytes) are much more efficient.  
   - `DeleteService` has minimal data transfer (83 bytes).

5. **Errors**  
   - `Error % = 0.000%` → all requests were successful.

---

## 📌 Conclusions

- **Bottleneck**: `ListService` → high response time and low throughput due to retrieving over 1,120,164 records.  
- **Filtered searches are efficient** → optimized queries perform well with large datasets.  
- **CRUD operations are stable**.  
- **High-parallel small-scale load**: 10 threads with 1-second ramp-up shows API handles light traffic without errors.  
- **Recommendation** → implement pagination or limit returned fields for large datasets and test with larger thread counts to evaluate performance under heavier loads.
