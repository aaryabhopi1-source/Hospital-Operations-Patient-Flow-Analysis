# DAX Measures Documentation

## 1. Total Patients
```dax
Total Patients =
DISTINCTCOUNT('healthcare_analytics_patient_flow_data'[Patient Id])
```

## 2. Average Wait Time
```dax
Average Wait Time =
AVERAGE('healthcare_analytics_patient_flow_data'[Patient Waittime])
```

## 3. Average Satisfaction Score
```dax
Average Satisfaction Score =
AVERAGE('healthcare_analytics_patient_flow_data'[Patient Satisfaction Score])
```

## 4. Median Wait Time
```dax
Median Wait Time =
MEDIAN('healthcare_analytics_patient_flow_data'[Patient Waittime])
```

## 5. Admitted Patients
```dax
Admitted Patients =
CALCULATE(
    DISTINCTCOUNT('healthcare_analytics_patient_flow_data'[Patient Id]),
    'healthcare_analytics_patient_flow_data'[Patient Admission Flag] = "Admission"
)
```

## 6. Not Admitted Patients
```dax
Not Admitted Patients =
CALCULATE(
    DISTINCTCOUNT('healthcare_analytics_patient_flow_data'[Patient Id]),
    'healthcare_analytics_patient_flow_data'[Patient Admission Flag] = "Not Admission"
)
```

## 7. Total Departments
```dax
Total Departments =
CALCULATE(
    DISTINCTCOUNT('healthcare_analytics_patient_flow_data'[Department Referral]),
    'healthcare_analytics_patient_flow_data'[Department Referral] <> "None"
)
```


## 8. Total Encounters
```dax
Total Encounters =
COUNTROWS('healthcare_analytics_patient_flow_data')
```
