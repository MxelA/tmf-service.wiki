## 🛠 Test Setup (JMeter)

- **Number of threads (virtual users)**: 100  
- **Ramp-up period**: 1 second (all users start almost simultaneously)  
- **Loop count**: 1 (each thread sends 1 request per endpoint)  
- **Database size**: 1,120,164 records  

**Total requests per endpoint**: 100 threads × 1 loop = 100 requests  
**Total requests across all endpoints**: 2000 (as shown in the CSV TOTAL row)  

**Note:** This setup simulates a high-parallel load with a very short ramp-up. Endpoints returning full datasets, especially `ListService`, are expected to be the performance bottleneck due to the large database.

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
   - Each endpoint was tested with **200 samples**, consistent with the JMeter configuration.  
   - Standard deviation is higher for `ListService` (3223 ms), reflecting high variability due to large payloads and database size.

2. **Response time**  
   - Fastest endpoints: `GetServiceGraphLookupDepth` (64 ms) and `GetService` (66 ms).  
   - Slowest endpoint: `ListService` (9102 ms average), the primary performance bottleneck because it retrieves over 1 million records.  
   - Other endpoints range between 22–82 ms on average.

3. **Throughput**  
   - Highest throughput: CRUD and filtered search endpoints (~10–11 req/sec).  
   - Lowest throughput: `ListService` (9.21 req/sec), limited by large dataset and processing time.

4. **Data transfer**  
   - `ListService` has the largest payload (9122 bytes per request).  
   - Filtered searches (~863–1927 bytes) are much more efficient.  
   - `DeleteService` has minimal data transfer (83 bytes).

5. **Errors**  
   - `Error % = 0.000%` → all requests were successful.

---

## 📌 Conclusions

- **Bottleneck**: `ListService` → extremely high response time and low throughput due to retrieving over 1,120,164 records.  
- **Filtered searches are efficient** → optimized queries handle large datasets well.  
- **CRUD operations are stable**.  
- **High-parallel load**: 100 threads with 1-second ramp-up shows API behavior under substantial concurrent traffic.  
- **Recommendation** → implement pagination, limit returned fields, and consider testing with even higher thread counts to evaluate performance under heavier loads.
