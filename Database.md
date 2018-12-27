## Event

```javascript
{
  name: String,
  begin: Date,
  end: Date,
  themes: [String]
}
```

## Contact

```javascript
{
  name: String,
  phones: [{
    phone: String,
    valid: Boolean
  }],
  socials: {
    facebook: String,
    skype: String,
    github: String,
    twitter: String
  },
  mails: {
    sinfo: String,
    ist: String,
    personal: {
      mail: String,
      valid: Boolean
    },
    professional: {
      mail: String,
      valid: Boolean
    }
  }
}
```

## Team

```javascript
{
  event: Event,
  name: String
}
```

## Member

```javascript
{
  name: String,
  img: String,
  participations: [{
    event: Event,
    role: ['MEMBER', 'TEAM_LEADER', 'COORDINATOR', 'ADMIN'],
    team: Team
  }],
  contact: Contact,
  auth: String
}
```

## AdvertisingItem

```javascript
{
  name: String,
  description: String,
  img: String,
  price: Number // €
}
```

## PackageTemplate

```javascript
{
  name: String,
  advertising: {
    items: [{
      item: AdvertisingItem,
      size: String
    }],
    package: ['min', 'med', 'max', 'exclusive', 'partnership']
  },
  price: Number,
  curricula: Boolean,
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
  info: {
    name: String,
    contact: Contact,
    address: String,
    tin: String, // tax identification number (NIF)
    value: Number, // €
    invoiceNumber: String,
    emission: Date,
    notes: String
  }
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

## Company

```javascript
{
  name: String,
  description: String,
  img: String,
  site: String,
  contacts: [Contact],
  participations: [{
    event: Event
    member: String,
    status: ['SUGGESTED', 'SELECTED', 'APPROVED', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED'],
    posts: [Communication],
    billing: Billing,
    package: {
      advertising: {
        items: [{
              item: AdvertisingItem,
              size: String
        }],
        package: ['min', 'med', 'max', 'exclusive', 'partnership']
      },
      price: Number, // €
      curricula: Boolean,
      days: Number,
      confirmation: Date,
      notes: String
    }
  }],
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

## Speaker

```javascript
{
  name: String,
  contacts: [Contact],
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