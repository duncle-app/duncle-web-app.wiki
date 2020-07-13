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
    phone_number: string; // but display as (XXX)-XXX-XXXX
    extension: string;
    level: string;
    size: number;
    date_next_contact?: string; // todo - ??? or date
    notes?: Notes 1..*
        user.id: string;
        message: string
        date_created: string; // todo - ??? or date
    total_sales?: number;
    last_sale?: number;
    date_last_sale?: string; // todo - ??? or date
    date_updated: string; // todo - ??? or date
    assignedRep: user.first_name;
}
```

```
User Table {
    _id: string;
    _rev: string;
    first_name: string;
    last_name: string;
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

Reference to the MasterDB: https://docs.google.com/spreadsheets/d/1dX9iQwnSj3fp_In-mPyLDKHry5mSe1DdSpvJNV3SvO8/edit#gid=811740251