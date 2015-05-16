## URL Endpoints used by ColumnFilters

Endpoint | Request Type | Expected Payload | Description
--- | --- | --- | ---
`/columnfilters/data` | POST | DataTablesRequest | Uses the request object to collect all the rows for the data table. If any column filters are passed in the request object then they should be parsed and used to limit the results according to the type and value of the filter.
`/columnfilters` | GET | String | Uses the request parameter as the identifier for which set of column filters to get. This is for the "Fetch" method used by Backbone.Sync. It is only used if you enable filter sets.
`/columnfilters` | POST | FilterSet | Uses the POST parameter to save the current column filters to a FilterSet object. This is for the "Create" method of Backbone.Sync.
`/columnfilters/{id}` | GET | Integer | Uses the passed parameter to retrieve a single instance of a FilterSet object. This is for the "Read" method of Backbone.Sync.
`/columnfilters/{id}` | PUT | Integer, FilterSet | Uses the passed identifier to save (update) the FilterSet. This is the "Update" method for Backbone.Sync.
`/columnfilters/{id}` | DELETE | Integer | Uses the passed identifier to remove a FilterSet from the data storage. This is the "Delete" method for Backbone.Sync

## ColumnFilters and DataTables Objects
Listed below are objects used by both DataTables and ColumnFilters in transferring data to and from the server.


### DataTablesRequest
This object is really a collection of request parameters sent to the DataTables web service handler. See [http://datatables.net/manual/server-side](http://datatables.net/manual/server-side) for information about the DataTables properties of this object.
The ColumnFilters properties is kept as a separate property in order to allow the DataTables properties to change and not break the ColumnFilters functionality. It also allows flexibility in what filters are sent to the server, e.g. you can add filters that are not linked to any column in the data table.

Property | Type | Description 
--- | --- | --- 
draw | Integer | Draw counter. This is used by DataTables to ensure that the Ajax returns from server-side processing requests are drawn in sequence by DataTables (Ajax requests are asynchronous and thus can return out of sequence). This is used as part of the draw return parameter.
start | Integer | Paging first record indicator. This is the start point in the current data set (0 index based - i.e. 0 is the first record).
length | Integer | Number of records that the table can display in the current draw. It is expected that the number of records returned will be equal to this number, unless the server has fewer records to return. Note that this can be -1 to indicate that all records should be returned.
search | HashMap&lt;String, Object&gt; | Global search value. To be applied to all columns which have searchable as true.
order | Array<HashMap&lt;String, Object&gt;&gt; | An array defining how many columns are being ordered upon - i.e. if the array length is 1, then a single column sort is being performed, otherwise a multi-column sort is being performed.
columns | Array<HashMap&lt;String, Object&gt;&gt; | an array defining all columns in the table
table | String | This identifies what table the data belongs to.
columnfilters | Array<Filter> | This array holds all the filters to be applied.