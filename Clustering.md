# Preprocess
## Filter Data

- "timestamp_time" was replaced with "time_of_the_day" feature
- "date_of_incident" was replaced with "week_day", "day_name" and "month_name"
- "business" and "address_2" has lots of null values, hence those features were removed
- "duration" was converted to numerical value and replaced with "duration_in_seconds"

## Scaling
```
def scaling_df(df):
  X_cluster = df.copy()
  object_cols = df.columns[df.dtypes == object].to_list()
  label_enc=LabelEncoder()
  for i in object_cols:
      X_cluster[i]=X_cluster[[i]].apply(label_enc.fit_transform)
  
  scaler = MinMaxScaler()
  scaler.fit(X_cluster)
  X_cluster_scaled = pd.DataFrame(scaler.transform(X_cluster),columns= X_cluster.columns)
  return X_cluster_scaled
```
# PCA
![PCA](https://user-images.githubusercontent.com/40615350/147725977-7f52bc24-0b66-4a64-b6a7-17324cb30c45.png)

## Script

```
def pulse_point_pca(X_data, n_components):
  pca = PCA(n_components=n_components)

  fit_pca = pca.fit(X_data)
 
  print("Variance Explained with {0} components ".format(n_components),
        round(sum(fit_pca.explained_variance_ratio_),2))

  return fit_pca, fit_pca.transform(X_data)

pca_full, pulsepoint_data_full = pulse_point_pca(X_cluster_scaled, X_cluster_scaled.shape[1])

# plot PCA
plt.plot(np.cumsum(pca_full.explained_variance_ratio_))
plt.title("Proportion of PCA variance\nexplained by number of components")
plt.xlabel("Number of components")
plt.ylabel("Proportion of variance explained");
```

# Clustering

## Agency Engagement Vs Incident Duration by City

![Agency Engagement Vs Incident Duration by City](https://user-images.githubusercontent.com/40615350/147726050-c8b77974-9b7a-4d30-bde5-873cde1d02b9.png)

The `agency_count` (number of agency engagement) and `duration_hr` (duration in hour) has a positive linear relationship.
**Higher Duration of Incidents indicates more agency engagement in a city**

### Clustering States By Duration

`X = pulse_point_state_duration_df[['total_agency_engagement', 'total_duration_hr']].values`
