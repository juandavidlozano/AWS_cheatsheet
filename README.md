# AWS Interview Cheat Sheet - Data Engineering

## 📊 Data Quality & Validation

### Key Principles
- **Completeness**: No missing required fields
- **Accuracy**: Data matches source of truth
- **Consistency**: Same format across systems
- **Timeliness**: Data is current and up-to-date
- **Uniqueness**: No duplicate records

### AWS Tools for Data Quality
| Tool | Use Case |
|------|----------|
| **AWS Glue DataBrew** | Visual data quality rules, profiling |
| **AWS Glue Data Quality** | Automated DQ checks in ETL jobs |
| **Lambda** | Custom validation logic |
| **Step Functions** | Orchestrate validation workflows |
| **CloudWatch + SNS** | Monitoring & alerting |

### Automating Data Validations

```python
# AWS Glue Data Quality Example
Rules = [
  "RowCount > 100",
  "ColumnValues 'email' matches '^[^@]+@[^@]+\\.[^@]+$'",
  "ColumnValues 'amount' > 0",
  "Completeness 'customer_id' >= 0.95",
  "Uniqueness 'transaction_id' = 1.0"
]
```

**Automation Strategy**:
1. **Pre-Processing**: Schema validation (Glue Schema Registry)
2. **In-Processing**: Rule-based checks in ETL (Glue DQ)
3. **Post-Processing**: Data profiling & metrics (DataBrew)
4. **Monitoring**: CloudWatch dashboards + EventBridge rules
5. **Alerting**: SNS notifications on threshold breaches

---

## 🔄 AWS Batch Pipeline

### Architecture
```
S3 (Landing) → Lambda/EventBridge → Glue ETL → S3 (Processed) → Redshift/Athena
```

### Key Components
| Service | Purpose |
|---------|---------|
| **S3** | Data lake storage (raw, processed, curated) |
| **AWS Glue** | ETL jobs (PySpark/Python) |
| **Glue Crawler** | Auto-discover schema & populate catalog |
| **Glue Catalog** | Centralized metadata repository |
| **Step Functions** | Orchestration of multi-step workflows |
| **EventBridge/Lambda** | Trigger on S3 events |
| **Redshift** | Data warehouse for analytics |
| **Athena** | Serverless SQL queries on S3 |

### Batch Pipeline Flow
1. **Ingest**: Files land in S3 raw bucket
2. **Trigger**: S3 event → EventBridge → Step Functions
3. **Validate**: Lambda checks file format/schema
4. **Transform**: Glue job processes data (cleanse, aggregate)
5. **Quality Check**: Glue Data Quality rules
6. **Load**: Write to S3 curated + Redshift (COPY command)
7. **Catalog**: Glue Crawler updates metadata
8. **Monitor**: CloudWatch logs, metrics, alarms

### Sample Code Pattern
```python
# Glue ETL Job with DQ
dyf = glueContext.create_dynamic_frame.from_catalog(database="db", table_name="raw")
# Transform
transformed = dyf.apply_mapping([("old_col", "string", "new_col", "string")])
# Data Quality
ruleset = "RowCount > 0, Completeness 'id' = 1.0"
dq_result = EvaluateDataQuality().process_rows(frame=transformed, ruleset=ruleset)
# Write
glueContext.write_dynamic_frame.from_options(transformed, connection_type="s3", ...)
```

---

## ⚡ AWS Streaming Pipeline

### Architecture
```
Kinesis Data Streams → Kinesis Data Analytics/Lambda → Kinesis Firehose → S3/Redshift
```

### Key Components
| Service | Purpose |
|---------|---------|
| **Kinesis Data Streams** | Real-time data ingestion (100s MB/sec) |
| **Kinesis Firehose** | Delivery to S3, Redshift, OpenSearch |
| **Kinesis Data Analytics** | Real-time SQL/Flink processing |
| **Lambda** | Event-driven transformations (< 15 min) |
| **MSK (Kafka)** | Alternative for high-throughput streaming |
| **DynamoDB Streams** | CDC from DynamoDB tables |
| **OpenSearch** | Real-time search & analytics |

### Streaming Pipeline Flow
1. **Ingest**: Producers send to Kinesis Data Streams
2. **Process**: 
   - **Option A**: Lambda reads from stream (micro-batching)
   - **Option B**: Kinesis Analytics (SQL/Flink for windowing)
3. **Transform**: Enrich, filter, aggregate in real-time
4. **Validate**: Inline checks, dead-letter queue for bad records
5. **Deliver**: Firehose to S3 (partitioned by time) + Redshift
6. **Query**: Athena for ad-hoc, OpenSearch for dashboards

### Sample Lambda Consumer
```python
def lambda_handler(event, context):
    for record in event['Records']:
        # Decode Kinesis data
        payload = base64.b64decode(record['kinesis']['data'])
        data = json.loads(payload)
        
        # Validate
        if not validate_schema(data):
            send_to_dlq(data)
            continue
        
        # Transform
        transformed = enrich_data(data)
        
        # Send downstream (Firehose/S3/DynamoDB)
        firehose.put_record(Record={'Data': json.dumps(transformed)})
```

