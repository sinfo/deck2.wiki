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
  meetings: [Meeting],
  sessions: [Session], // @bsdinis
  announcedSpeakers: [Speaker], // #issue 6
  announcedCompanies: [Company], // #issue 6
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
  contact: Contact,
  notifications: [Notification]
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

// participation days will be items, for example

```javascript
{
  name: String,
  items: [{ item: Item, quantity: Number }],
  price: Number,
  vat: Number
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
  imgs: {
    internal: String,
    vectorial: [String]
  },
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
    notes: String,
    subscribers: [Member]
  }],
}
```

## FlightInfo (proposal -> nag @bsdinis)
```javascript
  inbound: Date,
  outbound: Date,
  from: String,
  to: String,
  link: String,
  bought: Boolean,
  cost: Number, // € -> can serve as budget
  notes: String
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
  img: {
    internal: String,
    speaker: String,
    company: String
  },
  participations: [{
    event: Event,
    member: String,
    status: ['SUGGESTED', 'SELECTED', 'APPROVED', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED'],
    communications: [Thread],
    subscribers: [Member],
    feedback: String,
    flights: FlightInfo, // @bsdinis proposal
    guests: [{  // @bsdinis proposal
      name: String,
      flights: FlightInfo
    }],
    room: { // @bsdinis proposal
      type: String,
      cost: Number, // €
      notes: String 
    }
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
  status: ['APPROVED', 'REVIEWED', 'PENDING'],
  subscribers: [Member]
}
```

## Meeting

```javascript
{
  begin: Date,
  end: Date,
  place: String,
  minute: String, // aka ata
  participants: { members: [Member], companyReps: [CompanyRep] }
}
```

## Notification

```javascript
{
  post: Post,
  speaker: Speaker,
  company: Company,
  meeting: Meeting,
  description: String,
  seen: Boolean
}
```

## Session // @bsdinis proposal

talk URL

```javascript
{
  begin: Date,
  end: Date,
  title: String,
  description: String,
  space: String, // @basinis should we create a structure of the spaces ?
  kind: ['TALK', 'PRESENTATION', 'WORKSHOP'],
  company: Company,
  dinamizers: [{
    name: String,
    position: String,
  }],
  speaker: Speaker,
  videoURL: String
}
```