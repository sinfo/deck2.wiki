## Event

```javascript
{
  name: String,
  begin: Date,
  end: Date,
  themes: [String]
  id: Number, // ex: SINFO 26 has id 26
  teams: [Team],
  packages: [{ template: Package, available: Boolean }], // templates
  items: [{ item: Item, available: Number }]
}
```

## Team

```javascript
{
  name: String,
  members: [{
    member: Member, 
    role: ['MEMBER', 'TEAM_LEADER', 'COORDINATOR', 'ADMIN'],
  }]
}

```

## Member

```javascript
{
  name: String,
  img: String,
  istid: String
  contact: Contact
}
```

## Contact

```javascript
{
  phones: [{
    phone: String,
    valid: Boolean
  }],
  socials: {
    facebook: String,
    skype: String,
    github: String,
    twitter: String,
    linkedin: String
  },
  mails: [{
      mail: String,
      personal: Boolean
      valid: Boolean
  }],
}
```

## Item

```javascript
{
  name: String,
  type: String,
  description: String,
  img: String,
  price: Number // €,
  vat: Number // %
}
```

## Package

```javascript
{
  name: String,
  items: [{ item: Item, quantity: Number }],
  price: Number,
  vat: Number,
  days: Number
}
```

## Billing

```javascript
{
  status: {
    pro_forma: Boolean,
    invoice: Boolean,
    receipt: Boolean,
    payed: Boolean
  },
  employer: CompanyRep,
  value: Number, // €
  invoiceNumber: String,
  emission: Date,
  notes: String
}
```

## CompanyRep

```javascript
{
  name: String,
  contact: Contact
}
```

## Company

```javascript
{
  name: String,
  description: String,
  img: String,
  site: String,
  employers: [CompanyRep],
  billingInfo: {
    name: String,
    address: String,
    tin: String, // tax identification number (NIF)
  }
  participations: [{
    event: Event
    member: Member,
    status: ['SUGGESTED', 'SELECTED', 'ON_HOLD', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED'],
    posts: [Communication],
    billing: Billing,
    package: Package,
    confirmed: Date,
    notes: String
  }],
}
```

## Speaker

```javascript
{
  name: String,
  contact: Contact,
  title: String,
  description: String,
  information: String,
  img: String,
  participations: [{
    event: Event,
    member: String,
    status: ['SUGGESTED', 'SELECTED', 'APPROVED', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED'],
    posts: [Communication],
    imgs: {
      speaker: [{
          img: String,
          public: Boolean
      }],
      company: [{
          img: String,
          public: Boolean
      }],
    },
    feedback: String
  }]
}
```

## Post

```javascript
{
  event: Event,
  member: String,
  text: String,
  posts: [Post],
  posted: Date,
  updated: Date
}
```

## Communication

This is a mongo discriminator from Post, and contains the following extra keys:

```javascript
{
  kind: ['TEMPLATE', 'TO', 'FROM', 'MEETING'],
  status: ['APPROVED', 'REVIEWED', 'PENDING'],
  contact: Contact,
  meeting: Meeting
}
```


## Meeting

```javascript
{
  begin: Date,
  end: Date,
  place: String,
  kind: ['TEAM', 'SINFO', 'COMPANY'],
  participants: [Contact]
}
```

## Notification

```javascript
{
  post: Post,
  member: Member,
  description: String,
  targets: [{
    member: Member,
    seen: Boolean
  }]
  posted: Date
}
```

## Subscription

```javascript
{
  event: Event,
  member: Member,
  post: Communication,
  subposts: Boolean
}
```