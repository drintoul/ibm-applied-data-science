# IBM Data Science Professional Certificate: Capstone

Geospatial clustering model for restaurant site selection in Florida, built for the IBM Data Science Professional Certificate capstone (Coursera, 2019-2020).

## Question
Where should CoreLife Eatery open new Florida locations? Existing locations were geocoded, then candidate neighbourhoods in Jacksonville, Orlando, South Florida and Tampa Bay were scored against demographic data and nearby venue mix.

## Method
- Geocoded existing CoreLife Eatery locations (`Get_CoreLife_Locations_and_Geocode.ipynb`)
- Pulled neighbourhood demographic data (`Get_Demographic_Data_by_Neighborhood.ipynb`)
- Pulled Foursquare venue data by neighbourhood (`FourSquare_Data_by_Neighborhood.ipynb`)
- Clustered neighbourhoods to find areas resembling successful existing locations
- Mapped candidate sites per metro area (Jacksonville, Orlando, South Florida, Tampa Bay PNGs)
- Full write-up in `Capstone_Blogpost.ipynb` / `Capstone_Blogpost.html`

## Repository contents
- `Project/` capstone notebooks, candidate maps and blog post
- `Coursework/` IBM Data Science Professional Certificate coursework
- `Assignment/` course assignments

## Tools
Python, pandas, scikit-learn clustering, Foursquare API, geocoding, Jupyter.

Author: David Rintoul. Portfolio: https://davidrintoul.info
