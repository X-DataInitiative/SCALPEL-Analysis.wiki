
# SCALPEL-Analysis: The CohortFlow Abstraction

In this tutorial, we gonna explore briefly how to use [SCALPEL-Analysis](https://github.com/X-DataInitiative/SCALPEL-Analysis) produce a detailed Flowchart. The Flowchart is the corner stone of the epidemiology studies, as it allows to asses the introduced biases through the cohort selection process.

The tutorial assumes that you have been given a valid Metadata JSON file, a file which is a result of [SCALPEL-Extraction](https://github.com/X-DataInitiative/SCALPEL-Extraction).


```python
%matplotlib inline
%load_ext autoreload
%autoreload 2
%config InlineBackend.figure_format = 'retina'

import pandas as pd
pd.set_option('display.max_rows', 500)
```

## 1. Add SCLAPEL-Analysis to the PythonPath

SCALPEL-Analysis is not yet available through PIP or Conda channels to be installed. However, as is the case for any Python library, it is pretty straight forward to add and use.

Before, proceeding you will need to download SCALPEL-Analysis as a zip from [here](https://github.com/X-DataInitiative/SCALPEL-Analysis). Put the zip wherever you judge suitable for you. Please make sure that you meet all the requirements explicited [here](https://github.com/X-DataInitiative/SCALPEL-Analysis/blob/develop/requirements.txt).

I have downloaded the zip file, and put it under the path `/home/sebiat/builds/cnam-model-001-interactions/dist/scalpel.zip`.

There is two ways of doing it:

1. [Permanently add a directory to PYTHONPATH environmment variable](https://stackoverflow.com/a/3402176). This will allow you to add it once and for all.
2. Add it through `sys` import as shown below.


```python
import sys
project_path = '/home/sebiat/builds/cnam-model-001-interactions/dist/scalpel.zip'
sys.path.append(project_path)
```

## 2. Load a Metadata JSON file

As stated in the first comment cell, you will need to import the Metadata JSON. There is a straightforward way of doing it that will save the pain of a lot of boiler plate code.
The following cell shows how.


```python
from scalpel.core.cohort_collection import CohortCollection
import pytz

AGE_REFERENCE_DATE = pytz.datetime.datetime(2015, 1, 1, tzinfo=pytz.UTC)

cc = CohortCollection.from_json("metadata_fall_2020_01_27_16_46_39.json")
cc.add_subjects_information('omit_all', reference_date=AGE_REFERENCE_DATE)
cc.cohorts_names
```

    2020-03-04 13:12:38 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited
    2020-03-04 13:12:39 WARNING : Some patients and their events might be ommited





    {'Cardiac',
     'HTA',
     'IPP',
     'Opioids',
     'acts',
     'control_drugs_exposures',
     'control_drugs_purchases',
     'diagnoses',
     'drug_purchases',
     'epileptics',
     'exposures',
     'extract_patients',
     'filter_patients',
     'follow_up',
     'fractures',
     'interactions',
     'liberal_acts',
     'prescriptions',
     'prescriptions_exposures'}



Right, we officially have a `CohortCollection` with a number of of `Cohort`s. But wait, what it is a `CohortCollection`? No rush, here is the definition from the [SCALPEL paper](https://arxiv.org/abs/1910.07045), section 2.5:

> The `CohortCollection` abstraction is a collection of `Cohort`s on which operations can be jointly performed. The `CohortCollection` has metadata that keeps information about each `Cohort`, such as the successive operations performed on it, the Parquet files they are stored in and a git commit hash of the code producing the extraction from the `Source`.

`CohortCollection` can be seen in the same way a `list` or `dict` in Python is seen. It is a bag full of `Cohort`s that allows to iterate over, but also allows to apply operations to all the `Cohort`s at once. Finally, it allows to do specific operations for the `CohortCollection` such as finding the basic subjects `Cohort` which is the largest `Cohort` in the `CohortCollection`. We have a dedicated tutorial for `CohortCollection`.


## 3. Building a Flowchart

What is usely called a Flowchart in epidemiology, is referenced in our library as `CohortFlow`. This naming is partly explained by the behaviour of the abstraction. It can be seen as an initial `Cohort` flowing through the steps of the chart.

Here is the definition as is in the SCALPEL3 paper:

> The `CohortFlow` abstraction is an ordered `CohortCollection`, where each `Cohort` is included in the previous one. It is meant to track the stages leading to a final `Cohort`, where each intermediate `Cohort` is stored along with textual information about the filtering rules used to go from each stage to the next one.

Remember that each `Cohort` stores a description in human-readable format.

Technically, a `CohortFlow` is just an ordered collection of `Cohort`s. A user just pass a simple `list` of `Cohort` to initiate a `CohortFlow` object. The `CohortFlow` object than stores in two Python properties all the needed information:
1. `ordered_cohorts`: just a copy of the initial passed list.
2. `steps`: are the real `Cohorts` that appear in epidemiological studies. Each `step[n]` being the `Cohort` intersection between `ordered_cohorts[n]` and `step[n-1]`.


```python
# Import the necessary Python objects

from scalpel.core.cohort_flow import CohortFlow

# create the CohortFlow

cf = CohortFlow([
    cc.get('extract_patients'),
    cc.get('exposures'),
    cc.get('filter_patients'),
    cc.get('fractures')
])

```

The above cohort flow can be translated to the following human readable steps:
1. Get all the subjects available.
2. Keep only exposed subjects.
3. Keep only filtered subjects. In this particular case, subjects not exposed in the first year of the study.
4. Keep only fractured subjects.


```python
# Explore the ordered_cohorts
for cohort in cf.ordered_cohorts:
    print(cohort.describe())
```

    This a subject cohort, no event needed. Subjects are from operation extract_patients.
    Events are exposures. Events contain only subjects with event exposures.
    This a subject cohort, no event needed. Subjects are from operation filter_patients.
    Events are fractures. Events contain only subjects with event fractures.


## 4. Play with CohortFlow

The most basic idea of the flow chart is to flow the evolution of the cohort through the construction. How can for instance record the number of subjects? the following shows how?


```python
for (i, cohort) in enumerate(cf.steps):
    print('Number of subjects in step {} of the CohortFlow is {}'.format(i, cohort.subjects.count()))
```

    Number of subjects in step 0 of the CohortFlow is 5136102
    Number of subjects in step 1 of the CohortFlow is 2657119
    Number of subjects in step 2 of the CohortFlow is 1877490
    Number of subjects in step 3 of the CohortFlow is 66448


## 5. Stats with CohortFlow

The stats module and the CohortFlow are the perfect combination. Together, they leverage the user to get insights in the studied data and spot eventual biases. One major advantage is that all the stats that exist can be easily used on all the steps of the cohort flow. Look at the example below.


```python
from scalpel.stats.patients import registry
import matplotlib.pyplot as plt
```


```python
for plot in registry:
    for cohort in cf.steps:
        figure = plt.figure(figsize=(8, 4.5))
        plot(cohort=cohort, figure=figure)
```


![png](resources/cohort_flow/output_15_0.png)



![png](resources/cohort_flow/output_15_1.png)



![png](resources/cohort_flow/output_15_2.png)



![png](resources/cohort_flow/output_15_3.png)



![png](resources/cohort_flow/output_15_4.png)



![png](resources/cohort_flow/output_15_5.png)



![png](resources/cohort_flow/output_15_6.png)



![png](resources/cohort_flow/output_15_7.png)



![png](resources/cohort_flow/output_15_8.png)



![png](resources/cohort_flow/output_15_9.png)



![png](resources/cohort_flow/output_15_10.png)



![png](resources/cohort_flow/output_15_11.png)


The graphs show a bias toward the elderly especially in the last step. The limitation to the fractured induced a sharp bias toward 80+.

An important remark: at each step, the title of the graph changes automatically to reflect the underlyning used cohort. This is very important as it allows to share the results without too much explanations.

## 6. Other stats

Suppose you want a stats about the distrubution of fractures in each step of the CohortFlow. Since the current steps are Subjects `Cohort`s it cannot be done directly. `CohortFlow` offers a handy way of doing it.


```python
from scalpel.stats.event_distribution import plot_events_per_month_as_bars
```


```python
for cohort in cf.prepend_cohort(cc.get('fractures')).steps:
    figure = plt.figure(figsize=(8, 4.5))
    plot_events_per_month_as_bars(cohort=cohort, figure=figure)
```


![png](resources/cohort_flow/output_19_0.png)



![png](resources/cohort_flow/output_19_1.png)



![png](resources/cohort_flow/output_19_2.png)



![png](resources/cohort_flow/output_19_3.png)



![png](resources/cohort_flow/output_19_4.png)


We can spot that the third step of the CohortFlow introduces a bias. The third step filters out subject exposed in the first year, which is reflected in the drop of the number of fractures in the first year of the study. One can conclude from this remark, that there is a correlation between being exposed and fractured which is exactly the subject of this study!
