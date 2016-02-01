# Getting Data

Two targets for adding data into the app are included in `manage.py`

### `load_test_data`

`load_test_data` looks for csv's at the following hard coded paths (relative to the project directory):
* `data/testdata/complaints/complaints.csv`
* `data/testdata/uof/uof.csv`
* `data/testdata/ois/ois.csv`
* `data/testdata/denominators/denominators.csv`
* `data/testdata/demographics/demographics.csv`

For each of these it will use the hardcoded column names (e.g. `CITCHARGE_TYPE` here https://github.com/codeforamerica/comport/blob/master/manage.py#L120) to create incidents and load them directly in to the db. **NOTE:** This means that data loaded in this manner bypasses the cleaning steps included in the actual data flow through the `data/` endpoints.
