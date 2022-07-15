Can generate a CSV of the number of requests delivered successfully per year/month by running:

```ruby
dates = Submission.delivered_successfully.order(:updated_at).pluck(:updated_at)
grouped_dates = dates.inject(Hash.new(0)) do |m, d|
  m[d.strftime("%Y-%m")] += 1
  m
end

grouped_dates.each { |k,v| puts "#{k}, #{v}" }
```

If you want to filter for a given case management system, this currently has to be done by looking at the reference format:
```ruby
Submission.where("reference LIKE 'FOI-%'") # Infreemation
Submission.where.not("reference LIKE 'FOI-%'") # Not Infreemation - so iCasework as that the only other system we integrate with
```