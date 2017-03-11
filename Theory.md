Each YouTube video has 4 associated images. They are predictably named as follows:

* http(s)://img.youtube.com/vi/<youtube-video-id>/0.jpg
* http(s)://img.youtube.com/vi/<youtube-video-id>/1.jpg
* http(s)://img.youtube.com/vi/<youtube-video-id>/2.jpg
* http(s)://img.youtube.com/vi/<youtube-video-id>/3.jpg

The first one in the list is a full-size image, and others are thumbnails of three randomly chosen video frames.
The first image can be either a custom image, or one of the aforementioned video frames. It’s for the uploader to decide.

In addition to those 4 images, YouTube generates and stores several versions of the first image (`0.jpg`), each of a different resolution and quality. The names are pretty much self-explanatory:

* http(s)://img.youtube.com/vi/<youtube-video-id>/default.jpg
* http(s)://img.youtube.com/vi/<youtube-video-id>/hqdefault.jpg
* http(s)://img.youtube.com/vi/<youtube-video-id>/mqdefault.jpg
* http(s)://img.youtube.com/vi/<youtube-video-id>/sddefault.jpg
* http(s)://img.youtube.com/vi/<youtube-video-id>/maxresdefault.jpg

`maxresdefault.jpg` is usually of the greatest quality, but isn’t always available.

Additionally, the slightly shorter hostnames:

* i.ytimg.com
* i1.ytimg.com
* i2.ytimg.com
* i3.ytimg.com
* i4.ytimg.com
* s.ytimg.com

work in place of `img.youtube.com` in all of the URLs.