The thesaurus is a list of synonyms that is to be used with Elasticsearch, when searching for services.

The backend accepts a CSV to be uploaded where each row contains the synonyms to be used.

### Example
As all rows in a CSV must contain the same number of columns, the system will strip out any blank cells.

```csv
run,dash,escape,elope,flee,
help,aid,assist,support,encourage,back
people,persons,,,
```