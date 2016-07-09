# Offline First

## A few [Tar Heel Reader](http://tarheelreader.org) stats

* About 50k books.
* Average length is 10 pages.
* A typical book is 1 megabyte with pictures.
* Used in 200 countries in 20 languages.
* Users (mostly kids) read about 1.2 million books per year. 

## How should it work?

### Initial open

* First-time visitors and returning visitors without cached books should see the [landing page](http://tarheelreader.org) explaining the purpose of the site and access methods.
* Returning visitors with cached books should see the [Find](http://tarheelreader.org/find/) or [Favorites](http://tarheelreader.org/favorites/?voice=silent&pageColor=fff&textColor=000&fpage=1&favorites=156516,156511,155046) page with only cached books shown. This will give us instant startup and a consistent experience online or off. **How to signal that these are not the most current?**
    * Maybe a button appears offering to Refresh?
    * Maybe an icon appears to show you're only seeing local books?
* Online visitors can click Search to update the Find page with the most recent books from the site.

### As they read

* Reading a book all the way through will cache it.
* Adding a book to Favorites should cache it but on a poor connection caching the typical 10 pictures could take a while if you haven't read the book. You likely wouldn't make a favorite of a book you haven't read but I could see a teacher wanting to grab several quickly before running to class.
  * **Should we cache it in the background?**
  * **How does the user know that caching is complete so they can be sure they have them?**
* Only complete books are cached.
* A counter is kept of how many times the book has been read since we last synced the count online; when online, any un-synced counts are updated.
* Likewise the readers book ratings are synced when next online.
* **What cache replacement strategy?**
  * Favorites should get priority.
  * It seems to me that LRU is the least surprising though possibly it should be modified by total read count?
  * What to do when all Favorites don't fit?

### When they search

* Respond first with local books that match the criteria.
* Attempt to contact the site and add any results.
* Rely on normal browser caching to handle the thumbnails that come with search results.