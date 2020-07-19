# JSON Structure for database
```
Library Table {
    _id: string;
    _rev?: string;
    libraryName: string;
    librarian: string;
    assistant: string;
    street: string;
    district: string;
    city: string;
    county: string;
    state: string; // default to WI
    zip: number;
    email: string;
    phoneNumber: string; // but display as (XXX)-XXX-XXXX
    extension: string;
    level: string;
    size: number;
    dateNextContact?: string; // todo - ??? or date
    notes?: Notes 1..*
    user._id: string;
    message: string
    dateCreated: string; // todo - ??? or date
    totalSales?: number;
    lastSale?: number;
    dateLastSale?: string; // todo - ??? or date
    dateUpdated: string; // todo - ??? or date
    assignedRep: user.first_name;
}
```

```
User Table {
    _id: string;
    _rev: string;
    first_name: string;
    last_name: string;
    password: string;
    email: string;
    date_created: string;
    date_updated: string;
    role: admin | user; (both are strings)
}
```

A `role` can be either:
```
1. admin: string;
2. user: string;
```

A `note` structure:
```
id: number;
message: string;
dateCreated: string;
author: string;
```

Reference to the MasterDB: https://docs.google.com/spreadsheets/d/1dX9iQwnSj3fp_In-mPyLDKHry5mSe1DdSpvJNV3SvO8/edit#gid=811740251