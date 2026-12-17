# Cloud Storage Analyzer with Varying Factors of Latency and Throughput

A Java Spring Boot-based web application for evaluating and comparing cloud storage performance under varying workload conditions using latency and throughput analysis.

# Overview

The Cloud Storage Performance Analyzer is designed to measure and analyze the performance of cloud storage services under different operating conditions. The system performs file upload and download operations while varying file sizes, network delays, and concurrent requests.

It collects performance metrics, calculates latency and throughput, stores experimental results in MySQL, and presents the collected data through graphical dashboards.

The initial implementation focuses on Amazon S3, with the possibility of extending the framework to Google Cloud Storage and Azure Blob Storage.

# Objectives

- Measure cloud storage upload and download latency.
- Calculate upload and download throughput.
- Evaluate performance using different file sizes.
- Analyze the impact of network delays.
- Evaluate concurrent storage requests.
- Store experimental configurations and results in MySQL.
- Visualize performance metrics through interactive dashboards.
- Compare cloud storage performance across test scenarios.

# Technologies Used

Technology| Purpose
Java| Backend programming
Spring Boot| Application development
Spring REST APIs| Backend communication
MySQL| Database management
HTML| Web page structure
CSS| User interface styling
JavaScript| Frontend functionality
AWS S3| Cloud storage integration
Maven| Dependency management
Git & GitHub| Version control
Chart.js| Data visualization

# System Architecture

                  USER
                    |
                    v
             WEB APPLICATION
              HTML / CSS / JS
                    |
                    v
            SPRING BOOT BACKEND
                    |
          +---------+---------+
          |                   |
          v                   v
     TEST MANAGER       CONFIGURATION
          |               MANAGER
          v
     WORKLOAD GENERATOR
          |
     +----+----------+
     |               |
     v               v
 FILE UPLOAD     FILE DOWNLOAD
     |               |
     +-------+-------+
             |
             v
       CLOUD STORAGE
          AWS S3
             |
             v
    PERFORMANCE MONITOR
             |
       +-----+-----+
       |           |
       v           v
    LATENCY    THROUGHPUT
    ANALYZER    ANALYZER
       |           |
       +-----+-----+
             |
             v
        MYSQL DATABASE
             |
             v
      ANALYTICS ENGINE
             |
             v
     PERFORMANCE DASHBOARD

# Main Modules

1. User and Test Configuration Management

- Manage performance test requests.
- Select cloud storage providers.
- Configure file sizes and workload conditions.
- Specify the number of concurrent requests.
- Initiate performance experiments.

2. Cloud Storage Integration

- Connect to cloud storage services.
- Integrate Amazon S3 using AWS SDK for Java.
- Perform file upload and download operations.
- Manage cloud storage objects.

3. Workload Generation

- Generate different test workloads.
- Execute tests with small, medium, and large files.
- Simulate concurrent storage requests.
- Repeat experiments under different configurations.

4. Latency Measurement

- Record request start and completion times.
- Calculate upload and download execution times.
- Determine average latency.
- Analyze latency variations across experiments.

5. Throughput Measurement

- Calculate upload throughput.
- Calculate download throughput.
- Measure transfer speeds in MB/s.
- Analyze throughput under varying workloads.

6. Database Management and Analytics

- Store test configurations and results in MySQL.
- Maintain historical performance records.
- Retrieve experimental data.
- Generate comparison reports.

7. Dashboard and Visualization

- Display latency and throughput graphs.
- Compare upload and download performance.
- Visualize results across different test scenarios.
- Present historical performance reports.

# Performance Metrics

Metric| Description
Latency| Time taken to complete a storage operation
Throughput| Amount of data transferred per second
Upload Time| Time required to upload a file
Download Time| Time required to download a file
File Size| Size of the test file
Concurrent Requests| Number of simultaneous operations
Network Delay| Additional delay introduced during testing
Average Latency| Average execution time across multiple tests

# Mathematical Formulas

Latency:

Latency = Request Completion Time - Request Start Time

Throughput:

Throughput = Total Data Transferred / Total Transfer Time

Average Latency:

Average Latency = Sum of Individual Latencies / Number of Requests

Example:

If a 100 MB file is transferred in 5 seconds:

Throughput = 100 / 5 = 20 MB/s

Experimental Scenarios

Test| Scenario
Test 1| Small file upload and download
Test 2| Medium file upload and download
Test 3| Large file upload and download
Test 4| Low network delay
Test 5| Medium network delay
Test 6| High network delay
Test 7| Multiple concurrent requests
Test 8| Repeated performance testing
Test 9| Cloud storage provider comparison

