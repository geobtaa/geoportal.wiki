Our homepage map visualizes clusters for all the documents in the Geoportal. These centroid values are added to each document by Karen. A rake task regenerates the public centroid.json file for the map to visualize.

`bundle exec rake geoportal:generate_centroids_json`

We also have a cron entry in schedule.rb to regenerate this file nightly.


![Homepage map clusters](https://user-images.githubusercontent.com/69827/80393494-2b2b5500-8876-11ea-97ad-cc10938cb471.png)

