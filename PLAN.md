# Does the type of car matter?

Plan for my final project, written on 26 December 2026, before testing anything. Due 5 January 2027.

I started with a simple question: which car models crash the most? But counting crashes isn't really fair. A Toyota Prius does about three times the miles of a Honda Jazz, so of course it has more chances to crash. So I want to look at crashes per mile, and also at what kind of car it is: front, rear or all-wheel drive, and small car, family car or SUV.

## Data

Everything is for Great Britain, 2021-2025. I looked for data from Bulgaria or the whole EU first but couldn't find what I need. Also, the one from GB is really well structured and has the type of data I need.

- [Police crash records (STATS19)](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data): the model, the driver, whether the car skidded or overturned, the road surface and how badly people were hurt.
- [Registered cars](https://www.gov.uk/government/statistical-data-sets/vehicle-licensing-statistics-data-files): how many of each model are on the road.
- [MOT tests](https://open.data.dvsa.gov.uk/mot-anonymised/index.html), the yearly inspection: odometer readings, which give the miles per year.

None of these say what drive or body type a car has, so I'll make my own table for the 80 or so most common models and note where each answer came from. Some models are sold with different drive types (about half of Tesla Model 3s are all-wheel drive), and those stay out of the drive tests. The table has to be done before I look at any results.

## Hypotheses

In each case the null hypothesis is that there is no difference.

**How often do they crash?**

- H1: Models that are driven more miles a year crash more per car, so the ranking changes once I count miles. (negative binomial regression, Spearman correlation between the two rankings)
- H2: Crashes per mile are different for front, rear and all-wheel drive. (negative binomial regression)

**How do they lose control?**

- H3: Rear-wheel drive cars skid more than front-wheel drive cars, and the gap gets bigger on wet or icy roads. The test is about the gap getting bigger. (logistic regression with an interaction)
- H4: The BMW 1 Series went from rear to front-wheel drive in 2019. Skidding should have dropped more for it than for the Audi A3 and VW Golf, which didn't switch. (difference-in-differences, cars from 2014-2018 against 2020-2025)
- H5: SUVs overturn more often in a crash than other cars. (logistic regression)

**Who gets hurt?**

- H6: SUV drivers are killed or seriously injured less often. (logistic regression)
- H7: Pedestrians hit by an SUV are killed or seriously injured more often. (logistic regression)

H1, H3 and H7 are the main ones. I'll do H3 and H7 first because they only need the crash data, then H1, and then the rest. If I run out of time I'll drop H5, then H6, H4 and H2, and say so in the notebook. I decide that before seeing the result, not after.

## How I'll test them

I'm using a 5% significance level with a Holm correction for seven tests, even if I skip some. With this many crashes almost anything can come out significant, so I care more about the size of the effect and the confidence interval. If there isn't enough data to say anything, that's a result too, and I'll show how big an effect I could have found.

The driver matters as well. Rear-wheel drive often means a BMW, a Mercedes or a sports car, and those have different drivers. For H3 to H7 I'll adjust for driver age and sex, car age, engine size, speed limit and year, plus the pedestrian's age in H7. For H5 to H7 drive type goes in too, since a lot of SUVs are all-wheel drive. For H1 and H2 I can only use the average car age and engine size of each model, because I don't know who drives the cars that didn't crash.

Before writing this I had already seen some 2024 crash totals by model, the overall skid rate and a sample of the mileage data. I haven't compared anything by drive or body type.

## Limitations and risks

- The police only record crashes where someone was hurt, so small bumps are missing.
- About 19% of the crashed cars in 2024 have no model. I need to check if they look different from the rest.
- Cars under 3 years old mostly don't have an MOT yet, so I have no mileage for them. They have to come out of both the crashes and the registrations for H1 and H2, and I still need to check that the registration data lets me do that.
- Model names in the MOT data are messy. I don't know yet how many will match.
- Some groups might be too small, like overturned cars or the newer BMW 1 Series.
- None of this proves that the car caused anything.

