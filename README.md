# Does the type of car matter?

Data Science project on car crashes in Great Britain, 2021-2025. It asks whether the type of car (front, rear or all-wheel drive, and small car, family car or SUV) makes a difference to how often cars crash, how they lose control and who gets hurt.

- [car_types_and_crashes.ipynb](car_types_and_crashes.ipynb): the project, with all the code, tests and results
- [PLAN.md](PLAN.md): the hypotheses, written before any results were calculated
- [data/car_types.csv](data/car_types.csv): the drive and body type of 83 car models, with sources
- [data/extra_rear_models.csv](data/extra_rear_models.csv): more rear-wheel drive models, used in an extra check for H3

## How to run it

You need Python 3.10 or newer and about 600 MB of free disk space for the data.

```bash
git clone https://github.com/Mitkin90/car-types-and-crashes.git
cd car-types-and-crashes
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab car_types_and_crashes.ipynb
```

On Windows, use `python` instead of `python3`, and `.venv\Scripts\activate` instead of the `source` line.

Then choose **Run > Run All Cells**. The notebook downloads the data by itself the first time (about 430 MB), which can take a few minutes. In VS Code, choose the `.venv` kernel first.

## Data

The crash and registration data are published by the UK Department for Transport, and the MOT test results by the Driver and Vehicle Standards Agency, both under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). The MOT files are very big, so the notebook only downloads a small sample of them.
