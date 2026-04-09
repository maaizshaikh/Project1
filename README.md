import pandas as pd

data = {
    "customer_id": [1001,1002,1003,1004,1005,1006,1007,1008,1009,1010],
    "gender": ["male","female","female","male","female","male","female","male","female","male"],
    "age": [25,32,29,41,35,28,30,38,27,33],
    "annual_income": [40000,52000,48000,61000,58000,45000,50000,62000,47000,54000],
    "spending_score": [60,75,68,45,72,66,70,50,65,55],
    "signup_date": ["2023-01-15","2023-02-20","2023-03-05","2023-01-30","2023-02-12","2023-03-18","2023-01-25","2023-02-28","2023-03-10","2023-01-22"]
}

df = pd.DataFrame(data)
df.to_excel("cleaned_customer_data.xlsx", index=False)# Project1
