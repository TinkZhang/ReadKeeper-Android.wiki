# Story
I need add a list of quotes in my App, and want to display a random one on the homepage. I search the list from Internet and it has 100 items. Storing them in strings.xml or code is not good for large content. So I tried to store it in database and query the database.

# Solution
## 1. Add Room dependency
https://developer.android.com/training/data-storage/room#setup
## 2. Create the classes need by Room
* Entity
* Dao
* Database

```
@Entity
data class Quote(
    @PrimaryKey val uid: Int,
    @ColumnInfo val quote: String,
    @ColumnInfo val author: String?,
)

@Dao
interface QuoteDao {
    @Query("SELECT * FROM Quote WHERE uid == :id")
    fun getQuote(id: Int): Flow<Quote>
}

@Database(entities = [Quote::class], version = 1)
abstract class QuoteDatabase : RoomDatabase() {
    abstract fun quoteDao(): QuoteDao
}
```
## 3. Create assets folder and put in quote.db
`app/src/main/assets/quote.db`

## 4. Prepopulate the database in builder
```
    private val db = Room
        .databaseBuilder(context, QuoteDatabase::class.java, "quote-database")
        .createFromAsset("quote.db")
        .build()
```

# How to generate the .db file?
## 1.CSV file 
[The quote I found](https://bookroo.com/blog/the-100-best-quotes-about-reading) is text, so we need to prepare a csv file to contain the data.
```
“A reader lives a thousand lives before he dies . . . The man who never reads lives only one.” - George R.R. Martin
```
I need break it into two part, the quote text and the author. 

I use Google Sheet for that, 
```
=LEFT(A2, SEARCH(" - ", A2)-1)
=RIGHT(A2, LEN(A2) - SEARCH(" - ", A2) - 2)
```
Then save the file as csv file.
## 2.Prepare the empty DB
Run the App, then find the db file in Device File Explorer, `/data/data/com.github.tinkzhang.readkeeper/databases`, and save it to Mac.
## 3. Import the csv file
Open the .db file by DB Browser for SQLite, then import the csv into the database as a new table. We need to delete the old table. 
## 4. Export the new DB


***

[PR for this ticket ](https://github.com/TinkZhang/ReadKeeper-Android/pull/76/files)