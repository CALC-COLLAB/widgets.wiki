Audit integrity can be easily maintained in Visual Data Flows by following a few key principles (refer also attached diagram):
1. Never modify primary, raw data sources
2. Synchronise ingestion with work process frequency, eg ingest current month data for a monthly work review
3. Calculation nodes may need to be locked or versioned to prevent unexplained changes within a reporting year
4. Leverage provisional and published datasets to both monitor data as it’s emerging and protect final datasets

![image](https://github.com/user-attachments/assets/357ed4f0-9cee-45e1-9d66-690fb4cfb550)
