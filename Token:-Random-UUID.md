## Contents
   * [Flavors of UUID](#flavors-of-uuid)
   * [Usecases of UUID](#usecases-of-uuid)
   * [Using ${RANDOM.UUID}](#using-randomuuid)
   * [Using ${RANDOM.UUID.FIXED}](#using-randomuuidfixed)
   * [Conclusion](#conclusion)
   * [Available since](#available-since)

Flavors of UUID
===
UUID stands for universally unique identifier.It  represents a 128-bit value.

Usecases of UUID
===
The chance that generated UUIDs will duplicate is almost zero. It is used when you dont want some other system to generate unique identifier for you(primary keys in tables for example),or when dealing with multiple components and afraid of generating non unique ids.UUID can solve above problems.


Using `${RANDOM.UUID}`
===
sample step:



***
```JavaScript

{
      "name": "random_number",
      "url": "/posts",
      "operation": "POST",
      "request": {
        "headers": {
          "Content-Type": "application/json;charset=UTF-8"
        },
        "body": {
          "posts": [
            {
              "title": "title1",
              "body": "${RANDOM.NUMBER}",
              "userId": "${RANDOM.NUMBER}"
            },
            {
              "title": "title2",
              "body": "${RANDOM.NUMBER}",
              "userId": "${RANDOM.NUMBER}"
            }
          ]
        }
      },

      "assertions": {
        "status": 201

      }
    },
```


Using `${RANDOM.UUID.FIXED}`
===
todo

Conclusion
===
todo - Provide the link to a "Hello World" test scenario which an end user can see-in-action ie a working code


Available since
===
V 1.3.19
