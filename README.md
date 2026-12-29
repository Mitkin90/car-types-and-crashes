# Does the type of car matter?

Data Science project on car crashes in Great Britain, 2021-2025. It asks whether the type of car (front, rear or all-wheel drive, and small car, family car or SUV) makes a difference to how often cars crash, how they lose control and who gets hurt.

## Results

**The body type and size of a car matter. For the drive type I found no clear effect.**

I wrote down seven hypotheses before calculating any results. Three of them are supported by the data, also after correcting for seven tests.

| | Hypothesis | Result | Supported |
| --- | --- | --- | --- |
| H1 | Models that are driven more miles crash more per car | Twice the miles means about 1.9 times the crashes (1.5 without the models often used as minicabs) | **yes** |
| H2 | Crashes per mile depend on the drive type | No clear difference | no |
| H3 | Rear-wheel drive cars skid more, and the gap grows on slippery roads | The gap grows a little, but it could be chance | no |
| H4 | The BMW 1 Series skidded less after it changed to front-wheel drive | The odds dropped about 30% more than in similar cars, but it could be chance | no |
| H5 | SUVs overturn more often in a crash | 5.5% of SUVs against 4.0% of other cars. Small cars also overturn more often than family cars | **yes** |
| H6 | SUV drivers are killed or seriously injured less often | 6.1% in SUVs against 6.8% in other cars. The advantage is only over small cars, not over family cars | **yes** |
| H7 | Pedestrians are hurt worse when they are hit by an SUV | No difference for all ages together | no |

A "no" means that this data doesn't show it, not that it is false. The percentages are adjusted for things like the age of the driver and the car. The checks and the limits are in the notebook.

## Files

- [car_types_and_crashes.ipynb](car_types_and_crashes.ipynb): the project, with all the code, tests and results
- [PLAN.md](PLAN.md): the hypotheses and methods, written before any results were calculated
- [data/car_types.csv](data/car_types.csv): the drive and body type of 83 car models, with sources
- [data/extra_rear_models.csv](data/extra_rear_models.csv): more rear-wheel drive models, used in an extra check for H3

## How to run it

You need Python 3.10 or newer and about 1.2 GB of free disk space, half for the data and half for the packages.

```bash
git clone https://github.com/Mitkin90/car-types-and-crashes.git
cd car-types-and-crashes
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab car_types_and_crashes.ipynb
```

On Windows, use `python` instead of `python3`, and `.venv\Scripts\activate` instead of the `source` line.

Then choose **Run > Run All Cells**. The first time, the notebook downloads the data by itself (about 430 MB), which can take a few minutes. After that, a full run takes about 2 minutes. In VS Code, choose the `.venv` kernel first.

## Data

All the data is public:

- [Road crashes (STATS19)](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data) and [registered cars](https://www.gov.uk/government/statistical-data-sets/vehicle-licensing-statistics-data-files), from the UK Department for Transport
- [MOT test results](https://open.data.dvsa.gov.uk/mot-anonymised/index.html), from the Driver and Vehicle Standards Agency. The files are very big, so the notebook only downloads a small sample of them.
- The drive and body type of each model come from Wikipedia. The links are in the table.

The official data is published under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
