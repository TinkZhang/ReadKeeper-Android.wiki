We have several data classes in the project, to represent the different kinds of Book, like `SearchResultBook`, `WishBook` and `ReadingBook`. They are related and different. In Object-oriented programming, it's very helpful if we can draw the UML Class diagram for relationship.

Even there are many online UML drawing tools, but I prefer a local tool. So I chose the PlantUML plugin in Visual Studio Code to do this job. Installation is very easy, just search PlantUML in VS Code plugin, it will tell you everything you need. And there is a well written documentation for PlantUML language. https://plantuml.com/class-diagram 

## Book Class Diagram

[[/images/Book_Data_Class_Diagram.svg|ALT TEXT]]

```
@startuml
skinparam titleBorderRoundCorner 15
skinparam titleBorderThickness 2
skinparam titleBorderColor red
skinparam titleBackgroundColor Aqua-CadetBlue
title ReadKeeper Book Class Diagram
class BookInfo {
    title: String
    imageUrl: String
    author: String
    pages: Int
    rating: Double
    pubYear: Int
}
class TimeInfo {
    addedTime: Timestamp
    editedTime: Timestamp
}
enum ReadingPlatform {
    Paper
    PDF
    Apple_BOOK
    WECHAT
    KINDLE
    GOOGLE
    GENERAL
}
enum PageFormat {
    PAGE
    PERCENTAGE
}
class ReadingRecord {
    startPage: Int
    endPage: Int
    timestamp: Timestamp
}
class ReadingNote {
    note: String
    position: Int
    timestamp: Timestamp
}
interface EditableBook extends Book {
    timeInfo: TimeInfo
    category: String
}

interface Book {
    bookInfo: BookInfo
}
TimeInfo <-- EditableBook
BookInfo <-- Book
ReadingPlatform <-- ReadingBook
PageFormat <-- ReadingBook
ReadingRecord <-- ReadingBook
ReadingNote <-- ReadingBook

class SearchBook implements Book {
    {method} convertToWishBook(): WishBook
    {method} convertToReadingBook(): ReadingBook
}
class ReadingBook implements EditableBook {
    platform: ReadingPlatform
    pageFormat: PageFormat
    records: List<ReadingRecord>
    notes: List<ReadingNote>
    archived: Boolean
}
class WishBook implements EditableBook {
    {method} convertToReadingBook(): ReadingBook
}
@enduml
```






