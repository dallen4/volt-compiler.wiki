Here we will discuss the details, semantics, and syntactic rules of the volt syntax. Throughout this page, we will be referring to an example of the volt syntax which can be found at `./test.vlt` in the repo, but also at the bottom of this page under [Syntax Example](#syntax-example).

## Keywords
### Match Cases & Equivalents
**wildcard**

`match /chatRooms/{chatRoom}`

**recursive wildcard**

`match /chatRooms/{chatRoom=**}`

**document id**

`match /chatRooms/75843750`

### Volt Access States
`public`

`protected`

`restricted`

`private`

`none`

### Document Variables
`required` and `optional`
 * *default*: optional


`static` and `dynamic`
 * *default*: dynamic


## Syntax Example
```
// declare database/bucket from firestore/storage
use testDB in firestore;

// define rules for certain collection
collection chatRooms {

    read: restricted(members);
    // write: private;
    create: protected;
    update: private to author;
    delete: private to author;

    required static string creator;
    required list members;

    // define rules for specific user document
    document jfdksa4h320n0 {
        ...
    }

    // define rules for subcollection within user documents
    collection messages {

        read: restricted(members in chatRoom);
        create: restricted(members in chatRoom);
        update: private to author;
        delete: private to author;
        
        required static timestamp dateCreated;
        required timestamp lastUpdated;
        required static string author;
        required string message;
        list mentions;
        
    }

}
```