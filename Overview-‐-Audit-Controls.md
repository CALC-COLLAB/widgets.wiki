Audit integrity can be easily maintained in Visual Data Flows by following a few key principles (refer also attached diagram):
1. Never modify primary, raw data sources
2. Synchronise ingestion with work process frequency, eg ingest current month data for a monthly work review
3. Calculation nodes may need to be locked or versioned to prevent unexplained changes within a reporting year
   * Calculation nodes can be copied, pasted, edit and easily run in parallel for consistency testing in the same workflow
4. Leverage provisional and published datasets to both monitor data as it’s emerging and protect final datasets
   * Publishing provisional data sets actually helps to make final data sets more accurate by supporting error detection & QA
   * Typically published data sets are locked at the end of month and would only be rerun with considered oversite of data owner.  Data reruns are easily 
     accommodated in visual data flows without the need for IT Department intervention

![image](https://github.com/user-attachments/assets/357ed4f0-9cee-45e1-9d66-690fb4cfb550)
