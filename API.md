# API
API's stands for "Application Programming Interface".

An API is mediator which allows communication between two different applications. So through the usage of an API a developer is able to send a request to a different application who in turn responses with whatever the developer asked for. API's allow developers to work smarter and more effecient as there are many API who help create more advanced functionality. These API are especially useful due to their reusability.

## My choice of API
My first API I am going to use is [Drag and Drop](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API/File_drag_and_drop) for files. This is web API and is also a very good example of progressive enhancement because the user would be able to upload files through a button by default, but is also able to drag the file from the user his file explorer/finder and drop it on the application for upload.

The functionality consists of two seperate API's to be exact, one is the DataTransfer API and the other are the DataTransferItem and DataTransferItemList interfaces (the item and itemlist count as one API). 

Then I thought it was an cool idea to also make some kind of previewer of the images that are getting uploaded for a better user experience. For that I have made use of the [FileReader](https://developer.mozilla.org/en-US/docs/Web/API/FileReader?retiredLocale=nl) web API this API can read the contents of files, which I then can apply as a background image to a created element. 

As for the public API I decided to persuade fellow students to watch anime so I decided to use [Anime-chan](https://github.com/RocktimSaikia/anime-chan). This API prints out random anime quotes that will trigger the curious in the students that will make them search for the anime.