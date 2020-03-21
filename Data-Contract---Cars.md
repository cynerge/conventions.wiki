**Data Object:**
```javascript
car: {
  make: 'Ford',
  model: 'Taurus',
  color: 'Brown',
  miles: 73234,
  year: 1988
}
```

***

**Endpoints:**

**GET** /cars
```javascript
cars: [{
  make: 'Ford',
  model: 'Taurus',
  color: 'Brown',
  miles: 72342,
  year: 1988
}, {
  make: 'Mitsubishi',
  model: 'Eclipse',
  color: 'White',
  miles: 23322,
  year: 1995
}]
```

***

**GET** /car/:id
```javascript
car: {
  make: 'Ford',
  model: 'Taurus',
  color: 'Brown',
  miles: 73234,
  year: 1988
}
```

***

**DELETE** /car/:id
```javascript> 
message: 'The car has been deleted.'
```