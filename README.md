# BookLog 📚

<img src="booklog.png" width="128" alt="BookLog logo">

An Android app for keeping track of the books you own – and the ones you'd like to own.

Point your phone's camera at the barcode on the back of a book and BookLog adds it to your collection, complete with the cover, the author and a short description. No typing needed.

## What you can do

- **Scan to add** – scan a book's barcode and it's added in seconds.
- **Search to add** – no barcode? Search by title or author instead.
- **Browse your library** – a tidy, scrollable list of your books with their covers, plus an A–Z index to jump through quickly.
- **Find a book fast** – search your collection or filter it by author.
- **Read the details** – tap any book to see its full description.
- **Keep a wishlist** – mark books you want but don't have yet, and flip between your collection and your wishlist with one tap.
- **Works offline** – your library lives on your phone, so you can browse it anywhere.

## Nice touches

- **Gets better on its own** – every so often the app quietly looks for a sharper cover or a fuller description and updates your books for you.
- **Knows about pen names** – authors who write under more than one name are kept together, so your shelves stay tidy.

Book details come from Google Books and Open Library.

## How it's built

- **Language:** Kotlin, native Android.
- **Barcode scanning:** **CameraX** for the camera, with **Google ML Kit** reading the barcode.
- **Book information:** fetched from the **Google Books** and **Open Library** APIs using **Retrofit**.
- **Saving your library:** stored on the phone in a **Room** database, so it works offline.
- **Cover images:** loaded and cached with **Glide**.
- **Background updates:** **WorkManager** runs the automatic improvement check every 12 hours.

## Running it yourself

You'll need **Android Studio**, **JDK 17**, and a phone or emulator on **Android 7.0 (API 24)** or newer.

1. Clone the repo and open it in Android Studio.
2. *(Optional)* Add a Google Books API key to `local.properties` so lookups aren't rate-limited:
   ```
   google.books.api.key=YOUR_KEY
   ```
3. Press **Run**.

Tests live in `app/src/test` and can be run from Android Studio or with `./gradlew test`.
