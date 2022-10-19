*it provides the differrent option to save our app data it depends on our specific needs and data requires
* 4 types of storages
* Internal file storage - store the private files(some of things like confidential or private of our app we use it),(eg-when one pdf or image might be used by some other apps also  we should not use the internal storage)
* External file storage- store files on shared external file (these storage is accessible by everyone, obtain READ EXTERNAL STORAGE permission has to get), (we can use the data even we can uninstalled),(and our application is used by other application we can use it)
*shared preferences - store the primitive data in key-value pairs(only little amount of  data to keep then we can go for it and it will be remain with the application until we delete and if we uninstalled it will be gone),(When we need too  store tiny and private & it is not good for storing more than 100 kilobytes).
*database-data in private database(which we used save for future use & we can store any tupe of data & we can get using the queries like update, delete, insert, search),(sqlite is eg, if data content is large to retrieve we can go for it) .
