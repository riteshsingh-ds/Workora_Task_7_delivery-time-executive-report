# What delivery time should we promise customers?

**Author:** Ritesh Kumar Singh  
**Program:** B.Tech in Computer Science and Engineering (Data Science), Technocrats Institute of Technology (TIT), Bhopal (2025–2029)  
**GitHub:** [riteshsingh-ds](https://github.com/riteshsingh-ds) | **LinkedIn:** [ritesh-tech-duniya](https://www.linkedin.com/in/ritesh-tech-duniya)  

---

**Question:** What delivery time should we show customers so that about 9 in 10 orders arrive within it?

**Answer in short:** Show the model's estimate plus **7 minutes** (**11 minutes** in heavy rain or the Old City). On the test orders, on-time arrivals rose from **51%** to **89%**.

## Data
One row is one delivery: **2,000 rows, 9 columns**, covering **5 January to 28 June 2026**. This is made-up practice data from the Workora task kit. Weather is empty in **53 rows** and traffic in **40 rows**.

## Run it
1. Put `delivery_promise.ipynb` and `ds_delivery_times_v1.csv` in one folder (in Colab, upload the CSV to the **Files** panel).
2. On your own computer:
   ```bash
   pip install -r requirements.txt && pip install notebook
   jupyter notebook
