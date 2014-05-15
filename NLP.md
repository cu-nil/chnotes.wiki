Data Instruments  
Collect > Process > Analyze > Present

## From MongoDB > NLTK Corpus
```
from pymongo import MongoClient

client = MongoClient()     # open client
client.database_names()    # list database names
db = client.[your_db_name] # grab a database
db.collection_names()      # list collections
col = db.[your_col_name]   # grab a collection
col.find_one()             # examine a document

```



`