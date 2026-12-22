# Madad | Capstone Project

A small data pipeline for order data, built with PySpark and Delta Lake on Google Colab.

**Name:** Retaj Alghaubini

## Project Overview

This project builds a data pipeline that processes order events and shows the status of each order at a specific time (09:00 UTC).

It uses three main stages: Bronze, Silver, and Gold. The pipeline also handles invalid records, repeated events, and late arrivals before producing the final table.

## Problem

A company gets order updates from its warehouses: created, shipped, and delivered. Every day, the team asks one question:

**At 09:00 UTC, what did we know about each order?**

The data cannot be used directly because some records are repeated, some have missing or incorrect values, and some arrive late. The pipeline checks the records first and then creates a table the team can trust.

## Who It Helps

The main user is the order fulfilment team, because they need to know which orders to follow up.

The data team can also use it to understand why a record was rejected, while the analytics team can use the final table for further analysis.

## Project Scope

The project focuses only on the data pipeline.

- No AI model is included.
- No user interface is included.
- No real customer data is used.

## Technologies Used

- **Python:** Main programming language.
- **PySpark:** Processing and transforming the data.
- **Delta Lake:** Saving the tables and keeping track of their changes.
- **Google Colab:** Running the notebook.
- **JSONL:** Input data format.

## Architecture

The pipeline follows this data flow:

```text
JSONL files --> Bronze --> Silver --> Gold
                       |
                       |--> Quarantine
                       |--> Replay audit
```

- **Bronze:** Saves every record as it arrives.
- **Silver:** Keeps valid events and removes duplicates.
- **Gold:** Shows the status of each order at 09:00 UTC.
- **Quarantine:** Stores rejected records and the reason for rejection.
- **Replay audit:** Keeps track of events that were sent again.

Gold only uses events that happened and arrived before 09:00 UTC. If an event arrives at 09:00 or later, it stays in Silver but is not included in the Gold result.

## The Three Days

The project has three parts, one for each day of the workshop:

1. **Day 1:** Load the first file into Bronze and compare ETL with ELT.
2. **Day 2:** Check the data and build Silver and Gold. Test an incorrect case (delivered before shipped), make sure it is rejected, and then fix the issue.
3. **Day 3:** Load two new files using streaming and compare the result with batch processing.

## How to Run the Project

The project runs in Google Colab, so there is no need to install the environment locally.

1. Open [`notebooks/Madad.ipynb`](notebooks/Madad.ipynb) in Google Colab.
2. Run the **Setup** section and wait for the required libraries to download.
3. Run the notebook cells in order, starting with Day 1, followed by Day 2 and Day 3.
4. Run the **Technical self-check** cell at the end to check the results.

**Note:** CPU is enough to run this project.

If Colab disconnects, start again from Setup because the tables are not saved between sessions.

## Results

I ran the notebook on 22 December 2026. The numbers below are from my own run.

| What I checked | Expected | My result | Where to find it |
|---|---|---|---|
| Records in Bronze | 12 | 12 | Day 1, first cell output |
| Orders from ETL and ELT | O1, O2, O3 | O1, O2, O3 | Day 1, second cell output |
| Valid / rejected / repeated | 9 / 2 / 1 | 9 / 2 / 1 | Day 2, first cell output |
| Rows in Gold | 5 | 5 | Day 2, Gold table output |
| Wrong case rejected, Gold unchanged | Yes | Yes (`delivery_before_shipment: O1`) | Day 2, last cell output |
| New records from the two stream files | 2, then 3 | 2, then 3 | Day 3, first cell output |
| New records after running the stream again | 0 | 0 | Day 3, first cell output |
| Valid / rejected / repeated (final) | 12 / 3 / 2 | 12 / 3 / 2 | Day 3, quality report |
| Automated technical self-check | 65 / 65 | 65 / 65 passed | Final report |

### Quality Report

The notebook saves the results in a file called `run_report.json`.

Here is the report from my run:

```json
{
  "bronze": 17,
  "silver_unique": 12,
  "quarantined": 3,
  "replays": 2,
  "gold_rows": 5,
  "latest_arrival_utc": "2026-11-11T08:59:00Z",
  "late_or_equal_at_09": 2,
  "max_arrival_delay_minutes": 70.0,
  "transform_wall_seconds": 105.31,
  "batch_stream_match": true,
  "bulk_single_match": true
}
```

The automated self-check covers 65 technical points. Another 15 technical points are reviewed by the trainer.

## Project Limitations

The dataset is small and does not contain real data. Also, the streaming process reads files from the same Google Colab session.

This project shows that the pipeline works, but it does not measure performance or cost with large datasets.

## Training Program

I completed this project as part of the **Modern Data Engineering Workshop (Madad)**, a three-day workshop by Meaad Saad Al-Marri.
The starter code and data are available in the [Madad workshop repository](https://github.com/almiyead-rgb/madad-ae306-data-engineering-labs).

You can also find the [SDAIA Academy GitHub account](https://github.com/SDAIAAcademy).
