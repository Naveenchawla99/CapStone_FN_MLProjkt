# Spain day-ahead electricity demand: can ML improve the TSO forecast?



Data
---

*Hourly energy demand generation and weather*, Kaggle (nicholasjhana):
https://www.kaggle.com/nicholasjhana/energy-consumption-generation-prices-and-weather
Original sources: ENTSO-E, Red Eléctrica de España, OpenWeather.
Licence: CC0 (confirm on the Kaggle page).

## Run

&#x20;   pip install -r requirements.txt
    jupyter nbconvert --to notebook --execute capstone.ipynb --output executed.ipynb


The notebook downloads the data with `kagglehub`. Alternatively, put
`energy\_dataset.csv` and `weather\_features.csv` in a `data/` folder.
If Kaggle asks you to log in, use your own API token and never commit it.

Seeds are set to 42. The 2018 test set is scored only when `RUN\_TEST = True`.

