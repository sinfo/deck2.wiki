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
  items: [{ item: Item, available: Number }],
  meetings: [Meeting]
}
```

## Team

```javascript
{
  name: String,
  members: [{
    member: Member, 
    role: ['MEMBER', 'TEAM_LEADER', 'COORDINATOR', 'ADMIN'],
  }],
  meetings: [Meeting]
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
    communications: [Thread],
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
  bio: String,
  notes: String,
  img: String,
  participations: [{
    event: Event,
    member: String,
    status: ['SUGGESTED', 'SELECTED', 'APPROVED', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED'],
    communications: [Thread],
    imgs: {
      speaker: String,
      company: String
    },
    feedback: String
  }]
}
```

## Post

```javascript
{
  member: Member,
  text: String,
  posted: Date,
  updated: Date
}
```

## Thread

```javascript
{
  entry: Post
  meeting: Meeting,
  comments: [Post],
  kind: ['TEMPLATE', 'TO', 'FROM', 'MEETING'],
  status: ['APPROVED', 'REVIEWED', 'PENDING']
}
```

## Meeting

```javascript
{
  begin: Date,
  end: Date,
  place: String,
  minutes: String,
  participants: { members: [Member], companyReps: [CompanyRep] }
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
  thread: Thread,
  subposts: Boolean
}
```