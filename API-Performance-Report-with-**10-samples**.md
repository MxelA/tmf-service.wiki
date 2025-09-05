# API Performance Report

This report presents the results of JMeter testing for the service API based on the provided CSV file.

---

## 📊 Data Overview

| Label                                               | # Samples | Average (ms) | Min (ms) | Max (ms) | Std. Dev. | Error % | Throughput (req/sec) | Received KB/sec | Sent KB/sec | Avg. Bytes |
|:----------------------------------------------------|-----------:|-------------:|---------:|---------:|-----------:|:--------|-------------------:|----------------:|------------:|-----------:|
| GetService                                          | 10        | 2            | 1        | 5        | 1.28       | 0.000%  | 11.09             | 6.47           | 1.99        | 598        |
| GetServiceGraphLookupDepth                          | 10        | 2            | 1        | 3        | 0.70       | 0.000%  | 11.10             | 20.93          | 2.20        | 1931       |
| ListService                                         | 10        | 297          | 270      | 341      | 21.35      | 0.000%  | 8.40              | 74.80          | 1.35        | 9122       |
| ListServiceSearchByName                             | 10        | 3            | 2        | 4        | 0.54       | 0.000%  | 10.87             | 20.45          | 2.03        | 1927       |
| ListServiceSearchByNameAndSelectFields              | 10        | 2            | 2        | 3        | 0.50       | 0.000%  | 10.88             | 9.17           | 2.52        | 863        |
| ListServiceSearchByNameSelectFieldsGraphLookupDepth | 10        | 2            | 2        | 4        | 0.78       | 0.000%  | 10.89             | 9.18           | 2.79        | 863        |
| CreateService                                       | 10        | 2            | 2        | 4        | 0.67       | 0.000%  | 10.89             | 14.51          | 19.12       | 1364       |
| UpdateServiceJsonMerge                              | 10        | 3            | 2        | 4        | 0.63       | 0.000%  | 10.92             | 15.17          | 6.58        | 1423       |
| UpdateServiceMergePatch                              | 10        | 2            | 2        | 3        | 0.49       | 0.000%  | 10.94             | 15.05          | 4.93        | 1409       |
| DeleteService                                       | 10        | 1            | 1        | 3        | 0.54       | 0.000%  | 10.95             | 0.89           | 19.64       | 83         |
| **TOTAL**                                           | 100       | 31           | 1        | 341      | 88.64      | 0.000%  | 82.44             | 157.66         | 47.93       | 1958.3     |

---

## 🔍 Data Analysis

1. **Number of tests and samples**  
   - Each API endpoint was tested with **10 samples**, except TOTAL which summarizes all.  
   - Standard deviation is low for most endpoints, except `ListService` (21.35 ms), indicating higher variability.

2. **Response time**  
   - Fastest endpoint: `DeleteService` (1 ms average).  
   - Slowest endpoint: `ListService` (297 ms average).  
   - Other endpoints: 2–3 ms, very fast.

3. **Throughput**  
   - Highest throughput: filtered endpoints like `UpdateServiceMergePatch` (~10.9 req/sec).  
   - Lowest throughput: `ListService` (8.4 req/sec).

4. **Data transfer**  
   - `ListService` returns the largest payload (9122 bytes).  
   - Filtered searches (~863–1931 bytes) and CRUD operations are smaller.  
   - `DeleteService` has minimal data transfer (83 bytes).

5. **Errors**  
   - `Error % = 0.000%` → all tests passed without errors.

---

## 📌 Conclusions

- **Bottleneck**: `ListService` → high response time, low throughput, large payload.  
- **Optimization needed**: implement pagination, database indexing, and limit returned fields.  
- **Filtered searches are efficient** → backend handles optimized queries well.  
- **Stability** → 0% errors, API is stable under current load.  
- **Recommendation** → run tests with a larger number of samples (>1000) to evaluate performance under higher load.

