## **Cyber Incident Detection for EMR Systems: Spotting a Message Flood**

**Goal:** detect when a hospital's EMR system is under an **availability attack**, a flood of repeated patient-update messages, by looking at the stream of HL7 messages arriving each second, using simple scikit-learn models.

**Dataset:** *ML-based Cyber Incident Detection for EMR* (Kaggle, from an MSc in Applied Cyber Security, 2017). It simulates a hospital system receiving HL7 messages (the standard format hospital systems use to exchange patient events such as admissions and updates). We use the **Availability** part of the dataset:
* `payload-combined.csv`: 68,775 messages (16,164 normal + the same 16,164 replayed + 36,447 attack messages). Each row is one message with the patient's details.
* `HL7-combined.db`: the same messages after passing through the integration engine, with the **time each message arrived** (`QueueTime`).
* `payload-normal.csv` and `payload-anomaly.csv`: used only to cross-check how the data was built.

**What the attack is:** in the anomaly batch, *one* patient's "update patient information" message (type **A31**) is sent about **24,000 times**. A hospital system flooded like this can slow down or stop for real patients.

**Unit of analysis:** the patient details are the same people in both the normal and anomaly data, so they cannot tell us anything. What changes is the **behaviour of the stream**. So each observation in our model is **one second of traffic** (how many messages, of which types, from how many different patients).

**Task type:** binary classification of one-second windows: `0` = normal traffic, `1` = under attack.
**Main metric:** **F1 on the attack class**, because missing an attack is the costly mistake. The two classes are roughly balanced here, so accuracy is also meaningful.

**Workflow**

0. Imports and settings
1. Load the data
2. First look at the target
3. Clean the data
4. Exploratory data analysis (message level)
5. Build the one-second windows, features, `X` and `y`
6. Train / test split
7. Baseline
8. Train and compare models
9. Evaluate the best model
10. Hyperparameter tuning
11. Interpret the model
12. Stress tests, including the original paper's EMA detector
13. Save the model
14. Summary