---

## 🛡️ Pipeline Reliability

### Strategies for Reliable Pipelines

#### 1. **Error Handling**
- ✅ **Retry Logic**: Step Functions automatic retries (exponential backoff)
- ✅ **Dead Letter Queues**: SQS DLQ for Lambda failures
- ✅ **Circuit Breakers**: Fail fast on persistent errors

#### 2. **Monitoring & Observability**
| What to Monitor | Tool |
|-----------------|------|
| Job success/failure | CloudWatch Logs, Glue Job Metrics |
| Data volume trends | CloudWatch custom metrics |
| Processing latency | X-Ray tracing |
| Cost anomalies | Cost Anomaly Detection |

**Key Metrics**:
- ETL job duration, record counts, error rates
- Kinesis iterator age (streaming lag)
- S3 bucket size growth, API errors

#### 3. **Idempotency**
- Write to S3 with deterministic keys (date/partition)
- Use MERGE/UPSERT in Redshift (not duplicate inserts)
- DynamoDB conditional writes
- Glue bookmark for incremental processing

#### 4. **Data Integrity**
- ✅ Schema validation (Glue Schema Registry)
- ✅ Checksums/hashing for file integrity
- ✅ Reconciliation jobs (source vs. target counts)
- ✅ Data quality gates (fail pipeline if DQ < threshold)

#### 5. **Scalability**
- Auto-scaling: Glue DPU, Kinesis shards, Lambda concurrency
- Partitioning: S3 by date, Redshift dist/sort keys
- Batch size tuning: Lambda batch size from Kinesis

#### 6. **Disaster Recovery**
- ✅ **Backups**: S3 versioning, Redshift snapshots
- ✅ **Cross-region replication**: S3 CRR for critical data
- ✅ **Infrastructure as Code**: CloudFormation/Terraform for quick rebuild
- ✅ **Replay capability**: Kinesis data retention (up to 365 days)

#### 7. **Testing**
- Unit tests for Lambda/Glue code
- Integration tests in dev environment
- Canary deployments with CloudWatch Synthetics
- Data lineage tracking (AWS Glue Data Catalog)

### Quick Reliability Checklist
- [ ] CloudWatch alarms on all critical jobs
- [ ] SNS notifications to on-call team
- [ ] Automated retries with max attempts
- [ ] DLQ for failed messages
- [ ] Data quality rules enforced
- [ ] Idempotent writes
- [ ] IaC versioned in Git
- [ ] Monitoring dashboard created
- [ ] Runbook documented
- [ ] Regular DR drills

---

## 🎯 Quick Answer Templates

### "How would you create a batch pipeline in AWS?"
> "I'd use **S3** for storage, **EventBridge** to trigger on file arrival, **AWS Glue** for ETL with **Data Quality** checks, load to **Redshift** for analytics, and **Athena** for ad-hoc queries. Orchestrate with **Step Functions** and monitor via **CloudWatch**."

### "How would you create a streaming pipeline in AWS?"
> "I'd use **Kinesis Data Streams** for ingestion, **Lambda** or **Kinesis Analytics** for real-time transformations, **Kinesis Firehose** for delivery to **S3/Redshift**, with **OpenSearch** for real-time dashboards. Add DLQs and monitoring."

### "How do you ensure data quality?"
> "Implement **multi-layer validation**: schema checks with **Glue Schema Registry**, rule-based DQ with **Glue Data Quality** (completeness, uniqueness, format), **DataBrew** for profiling, and automated **CloudWatch alarms** with **SNS** notifications on failures."

### "How do you make pipelines reliable?"
> "Key pillars: **error handling** (retries, DLQs), **monitoring** (CloudWatch, X-Ray), **idempotency** (deterministic writes), **data quality gates**, **IaC** for reproducibility, **automated testing**, and **disaster recovery** (backups, replay capability)."

---

## 📚 Service Comparison Quick Reference

### ETL: Glue vs EMR vs Lambda
| Feature | Glue | EMR | Lambda |
|---------|------|-----|--------|
| **Use Case** | Serverless ETL | Complex Spark/Hadoop | Event-driven, < 15 min |
| **Pricing** | Per DPU-hour | Per instance-hour | Per request + duration |
| **Best For** | Standard ETL | Custom ML/big data | Lightweight transforms |

### Streaming: Kinesis vs MSK (Kafka)
| Feature | Kinesis | MSK |
|---------|---------|-----|
| **Management** | Fully managed | AWS-managed Kafka |
| **Ecosystem** | AWS-native | Kafka ecosystem tools |
| **Best For** | Simple streaming | Kafka expertise, complex routing |

### Storage: S3 vs Redshift vs DynamoDB
| Feature | S3 | Redshift | DynamoDB |
|---------|----|---------|----|
| **Type** | Object store | Data warehouse | NoSQL DB |
| **Query** | Athena (SQL) | Native SQL | Key-value/query |
| **Best For** | Data lake | OLAP analytics | Low-latency operational |