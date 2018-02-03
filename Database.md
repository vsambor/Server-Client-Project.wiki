# Data structure

### User Model

```
const schema = mongoose.Schema({
  email: {
    type: String,
    trim: true,
    lowercase: true,
    unique: true,
    required: i18n.__('error.validation.email.required'),
    match: [/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/, i18n.__('error.validation.email.invalid')]
  },
  password: {
    type: String,
    required: i18n.__('error.validation.password.required'),

    // This doesn't work properly; the check is done on save and because of bcrypt the length becames bigger. (we'll find a solution)
    minlength: [5, i18n.__('error.validation.password.min_length', 5)]
  },
  role: {
    type: String,
    enum: {
      values: RoleEnum,
      message: i18n.__('error.validation.fieldType.enum', RoleEnum.join(', '))
    },
    default: RoleEnum[2]
  },
  profile: {
    firstName: {
      type: String,
      match: [/(.+)/, i18n.__('error.validation.fieldType.string')]
    },
    lastName: { type: String },
    age: {
      type: Number,
      validate: {
        validator: Number.isInteger,
        message: i18n.__('error.validation.fieldType.number')
      },
      min: 0
    },
    nationality: { type: String },
    picture: { type: String }
  },
  vehicles: [{
    type: {
      type: String,
      enum: {
        values: VehicleEnum,
        message: i18n.__('error.validation.fieldType.enum', VehicleEnum.join(', '))
      }
    },
    model: { type: String },
    registrationNumber: { type: String },
    color: { type: String }
  }],
  settings: {
    showNotification: { type: Boolean, default: true },

    // Distance in km.
    alertProximity: { type: Number, default: 10 }
  },
  token: { type: String },
  isActive: { type: Boolean, default: false }
}, { timestamps: {} })
```

### User Example

```
{
    "email": "test@test.com",
    "password": "12345",
    "role": "ADMIN",
    "profile": {
      "firstName": "vasile",
      "lastName": "sambor",
      "age": "25",
      "nationality": "ro",
      "picture": "req.body.profile.picture"
    },
    "vehicles": [{
      "type": "CAR",
      "model": "audi",
      "registrationNumber": "tzk",
      "color": "black"
    }],
    "settings": {
      "showNotification": true,
      "alertProximity": 500
    },
    "isActive": true
  }
```

### Vehicle Model
```
{
    type: {
      type: String,
      enum: {
        values: VehicleEnum,
        message: i18n.__('error.validation.fieldType.enum', VehicleEnum.join(', '))
      }
    },
    model: { type: String },
    registrationNumber: { type: String },
    color: { type: String }
  }
```

### Vehicle Example
```
{
    "type": "MOTO",
    "model": "suzuki",
    "registrationNumber": "228",
    "color": "red"
}
```

### Accident Model

```
const schema = mongoose.Schema({
  lat: {
    type: Number,
    required: i18n.__('error.validation.lat.required')
  },
  lng: {
    type: Number,
    required: i18n.__('error.validation.lng.required')
  },
  date: { type: Date },
  severity: {
    type: Number
  },
  vote: {
    type: Number,
    validate: {
      validator: Number.isInteger,
      message: i18n.__('error.validation.fieldType.number')
    },
    default: 0
  },
  comments: [{
    text: { type: String },
    author: { type: Object },
    createdAt: { type: Date },
    updatedAt: { type: Date }
  }]
}, { timestamps: {} })
```

### Accident Example

```
{
    "lat": 123.332,
    "lng": 12.543,
    "date": "2018-12-12",
    "severity": 3,
    "comments": [{
      "text": "bau bau bau",
      "author": {
          "_id": "5a70686e7515136a1fafb339",
          "updatedAt": "2018-01-30T12:43:26.277Z",
          "createdAt": "2018-01-30T12:43:26.277Z",
          "email": "tziuka@gmail.com",
          "password": "$2a$10$s0BPlPgNaTc/s57qlBqp2uaQlXdTBRZkPOQCrmOHZMb0YHheSc1Oa",
          "__v": 0,
          "isActive": true,
          "settings": {
            "alertProximity": 500,
            "showNotification": true
          },
          "vehicle": {
            "type": "CAR",
            "model": "audi",
            "registrationNumber": "tzk",
            "color": "black"
          },
          "profile": {
            "firstName": "344",
            "lastName": "sambor",
            "age": 25,
            "nationality": "ro",
            "picture": "req.body.profile.picture"
          },
          "role": "ADMIN"
        }
    }],
    "vote": 1
}
```

### Comment Model
```
{
    text: { type: String },
    author: { type: Object },
    createdAt: { type: Date },
    updatedAt: { type: Date }
}
```

### Comment Example
```
{
   "text": "A nice comment",
   "author": {
          "_id": "5a70686e7515136a1fafb339",
          "updatedAt": "2018-01-30T12:43:26.277Z",
          "createdAt": "2018-01-30T12:43:26.277Z",
          "email": "tziuka@gmail.com",
          "password": "$2a$10$s0BPlPgNaTc/s57qlBqp2uaQlXdTBRZkPOQCrmOHZMb0YHheSc1Oa",
          "__v": 0,
          "isActive": true,
          "settings": {
            "alertProximity": 500,
            "showNotification": true
          },
          "vehicle": {
            "type": "CAR",
            "model": "audi",
            "registrationNumber": "tzk",
            "color": "black"
          },
          "profile": {
            "firstName": "344",
            "lastName": "sambor",
            "age": 25,
            "nationality": "ro",
            "picture": "req.body.profile.picture"
          },
          "role": "ADMIN"
        }
 }
```

# DATABASE POPULATE

We have a command which starts our server -> `npm run server-dev`<br>
In oder to populate our database, we should pass some more arguments to the starting command.<br>

Here are all our commands up to now:<br>

* `POPULATE_ACCIDENTS` . (this will run the script which parse the CSV and then place data in the database; by default it has a limit to 100 records) to modify the default limit pdo this `POPULATE_ACCIDENTS=2000`

* `POPULATE_ADMIN` -> this adds an user with role ADMIN <br>
  you can login as: email:  admin@scp.com pass: 12345

* `POPULATE_USER` -> this adds an user with role USER which has already 2 vehicles inside and is active
  you can login as: email:  user@scp.com pass: 12345


> NOTE: nodemon (the thing which restart our server when we do a modification) will restart the server with last arguments we have provided, so pay attention to not duplicate your database records. I recommend to run once your population command (like: `npm run server-dev POPULATE_ACCIDENTS=1000 POPULATE_ADMIN POPULATE_USER`) and then stop the server and restart with your normal `npm run server-dev`



