[Azure Databricks](https://github.com/davidkhala/azure-utils/tree/main/data/databricks)

Databricks is [Delta Architecture](https://tinalekse.substack.com/p/lambda-kappa-and-delta-architectures)
- A three-layered architecture that addresses the limitations of both Kappa and Lambda architectures, and offers the ability to update and delete data in real time.
- Neither Kappa nor lambda




# Databricks Cloud
# Community Cloud

Community Edition is a limited, single node version of Databricks for personal or educational use.

My workspaces
- https://community.cloud.databricks.com/?o=4222148548437687
- https://community.cloud.databricks.com/?o=1347980698165620
## Limit
- No **Workflows** in SaaS GUI


# Premium Cloud
select cloud provider to deploy


## GCP
https://accounts.gcp.databricks.com/workspaces
- Asia available region: `asia-northeast1` Tokyo, `asia-south1` Mumbai, `asia-southeast1` Singapore. No Hongkong region.

My workspaces
- https://227159475115938.8.gcp.databricks.com/?o=227159475115938

# Pricing


## PAYG
- $1 per Databricks consumption unit.

```
    Premium Jobs Compute: 0.15/DBU
    Premium Jobs Compute (Photon): 0.15/DBU
    Premium All-purpose Compute: 0.55/DBU
    Premium All-purpose Compute (Photon): 0.55/DBU
    Premium DLT Core Compute: 0.20/DBU
    Premium DLT Core Compute: (Photon) 0.20/DBU
    Premium DLT Pro Compute: 0.25/DBU
    Premium DLT Pro Compute (Photon): 0.25/DBU
    Premium DLT Advanced Compute: 0.36/DBU
    Premium DLT Advanced Compute (Photon): 0.36/DBU
    Premium SQL Compute: 0.22/DBU
```


## [Delta Live Tables](https://www.databricks.com/product/delta-live-tables)
pipeline `Product edition` is defined by `Delta Live Tables Classic`

- Core (classic): streaming or batch pipelines in SQL and Python
- Pro (classic): + handle CDC from any data source
- Advanced (classic): + quality expectations and monitoring

Compared to classic, the current Delta Live Tables tier is Serverless
- Standard (discontinued for new customers)
- Premium: $0.39 / DBU
- Enterprise: $0.50 / DBU

## Performance
[Benchmark on aws]https://www.databricks.com/blog/2017/07/12/benchmarking-big-data-sql-platforms-in-the-cloud.html
- TPC-DS v2.4 (1000 scale factor)
- aws machine
  - 44 vcpu, 336 GB memory
  - 11 r3.xlarge (1 driver, 10 workers) 
- Databricks Runtime 3.0
