This page presents a collection of [jq](https://stedolan.github.io/jq/) recipes  that can make data produced by tradegecko-headless more useful.

The following examples all assumes one is working with results of a resource list related export.

# Get all resources created at between a date-time range

Date-time range is assumed to be between `2018-01-01T00:00:00.000Z` and `2018-01-02T11:00:00.000Z`

```
jq '[.[] | select("2018-01-01T00:00:00.000Z" <= .created_at and .created_at < "2018-01-02T11:00:00.000Z")]' products.json > products-created-between.json
```

# Export products JSON as CSV

With a given list of products, export them as a simpler CSV file with links directly to the product page in TradeGecko

```
jq -r ' ["product_id", "created_at", "updated_at", "name", "quantity", "status", "link"], (.[] | [.id, .created_at, .updated_at, .name, .quantity, .status, ("https://go.tradegecko.com/inventory/"+(.id|tostring))]) | @csv ' products.json > products.csv
```

# Create a CSV indicating true or false for a condition where field matches a regular expression

Given a list of images, do the following:

- Filter for images where the filename ends with `_` and at least 8 alpha numeric characters, a `.` and a word for a file extension
- If the `created_at` property is between 1st and 2nd of January, 2018, show `Y`, otherwise show `N`
- Transform the `product_id` to a TradeGecko URL
- Concatenate the fields `base_path` and `file_name` to create the `File` column value

```
jq -r ' ["Image ID", "Created At (UTC)", "Delete?", "Product ID", "Variant ID", "Uploader", "Name", "Position", "Product Link", "File"], (.[] | select(.file_name | test("_[a-fA-F0-9-]{8,}\\.\\w+$")) | [.id, .created_at, if "2018-01-01T00:00:00.000Z" <= .created_at and .created_at < "2018-01-02T11:00:00.000Z" then "Y" else "N" end, .product_id, .variant_id, .uploader_id, .name, .position, ("https://go.tradegecko.com/inventory/"+(.product_id|tostring)+"/images"), (.base_path + "/" + .file_name)]) | @csv ' images.json > images.csv
```