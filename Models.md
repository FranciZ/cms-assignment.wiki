# Document Models

### Article

```javascript
{
    title        : String,
    body         : String,
    imageUrls    : [String],
    author       : String,
    dateCreated  : { type:Date, default: Date.now },
    tags         : [String]
}
```

### Project

```javascript
{
    title        : String,
    body         : String,
    imageUrls    : [String],
    link         : String,
    status       : { type:Boolean, default: false },
    author       : String,
    dateCreated  : { type:Date, default: Date.now },
    tags         : [String]
}
```