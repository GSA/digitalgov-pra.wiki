Agency contacts can be added by updating the data file located in `_data/contacts.json`.

The format for adding a new agency is:

```
  {
    "agency": "General Services Administration",
    "short": "GSA",
    "office": "Regulatory Secretariat Division",
    "website": "https://www.gsa.gov/about-us/organization/office-of-governmentwide-policy/office-of-acquisition-policy/governmentwide-acq-policy/regulatory-secretariat-division",
    "phone": "202-501-4755",
    "email": "GSARegSec@gsa.gov",
    "approved": true
  }
```

All fields expect `agency`, `short`, and `approved` are optional, so you can omit any fields that are empty:

```
  {
    "agency": "General Services Administration",
    "short": "GSA",
    "email": "GSARegSec@gsa.gov",
    "approved": true
  }
```

**Note:** The agency contact list will be sorted in alphabetical order automatically when rendered on the page, so the order of contacts in the `_data/contacts.json` file is not important, but may be helpful when editing.