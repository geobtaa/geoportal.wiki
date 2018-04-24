The B1G Geoportal harvests thumbnails for contributed documents.

## Rake Tasks

* Harvest 
```ruby
# Fresh harvest of everything
RAILS_ENV=production bundle exec rake geoblacklight_sidecar_images:images:precache_all

# Retry unsuccessful and incomplete jobs
RAILS_ENV=production bundle exec rake geoportal:queue_incomplete_states

```

* Monitoring the Harvest

```ruby
# Check Sidecar States
RAILS_ENV=production bundle exec rake geoportal:sidecar_states

# Check Sidekiq Stats
RAILS_ENV=production bundle exec rake geoportal:sidekiq_stats
```

## Manually

```ruby
sc = SolrDocumentSidecar.find_by(:document_id => 'ANT-REF-MS2509-001')
cat = CatalogController.new
resp, doc = cat.fetch(sc.document_id)
is = ImageService.new(doc)
is.send(:image_url) # Shows what URL it want to store
is.store
```