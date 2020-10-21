```ruby
json = File.read('./tmp/disclosure_log.json')

data = JSON.parse(json, symbolize_names: true)

requests = data[:published][:request].map do |attributes| 
  Infreemation::Request.new(attributes)
end

requests.each do |request|
  PublishedRequest.create_update_or_destroy_from_api!(request.attributes)
end
```