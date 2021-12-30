A quick overview of the preprocessed data- 

The preprocessed dataset contains additional  5 columns extracted from the **location** column, another 5 columns extracted from **date\_of\_incident** and **duration** columns. **Id** , **Incident\_logo** and  **agency\_logo** columns from the original dataset was discarded.

| **Columns**        | **Description**                           | **Data Type**  |
| ------------------ | ----------------------------------------- | -------------- |
| business   | Name of the business place extracted from location(e.g., JANIE & JACK, DOLLAR GENERAL, etc.)                      | object|
| address | Address where the incident took place (extracted from location)         | object         |
| address\_2              | Extended address where the incident took place (extracted from location)              | object         |
| city | City where the incident occurred (extracted from location). It could also be a town or a country   | object         |
| state    | State where the incident took place (extracted from location) | object         |
| duration\_in\_seconds | Incident duration in seconds (extracted from duration)     | numeric, int|
| day\_name | Name of the day when the incident took place       | object        |
| weekday | The day of the week with Monday=0, Sunday=6.                | object         |
| month_name     | Name of the month (extracted from date)                     | object         |
| time\_of\_the_day  | morning (5AM-11:59AM),  afternoon (12PM-4:59 PM),  evening (5PM-8:59PM),  night (9PM-11:59PM), midnight (12AM-4:59AM)| object |

# Incidents
## Wordcloud
![wc](https://user-images.githubusercontent.com/40615350/147721795-e57911e0-ef62-4ccf-a945-b25d4dc6a922.png)

# Agency
## Wordcloud
![wc](https://user-images.githubusercontent.com/40615350/147721820-7dbcd3d6-ac71-459c-98c5-a1b283db2e69.png)

# Description (Codes)
The codes themselves are defined by each agency, and are typically followed by a number to identify a particular instance of each asset type. A legend is sometimes provided on the agency information page, and following are some common examples:

* B=Battalion 
* BC=Battalion 
* Chief E=Engine 
* CMD=Command 
* CPT=Helicopter 
* C=Crew 
* DZR=Dozer 
* HM=Hazmat 
* ME=Medic Engine 
* MRE=Medic Rescue Engine 
* P=Patrol 
* R=Rescue 
* RE=Rescue Engine 
* SQ=Squad 
* T=Truck 
* U=Utility 
* WT=Water Tender 

Credit: [PulsePoint Wikipedia](https://en.wikipedia.org/wiki/PulsePoint#Incident_Responder_Unit_Codes)

*Note: There is no standard for the identifier abbreviations (E, T, S, BC, RA, PM, etc.), and they can vary significantly from agency to agency.*

Example - [Ventura County Fire Department PulsePoint  Unit  Abbreviations PDF](https://vcfd.org/wp-content/uploads/2020/07/PulsePoint_Unit_Abbreviations.pdf)

To know more, visit - [https://www.pulsepoint.org/unit-status-legend](https://www.pulsepoint.org/unit-status-legend)

# Incident Location
## City

### Geocoding
Issues - 
- **Some cities in different states have the same name**. Examples - `BLOOMINGTON` in `CA` or `IN` state
- **Some cities with the same names appear in two different countries**. examples - 
  * NAPLES - Italy 
  * Columbia - Country in South America
  * Suffolk - UK
  * STAFFORD - UK
  * NORFOLK - UK

Adding city and country names will help to get the appropriate location

### Script

```
from geopy.geocoders import Nominatim # reverse geocoding

geolocator = Nominatim(user_agent='myapplication')



def get_nominatim_geocode(address):
    try:
      location = geolocator.geocode(address)
      return location.raw['lon'], location.raw['lat']
    except Exception as e:
        # print(e)
        return None, None
        
# alternative way: scraping from the website 

# def get_nominatim_geocode(address):
#     url = 'https://nominatim.openstreetmap.org/search/' + urllib.parse.quote(address) + '?format=json'
#     try:
#         response = requests.get(url).json()
#         return response[0]["lon"], response[0]["lat"]
#     except Exception as e:
#         # print(e)
#         return None, None

def get_positionstack_geocode(address):
  BASE_URL = "http://api.positionstack.com/v1/forward?access_key="
  API_KEY = API_KEY_POSITIONSTACK
  
  url = BASE_URL +API_KEY+'&query='+urllib.parse.quote(address)
  try:
      response = requests.get(url).json()
      # print( response["data"][0])
      return response["data"][0]["longitude"], response["data"][0]["latitude"]
  except Exception as e:
      # print(e)
      return None, None

def get_geocode(address):
  long,lat = get_nominatim_geocode(address)
  if long == None:
    return get_positionstack_geocode(address)
  else:
    return long,lat

# example
address = "50TH ST S"

get_geocode(address)
```

```
from tqdm.auto import tqdm  # for notebooks

# Create new `pandas` methods which use `tqdm` progress
# (can use tqdm_gui, optional kwargs, etc.)
tqdm.pandas() # https://stackoverflow.com/a/34365537/11105356

# for Canadian provinces
ca_province_dic = {
    'Newfoundland and Labrador': 'NL',
    'Prince Edward Island': 'PE',
    'Nova Scotia': 'NS',
    'New Brunswick': 'NB',
    'Quebec': 'QC',
    'Ontario': 'ON',
    'Manitoba': 'MB',
    'Saskatchewan': 'SK',
    'Alberta': 'AB',
    'British Columbia': 'BC',
    'Yukon': 'YT',
    'Northwest Territories': 'NT',
    'Nunavut': 'NU',
}

canada_mask = pulse_point_city_df.state.isin([*ca_province_dic.values()])

pulse_point_city_df['location'] = pulse_point_city_df['city'] + ', ' + pulse_point_city_df['state'] 

pulse_point_city_df['location'].loc[canada_mask] = pulse_point_city_df['location'] + ', CANADA'

pulse_point_city_df['location'].loc[~canada_mask] = pulse_point_city_df['location'] + ', USA'


# to verify
# pulse_point_city_df[pulse_point_city_df['location'].str.endswith('USA')]
# pulse_point_city_df[pulse_point_city_df['location'].str.endswith('CANADA')]


# fetch geolocation
%%time
location_df = pulse_point_city_df.location.progress_apply(lambda x:get_geocode(str(x.strip()))).apply(pd.Series)
```