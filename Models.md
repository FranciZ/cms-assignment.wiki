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