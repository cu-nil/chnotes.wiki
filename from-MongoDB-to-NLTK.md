The MongoDB data model is as follows:

client.database.collection.dictionary[keys: values]

```
from pymongo import MongoClient
import nltk

client = MongoClient()       # open client
client.database_names()      # list database names
db = client.your_db_name     # grab a database
db.collection_names()        # list collections
col = db.your_col_name       # grab a collection
col.find_one()               # examine a document, which is a python dictionary

# iterate over documents, grab all text from a field
# assign to a list for bag of words
bag = []
for doc in col.find():
    bag.append(doc.get('your_key_name'))

    

```



`