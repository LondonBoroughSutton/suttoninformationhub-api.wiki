The thesaurus is a list of synonyms that is to be used with Elasticsearch, when searching for services.

The backend accepts a CSV to be uploaded where each row contains the synonyms to be used.

### Example
As all rows in a CSV must contain the same number of columns, the system will strip out any blank cells. See the example below for reference:

```csv
run,dash,escape,elope,flee,
help,aid,assist,support,encourage,back
people,persons,,,
```

### Guidance on adding thesaurus entries
- Synonyms should, if at all possible, be only singular words
- If you must use a multiple word synonym, it must appear on a row with only one other synonym. This other synonym can then appear later in the sheet with further synonyms. Example:

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| **1** | old people | elderly | | |
| **2** | elderly | old | elders | pensioner |

- The multi-word synonym must appear in column A, and it’s replacement in column B