
# SCALPEL-Analysis: The Stats Module

One of our main objectives one developping SCALPEL-Analysis was to build ready-to-use, out of the box descriptive statistics over the `CohortFlow`. This allows to assess quickly the Flowchart building, depict correlations ans biases and especially check the quality of the data. 

In this tutorial, we will show how use existing stats to perform basic statistical analysis. We will also list all the available stats functions. Finally, we show how to add new functions to the library while using decorators to automatise boiler plat code.


```python
%matplotlib inline
%load_ext autoreload
%autoreload 2
%config InlineBackend.figure_format = 'retina'

import pandas as pd
pd.set_option('display.max_rows', 500)
```

## Add SCLAPEL-Analysis to the PythonPath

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

## Load a Metadata JSON file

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

    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited
    2020-03-09 15:55:42 WARNING : Some patients and their events might be ommited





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


## Building a Flowchart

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


## 1. Define a stat function

All stat functions that are available have the exact same signature 

```python
def plot_xxxx(figure: Figure, cohort: Cohort, kwargs**: Dict) -> Figure
```

So all the functions that are made available follow the exact same pattern. This has numerous advantages:\
1. Allow to use closures easily to decorate the functions and avoid boilerplate code.
2. Allow to iterate over the functions without knowing them by name. They are just callable where you need to pass two mandatory parameters.
3. You can also pass optional paramaters, if you want more control over the behaviour, but this will force you to know which method you are dealing with.


Below is the example of a function defined in `stats.patients` module in SCALPEL-Analysis.

```python
@register
@title("Gender distribution")
@xlabel("Gender")
@ylabel("Subjects count")
def distribution_by_gender(figure, cohort):
    df = agg(cohort.subjects, frozenset(["gender"]), "count")
    ax = figure.gca()
    ax = sns.barplot(x=df["gender"].values, y=df["count(1)"].values, ax=ax)
    ax.set_xticklabels(["Male", "Female"])
    return figure
```

The plot function allows to get the distribution of the subjects based on their gender. Notice the use of the decorators and an `agg` method. We will have a deeper look at why these are helpful when discussing the developpement of new stat methods.

## 2. Stats with CohortFlow

The stats module and the CohortFlow are the perfect combination. Together, they leverage the user to get insights in the studied data and spot eventual biases. One major advantage is that all the stats that exist can be easily used on all the steps of the cohort flow. Look at the example below.


```python
from scalpel.stats.patients import distribution_by_gender
import matplotlib.pyplot as plt
```


```python
for cohort in cf.steps:
        figure = plt.figure(figsize=(8, 4.5))
        distribution_by_gender(cohort=cohort, figure=figure)
```


![png](resources/stats/output_14_0.png)



![png](resources/stats/output_14_1.png)



![png](resources/stats/output_14_2.png)



![png](resources/stats/output_14_3.png)


The graphs show a bias toward Male subjects, especially in the last step. Notice that the title of the of the graph adapted automatically to the decscription of the `Cohort`. This when advantage of the title decorator used above. 

### Compare steps using percentages

One following some stat through the `CohortFlow` one might wonder if is it possible to get not the absolute number, but a percentage to follow. Here how is it possible.


```python
from scalpel.stats.decorators import percentage_y
```


```python
for cohort in cf.steps:
        figure = plt.figure(figsize=(8, 4.5))
        total = cohort.subjects.count()
        percentage_y(total=total, y_limit=90)(distribution_by_gender)(cohort=cohort, figure=figure)
```


![png](resources/stats/output_17_0.png)



![png](resources/stats/output_17_1.png)



![png](resources/stats/output_17_2.png)



![png](resources/stats/output_17_3.png)


The percentages show our previous remarks: the percentage of male subjects is slightly higher in the last step than in the previous steps of the `CohortFlow`.

## 3. The Registry

As stated above, the rigid structure allows the user to invoke plot functions without specifically naming them. This for instance can be very helpful to launch all available stats at once. 

Every script in the stats module has a `registry` variable that can be imported. `registry` is just a python list that stores all of the available functions in the script. To add a function to `registry` just call the `@register` decorator above your plot function. Below an example of how to use it.


```python
from scalpel.stats.event_distribution import registry
```


```python
for plot in registry:
    for cohort in cf.prepend_cohort(cc.get('fractures')).steps:
        figure = plt.figure(figsize=(8, 4.5))
        plot(cohort=cohort, figure=figure)
```

    /usr/local/lib/anaconda3/lib/python3.6/site-packages/matplotlib/pyplot.py:537: RuntimeWarning: More than 20 figures have been opened. Figures created through the pyplot interface (`matplotlib.pyplot.figure`) are retained until explicitly closed and may consume too much memory. (To control this warning, see the rcParam `figure.max_open_warning`).
      max_open_warning, RuntimeWarning)



![png](resources/stats/output_21_1.png)



![png](resources/stats/output_21_2.png)



![png](resources/stats/output_21_3.png)



![png](resources/stats/output_21_4.png)



![png](resources/stats/output_21_5.png)



![png](resources/stats/output_21_6.png)



![png](resources/stats/output_21_7.png)



![png](resources/stats/output_21_8.png)



![png](resources/stats/output_21_9.png)



![png](resources/stats/output_21_10.png)



![png](resources/stats/output_21_11.png)



![png](resources/stats/output_21_12.png)



![png](resources/stats/output_21_13.png)



![png](resources/stats/output_21_14.png)



![png](resources/stats/output_21_15.png)



![png](resources/stats/output_21_16.png)



