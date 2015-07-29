BBThumbnail is a library that provides thumbnail generation for local and remote URLs. The library is available on iOS and OSX.

BBThumbnailGenerator can cache generated thumbnails on disk and in memory.

The generateThumbnailForURL: family of methods in BBThumbnailGenerator form the backbone of the library. All of the generation methods return an object that can be used to cancel the thumbnail generation if it is no longer needed.

Supported local UTIs and file extensions:

- kUTTypeImage
- kUTTypeMovie
- kUTTypePDF
- kUTTypeRTF
- kUTTypeRTFD
- kUTTypePlainText
- kUTTypeCommaSeparatedText
- kUTTypeHTML
- doc, docx, xls, xlsx, ppt, pptx

Supported remote URL schemes and domains:

- http and https
- youtube (requires setting `youTubeAPIKey` on BBThumbnailGenerator)
- vimeo