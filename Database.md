## AdvertisingItem

```javascript
{
  name: String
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

## Company

```javascript
{
  name: String,
  description: String,
  img: String,
  site: String,
  contacts: [Contact],
  posts: [MainPost],
  participations: [{
    event: Event
    member: String,
    status: [ 'SUGGESTED', 'SELECTED', 'APPROVED', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED' ]
    billing: Billing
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