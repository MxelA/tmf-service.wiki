## 🛠 Test Setup (JMeter)

- **Number of threads (virtual users)**: 100  
- **Ramp-up period**: 1 second (all users start almost simultaneously)  
- **Loop count**: 2 (each thread sends 2 requests per endpoint)  

**Total requests per endpoint**: 100 threads × 2 loops = 200 requests  
**Total requests across all endpoints**: 2000 (as shown in the CSV TOTAL row)  

**Note:** This setup simulates a high parallel load with a very short ramp-up, creating a spike in traffic for the API.

---

## 📊 Data Overview

| Label                                               | # Samples | Average (ms) | Min (ms) | Max (ms) | Std. Dev. | Error % | Throughput (req/sec) | Received KB/sec | Sent KB/sec | Avg. Bytes |
|:----------------------------------------------------|-----------:|-------------:|---------:|---------:|-----------:|:--------|-------------------:|----------------:|------------:|-----------:|
| GetService                                          | 200       | 66           | 1       | 322      | 79.04      | 0.000%  | 15.03             | 8.78           | 2.70        | 598        |
| GetServiceGraphLookupDepth                          | 200       | 64           | 1       | 308      | 65.42      | 0.000%  | 14.95             | 28.18          | 2.96        | 1931       |
| ListService                                         | 200       | 9102         | 2229    | 14925    | 3223.05    | 0.000%  | 9.21              | 82.02          | 1.48        | 9122       |
| ListServiceSearchByName                             | 200       | 82           | 2       | 620      | 84.58      | 0.000%  | 10.27             | 19.32          | 1.92        | 1927       |
| ListServiceSearchByNameAndSelectFields              | 200       | 58           | 2       | 291      | 66.82      | 0.000%  | 10.60             | 8.94           | 2.45        | 863        |
| ListServiceSearchByNameSelectFieldsGraphLookupDepth | 200       | 67           | 3       | 612      | 92.81      | 0.000%  | 10.76             | 9.07           | 2.75        | 863        |
| CreateService                                       | 200       | 22           | 1       | 231      | 34.42      | 0.000%  | 11.12             | 14.82          | 19.52       | 1364       |
| UpdateServiceJsonMerge                              | 200       | 35           | 3       | 238      | 48.00      | 0.000%  | 11.13             | 15.47          | 6.71        | 1423       |
| UpdateServiceMergePatch                              | 200       | 52           | 2       | 308      | 71.23      | 0.000%  | 11.17             | 15.37          | 5.03        | 1409       |
| DeleteService                                       | 200       | 38           | 1       | 321      | 56.04      | 0.000%  | 11.21             | 0.91           | 20.09       | 83         |
| **TOTAL**                                           | 2000      | 959          | 1       | 14925    | 2900.15    | 0.000%  | 91.94             | 175.82         | 53.45       | 1958.3     |

---

## 🔍 Data Analysis

1. **Number of tests and samples**  
   - Each API endpoint was tested with **200 samples**, consistent with the JMeter configuration.  
   - Standard deviation shows significant variation for endpoints with heavy payloads, especially `ListService` (3223 ms).

2. **Response time**  
   - Fastest endpoints: `GetServiceGraphLookupDepth` (64 ms) and `GetService` (66 ms).  
   - Slowest endpoint: `ListService` (9102 ms average), a clear performance bottleneck.  
   - Other endpoints range between 22–82 ms on average.

3. **Throughput**  
   - Highest throughput: CRUD operations and filtered endpoints (~10–15 req/sec).  
   - Lowest throughput: `ListService` (9.21 req/sec), due to heavy payload and processing time.

4. **Data transfer**  
   - `ListService` has the largest payload (9122 bytes per request).  
   - Filtered searches (~863–1931 bytes) are more efficient.  
   - `DeleteService` has minimal data transfer (83 bytes).

5. **Errors**  
   - `Error % = 0.000%` → no errors occurred; all requests were successful.

---

## 📌 Conclusions

- **Bottleneck**: `ListService` → extremely high response time, low throughput, very large payload.  
- **Optimization needed**: implement pagination, database indexing, and limit fields returned.  
- **Filtered searches are efficient** → backend handles optimized queries well.  
- **CRUD operations** are stable and consistent.  
- **High-parallel load**: 100 threads with 1-second ramp-up creates a spike, but API remains stable for most endpoints.  
- **Recommendation** → consider testing with larger ramp-up periods or 1000+ requests per endpoint to evaluate performance under sustained heavy load.
