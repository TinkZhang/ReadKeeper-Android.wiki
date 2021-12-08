# 1. What's DataStore?
The definition of DataStore from Google's documentation:
> Jetpack DataStore is a data storage solution that allows you to store key-value pairs or typed objects with protocol buffers. DataStore uses Kotlin coroutines and Flow to store data asynchronously, consistently, and transactionally.


Let's digest this definition a little bit.

1. DataStore is part of Jetpack, which is a set of toolings Google invent for Modern Android Development.
2. DataStore is a storage solution. And it can store both key-value pairs and typed objects. For key-value pairs, the old solution is SharedPreference, which we use to store users settings and other **simple** data, like Int or String. Now we have DataStore to do that and I think SharedPreference will be deprecated in the future. We call it Preferences DataStore for key-value pairs storage.
3. And DataStore can also be used to store typed objects, or custom classes. But it's not a replacement for Room or Database. It should be used in the scenario that's between simple data and database. And for typed objects, it used **Protocol buffers**. OK, that's a new terminology for Android developers. "Protocol buffers are Google's language-neutral, platform-neutral, extensible mechanism for serializing structured data – think XML, but smaller, faster, and simpler. You define how you want your data to be structured once, then you can use special generated source code to easily write and read your structured data to and from a variety of data streams and using a variety of languages." We call it Proto DataStore for typed objects storage.So from my understanding, _Preferences DataStore and Proto DataStore are more like two different SDKs_. You can see that when we use them.
4. DataStore uses Kotlin coroutines and Flow to store data, so we need put the store code in a coroutine scope and when we read the value, the type is Flow. The benefit is things happen asynchronously, so better performance for App.

# 2. Implement Preference DataStore
### Add dependencies
```
dependencies {
    implementation("androidx.datastore:datastore-preferences:1.0.0")
}
```
### Write
```
// To get context within a composable
val context = LocalContext.current
// To get coroutineScope within a composable
val coroutineScope = rememberCoroutineScope()

coroutineScope.launche {
    context.dataStore.edit {
        it[KEY] = VAULE
    }
}
```
### Read
```
val valueFlow: Flow<String> = context.dataStore.data.map {
    it[KEY] ?: ""
}
val value: String by valueFlow.collectAsState("")
```
### Supported Types
* Int
* Double
* String
* Boolean
* Float
* Long
* Set<String>
