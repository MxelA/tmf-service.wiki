## 🛠 Test Setup (JMeter)

- **Number of threads (virtual users)**: 100  
- **Ramp-up period**: 1 second (all users start almost simultaneously)  
- **Loop count**: 2 (each thread sends 2 requests per endpoint)  
- **Database size**: 1,120,164 records  

**Total requests per endpoint**: 100 threads × 2 loops = 200 requests  
**Total requests across all endpoints**: 2000 (as shown in the CSV TOTAL row)  

**Note:** This setup simulates a high-parallel load with a very short ramp-up. Endpoints returning full datasets, especially `ListService`, are expected to be the main performance bottleneck due to the large database.

---

## 📊 Data Overview

| Label                                               | # Samples | Average (ms) | Min (ms) | Max (ms) | Std. Dev. | Error % | Throughput (req/sec) | Received KB/sec | Sent KB/sec | Avg. Bytes |
|:----------------------------------------------------|-----------:|-------------:|---------:|---------:|-----------:|:--------|-------------------:|----------------:|------------:|-----------:|
| GetService                                          | 200       | 66           | 1       | 322      | 79.04      | 0.000%  | 15.03             | 8.78           | 2.70        | 5