# Working Methodology

1. The user accesses the web application.
2. The user selects a cloud storage provider.
3. The user configures the performance test parameters.
4. The workload generator prepares the test requests.
5. The backend executes upload and download operations.
6. The performance monitor records execution times.
7. The system calculates latency and throughput.
8. The results are stored in MySQL.
9. The analytics engine processes the collected data.
10. The dashboard displays performance graphs and reports.

# Expected Outputs

- Average upload latency.
- Average download latency.
- Upload throughput in MB/s.
- Download throughput in MB/s.
- Performance comparisons across file sizes.
- Analysis of network delay impact.
- Concurrent workload performance analysis.
- Historical performance reports.
- Graphical performance dashboards.

Note: Actual benchmark values will be generated through experiments. No performance results are assumed in advance.

# Advantages

- Provides centralized cloud storage performance evaluation.
- Measures latency and throughput under varying conditions.
- Supports different file sizes and workload configurations.
- Helps identify performance bottlenecks.
- Maintains historical performance data.
- Provides graphical analysis and comparison reports.
- Supports future multi-cloud integration.

# Limitations

- Performance depends on internet connectivity and network conditions.
- Cloud provider availability may affect test execution.
- API rate limits may influence results.
- Simulated network conditions may not fully represent real-world environments.
- Large concurrent workloads require additional system resources.
- Cloud storage operations may involve additional costs.

# Future Enhancements

- Integrate Google Cloud Storage and Azure Blob Storage.
- Introduce AI/ML-based performance prediction.
- Implement automated performance testing.
- Support advanced network simulation.
- Enable large-scale concurrent workload execution.
- Introduce cost-based cloud storage comparison.
- Develop intelligent cloud storage recommendations.

# Project Structure

CloudStorage-Performance-Analyzer/
|
+-- backend/
|   +-- src/
|   |   +-- main/
|   |       +-- java/
|   |       +-- resources/
|   +-- pom.xml
|
+-- frontend/
|   +-- index.html
|   +-- css/
|   +-- js/
|
+-- database/
|   +-- schema.sql
|
+-- docs/
|   +-- architecture.md
|
+-- screenshots/
|
+-- README.md
+-- .gitignore

This is a proposed structure; update it to match the actual implementation.

Installation and Setup

Prerequisites

- Java JDK 17 or compatible version.
- Maven.
- MySQL Server.
- IntelliJ IDEA or Eclipse.
- AWS account and S3 bucket.
- Git.

# Step 1: Clone the Repository

git clone https://github.com/YOUR-USERNAME/CloudStorage-Performance-Analyzer.git
cd CloudStorage-Performance-Analyzer

# Step 2: Configure MySQL

Create a database:

CREATE DATABASE cloud_storage_analyzer;

Configure your database connection in "application.properties":

spring.datasource.url=jdbc:mysql://localhost:3306/cloud_storage_analyzer
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
spring.jpa.hibernate.ddl-auto=update

# Step 3: Configure AWS S3

Configure AWS credentials securely using an IAM role, AWS profile, or environment variables. Do not commit access keys or secret keys to GitHub.

# Step 4: Build the Application

mvn clean install

# Step 5: Run the Application

mvn spring-boot:run

Open the application in your browser at:

http://localhost:8080

Note: These instructions describe the planned setup and should be updated to match the completed implementation.

# Team Details

- Team Size: 3 Members
- Project Domain: Cloud Computing
- Project Type: Web-Based Application
- Backend: Java Spring Boot
- Database: MySQL
- Frontend: HTML, CSS, JavaScript
- Cloud Platform: Amazon S3

# Contributors

- Contributor 1: Vignesh M
- Contributor 2: Kishore M
- Contributor 3: Jaswanth S
- Guide : Dr Malathi K

# Conclusion

The Cloud Storage Performance Analyzer provides a framework for evaluating cloud storage performance using latency and throughput measurements. By conducting experiments with varying file sizes, network conditions, and concurrent workloads, the system helps users understand storage performance variations and identify potential bottlenecks.

The application combines Java Spring Boot, REST APIs, MySQL, and cloud storage integration to provide a centralized performance evaluation platform. Future enhancements can introduce multi-cloud integration, machine learning-based prediction, and intelligent storage recommendations.

# License

This project is developed for academic and educational purposes. A suitable open-source license can be added when the team decides how the code may be reused.

---

Developed as a Final Year Project | Cloud Computing | Java Spring Boot
