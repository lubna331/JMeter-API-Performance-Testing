# JMeter-API-Performance-Testing

This project demonstrates performance and load testing of two different APIs using Apache JMeter.  
The goal was to evaluate API reliability, response time, throughput, and error rate under varying user loads.

---

## Tools & Technologies

- Apache JMeter 5.6.3  
- REST APIs (2 different endpoints tested)

---

## Project Structure

```
practice/
│── performanceTesting.jmx   # JMeter Test Plan
│── html-report/             # Generated HTML Dashboard Report
│     └── index.html
```

---

## Key Observations

**API 1**  
- Average Response Time: 454.25 ms  
- Throughput: 0.47 transactions/s  
- Error %: 0%  

**API 2**  
- Average Response Time: 2081.75 ms  
- Throughput: 0.45 transactions/s  
- Error %: 0%  

---

## Analysis & Findings
- API 1 showed stable performance with good response time (~454 ms) and no errors.
- API 2 had much slower responses (~2081 ms), which indicates a possible bottleneck in backend processing.
- Both APIs handled the load without errors, but API 2 needs optimization to reduce response time.

## Learnings

- Designed and executed API performance test plans.  
- Collected and analyzed key metrics (response time, throughput, error percentage).  
- Compared performance of two APIs under concurrent load.  
- Identified potential performance bottlenecks.  

---

## Screenshots
![Alt text](/html%20report/testingReport.png)