![png](resources/stats/output_21_17.png)



![png](resources/stats/output_21_18.png)



![png](resources/stats/output_21_19.png)



![png](resources/stats/output_21_20.png)



![png](resources/stats/output_21_21.png)



![png](resources/stats/output_21_22.png)



![png](resources/stats/output_21_23.png)



![png](resources/stats/output_21_24.png)



![png](resources/stats/output_21_25.png)



![png](resources/stats/output_21_26.png)



![png](resources/stats/output_21_27.png)



![png](resources/stats/output_21_28.png)



![png](resources/stats/output_21_29.png)



![png](resources/stats/output_21_30.png)


## 4. Developping a new stat

Besides have the same signature, developping a new stat can made easier in SCALPEL-Analysis.

### 4.1. Use decorators to avoid boiler plate code

Matplotlib is notorious for tha amount of boilerplate code it engenders. One solution is to use decorators to avoid writing down the title, axis names etc. Since the `Cohort` maintains a description of the underlyning data, decorators take advantage of this to generate automatically the titles. Here is an example. Previous show h

```python
from scalpel.stats.decorators import title, xlabel, ylabel  #import decorators

from scalpel.stats import agg

registry = []


@register
@title("Gender distribution")
@xlabel("Gender")
@ylabel("Subjects count")
def distribution_by_gender(figure, cohort):
    df = agg(cohort.subjects, frozenset(["gender"]), "count")
    ax = figure.gca()
    ax = sns.barplot(x=df["gender"].values, y=df["count(1)"].values, ax=ax)
    ax.set_xticklabels(["Male", "Female"])
    return figure
```


### 4.2. Use a cache mechanism to avoid recomputing expensive aggregations

In general, stats begin with an aggregation. That agregation is then used to produce the results of the statistics module. In our SCALPEL-Analysis, we tought that is might be a good idea to cache the results of aggregation to avoid hefety computations. In order to use it, one has just to import the cached method and use it to peform the aggregation. The example below shows how. 


```python
from scalpel.stats.decorators import title, xlabel, ylabel  

from scalpel.stats import agg # import the agg function

registry = []


@register
@title("Gender distribution")
@xlabel("Gender")
@ylabel("Subjects count")
def distribution_by_gender(figure, cohort):
    df = agg(cohort.subjects, frozenset(["gender"]), "count") # use it to perform the aggregation
    ax = figure.gca()
    ax = sns.barplot(x=df["gender"].values, y=df["count(1)"].values, ax=ax)
    ax.set_xticklabels(["Male", "Female"])
    return figure
```

## 5. List of available stats


| Module name                      | Function name                       | Description                                                      | Conditions                        |
|----------------------------------|-------------------------------------|------------------------------------------------------------------|-----------------------------------|
| scalpel.stats.patients           | distribution_by_gender              | Plots the distribution per gender.                               | Cohort must contain demographics. |
| scalpel.stats.patients           | distribution_by_age_bucket          | Plots distribution by age bucket.                                | Cohort must contain demographics. |
| scalpel.stats.patients           | distribution_by_gender_age_bucket   | Plots distribution by age bucket and gender.                     | Cohort must contain demographics. |
| scalpel.stats.event_distribution | plot_events_per_month_as_bars       | Plots distribution of events start date per month as bars.       | Cohort must be event cohort.      |
| scalpel.stats.event_distribution | plot_events_per_week_as_bars        | Plots distribution of events start date per week as bars.        | Cohort must be event cohort.      |
| scalpel.stats.event_distribution | plot_events_per_day_as_bars         | Plots distribution of events start date per day as bars.         | Cohort must be event cohort.      |
| scalpel.stats.event_distribution | plot_events_per_month_as_timeseries | Plots distribution of events start date per month as timeseries. | Cohort must be event cohort.      |
| scalpel.stats.event_distribution | plot_events_per_week_as_timeseries  | Plots distribution of events start date per week as timeseries.  | Cohort must be event cohort.      |
| scalpel.stats.event_distribution | plot_events_per_day_as_timeseries   | Plots distribution of events start date per day as timeseries.   | Cohort must be event cohort.      |
| scalpel.stats.event_distribution | plot_events_per_day_as_timeseries   | Plots distribution of events start date per day as timeseries.   | Cohort must be event cohort.      |
| scalpel.stats.event_patient_distribution | plot_unique_event_distribution_per_patient   | Plots distribution of number unique events per subject.   | Cohort must be event cohort.      |
| scalpel.stats.event_patient_distribution | plot_patient_distribution_per_unique_event   | Plots distribution of number unique subjects per events type.   | Cohort must be event cohort.      |
| scalpel.stats.event_patient_distribution | plot_patient_distribution_per_unique_event   | Plots distribution of number unique subjects per events type.   | Cohort must be event cohort.      |
| scalpel.stats.duration_distribution| plot_duration_distribution_per_day_as_line   | Plots distribution of duration of Events using a day unit as line.   | Cohort must be duration cohort.      |
| scalpel.stats.duration_distribution| plot_duration_distribution_per_month_as_bar  | Plots distribution of duration of Events using a month unit as line.   | Cohort must be duration cohort.      |
| scalpel.stats.duration_distribution| plot_mean_duration_per_value  | Plots mean duration per Event type.   | Cohort must be duration cohort.      |
| scalpel.stats.co_occurence_stats| plot_co_events  | Plots how many Events co-occur in matrice fashion. Axis are defined by Event Value.   | Cohort must be duration cohort.      |
