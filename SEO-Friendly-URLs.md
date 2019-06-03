All artifacts a user creates with Fanray needs to have an SEO-friendly URL, for example

- `https://mysite.blob.core.windows.net/media/blog/2018/08/spring.png`
- `https://www.mysite.com/post/2018/09/30/hello-world`
- `https://www.mysite.com/posts/categorized/technology`
- `https://www.mysite.com/posts/tagged/azure`
- `https://www.mysite.com/posts/2018/10`
- `https://www.mysite.com/feed`

When you write a post or upload an image, in some rare occassions you may post with a duplicate title or upload an image with an existing file name. Fanray handles name collisons by attaching a number at the end of the post slug or file name.

For example, if you were to upload 2 images named `spring.png` during the month of June 2019, the second file would be save as `https://mysite.com/media/blog/2019/06/03/spring-2.png`. And you upload yet another duplicate, that number will keep increasing and you will get `spring-3.png` etc. Notice post and image URLs have timestamp info (year, month, day) to mitigate chances of collison.
