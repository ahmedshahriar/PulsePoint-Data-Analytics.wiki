# Top Incidents by Frequency

Script -
`pulse_point_df.title.value_counts().head(10).reset_index().rename(columns={'title':'total','index':'title'})`

- 'Medical Emergency',
- 'Traffic Collision',
- 'Fire Alarm',
- 'Alarm',
- 'Public Service',
- 'Refuse/Garbage Fire',
- 'Structure Fire',
- 'Mutual Aid',
- 'Lift Assist',
- 'Fire'

## Group By Date & Time

Script - 
```
pulse_point_top_10_df.groupby(["title","day_name", "time_of_the_day"],
                                     as_index=False).count()[['title','day_name', 
                                                              'time_of_the_day',
                                     'agency']].reset_index(drop=True).rename(columns={'date_of_incident':'date',
                                                                                             'agency':'incident_count'})
```
## Utility Plot Function
```
# plotly categorical barplot
def plot_top_incident_by_time(title):
  fig = px.bar(top_10_time_df[top_10_time_df.title.str.strip()==title], 
        x="day_name", 
        y="incident_count", 
        color="time_of_the_day", 
        barmode="group",
        labels={'day_name':'Day', 
                'incident_count': 'Incident Count',
                'time_of_the_day': ''},
        title=f"{title} by Time of The Day",
        ).for_each_trace(lambda t: t.update(name=t.name.replace("=","")))
  # remove '=' sign from color
  # https://github.com/plotly/plotly_express/issues/36
  fig.show()


# seaborn alternative

# def plot_top_incident_by_time(title):
#   g=sns.catplot(data=top_10_time_df[top_10_time_df.title.str.strip()==title], 
#                 x="time_of_the_day",
#                 y='incident_count', 
#                 col='day_name',
#                 kind='bar', 
#                 height=6,
#                 col_wrap=4,)

#   for ax in g.axes.flatten():
#       ax.tick_params(labelbottom=True)

#   g.set_ylabels('Incident count')
#   g.set_axis_labels('Time of the Day')
#   g.set_titles("{col_name}")
#   # g.despine(left=True)
#   # plt.suptitle('Incident By Time')
#   plt.show()
```

## Medical Emergency
![Medical Emergency](https://user-images.githubusercontent.com/40615350/147728850-eebeda28-de80-4560-a37f-79653d58385e.png)

## Traffic Collision
![Traffic Collision](https://user-images.githubusercontent.com/40615350/147728818-8942cbf3-283b-4069-afa1-137597cbe114.png)

## Fire Alarm
![Fire Alarm](https://user-images.githubusercontent.com/40615350/147740574-90ef6bb9-925c-4faf-83a8-4f2f187a58a2.png)

## Alarm
![Alarm](https://user-images.githubusercontent.com/40615350/147728771-653aa814-46fa-4710-a82c-f46565c6c1db.png)

## Public Service
![Public Service](https://user-images.githubusercontent.com/40615350/147728770-0c103722-de04-477b-8697-358abd7c460d.png)

## Refuse/Garbage Fire
![Refuse Garbage Fire](https://user-images.githubusercontent.com/40615350/147728768-872bb009-dbe1-4160-8f98-28d837bd03a5.png)

## Structure Fire
![Structure Fire](https://user-images.githubusercontent.com/40615350/147728766-0e6dd2a3-5fa8-4e5b-b6b2-5ec3b302338c.png)

## Mutual Aid
![Mutual Aid](https://user-images.githubusercontent.com/40615350/147728764-b231d887-d4e5-449e-a48f-3fcb02dd810e.png)

## Lift Assist
![Lift Assist](https://user-images.githubusercontent.com/40615350/147728763-375d2f48-44c5-40e2-9a34-1f98b1411e5e.png)

## Fire
![Fire](https://user-images.githubusercontent.com/40615350/147728760-f7a618e8-083e-40ce-828a-139989f1fdaf.png)