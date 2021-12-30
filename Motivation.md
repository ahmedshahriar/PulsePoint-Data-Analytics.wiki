# Background

**[PulsePoint](https://www.pulsepoint.org)** is a **911-connected mobile** app that allows users to view and receive alerts on calls being responded to by **fire departments and emergency medical services**. The app's main feature, and where its name comes from, is that it sends alerts to users at the same time that dispatchers are sending the call to emergency crews. The goal is to increase the possibility that a victim in cardiac arrest will receive cardiopulmonary resuscitation (CPR) quickly. The app uses the current location of a user and will alert them if someone in their vicinity is in need of CPR. The app, which interfaces with the local government public safety answering point, will send notifications to users only if the victim is in a public place and only to users that are in the immediate vicinity of the emergency. - [Wikipedia](https://en.wikipedia.org/wiki/PulsePoint)

Pulsepoint logs of the incidents can be used to identify the local pattern of emergencies which is helpful for local businesses as well as emergency agencies to stay alert and take precautions that, in the long term ensure the social well-being of the people.

# Data Collection

The dataset was collected via web scraping using python libraries. The logs were collected from **2021-05-02** to present

Dataset Source 
* [kaggle dataset](https://www.kaggle.com/ahmedshahriarsakib/pulsepoint-respond-local-threats-and-emergency)

PulsePoint Respond Mobile APP UI (visual inspection of the data) : 

![PulsePoint Mobile APP UI](https://user-images.githubusercontent.com/40615350/145330164-98421295-1b06-4b61-bb95-75437415a0d2.png)


# Metadata Summary

| **Columns**        | **Description**                           | **Data Type**  |
| ------------------ | ----------------------------------------- | -------------- |
| id                 | Contains record id                        | numeric, int   |
| type               | Incident type (recent or active)          | object         |
| title              | Title of the incident (e.g., Medical Emergency, Fire)              | object         |
| agency             | Agency name (e.g., fire departments, emergency medical services)                              | object         |
| location           | Location where the incident took place   | object         |
| timestamp\_time    | Time when the incident record was logged | object         |
| date\_of\_incident | Date when the incident record was logged     | datetime       |
| description        | Emergency code description (e.g., **E53** - refers to **Fire Engine Truck** )       | object         |
| duration           | Duration of the incident                  | object         |
| Incident\_logo     | Logo of the incident                      | object         |
| agency\_logo       | Logo of the agency                        | object         |

