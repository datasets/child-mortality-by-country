In 1960 one child in four in Bangladesh died before their fifth birthday. Now it is three in a hundred, the same as in the United States in 1960. This dataset gives the death rates of babies and of children under five in 196 countries, by year, back to 1960 where figures exist.

## What stands out

- **What was normal in your grandparents' time is now unknown.** In 1960, 41 of the 131 countries with figures lost at least one child in five. Today no country does.
- **South Korea in 1960 was where Nigeria is now.** About one child in nine died. In South Korea today it is one in 350.
- **In Egypt it was almost one child in three.** Now it is about one in 45.
- **The world's rate has fallen by 60% since 1990,** from 94 deaths per 1,000 births to 37.
- **America has stalled, a long way from the front.** Its rate has been stuck at 6.5 since 2018, and 52 countries and territories now do better, China, Russia and Sri Lanka among them. The European Union is stuck too, but at 3.9.
- **A few places went backwards.** Dominica's rate has almost doubled since 2000. Venezuela's was 17 in 2010 and is 24 now.

## Data

- `data/child-mortality.csv`: one row per country and year.
- `data/child-mortality-regions.csv`: the same for the world, its regions and groups such as high-income countries. The groups overlap, so don't add them up.

## Caveats

- **Many figures are estimates.** Where births and deaths are not all registered, the UN fits a trend to surveys and censuses.
- **A flat line can mean no news.** Venezuela's figure has been the same every year since 2016, and South Sudan's since 2019.
- **War shows up as a jump.** The rate in the West Bank and Gaza went from 14 in 2022 to 42 in 2023.
- **Small countries swing.** In Dominica a handful of deaths moves the rate.
- **Early years have gaps.** Nigeria, China and others have no 1960 figure.

## Source and licence

World Bank, World Development Indicators, series [SH.DYN.MORT](https://data.worldbank.org/indicator/SH.DYN.MORT), [SP.DYN.IMRT.IN](https://data.worldbank.org/indicator/SP.DYN.IMRT.IN), built on the UN Inter-agency Group for Child Mortality Estimation, run by UNICEF with the WHO, the World Bank and the UN Population Division. Licence: [Creative Commons Attribution 4.0](https://datacatalog.worldbank.org/public-licenses#cc-by). We put the series side by side and split countries from groups. The World Bank does not endorse this copy.

See also [life expectancy by country](https://datahub.io/core/life-expectancy-by-country).

## Upkeep

Updated monthly: a job asks the World Bank for new figures and stops if the licence changes or countries go missing. New years arrive about once a year. Figures quoted here and in the chart text are for 2024 unless they say otherwise.
