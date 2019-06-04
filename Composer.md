Composer is where you write a post. It has 3 parts [Topbar](#topbar), [Sidebar](#sidear) and [Editor](#editor). A post can be either __Published__ or __Draft__, depending on this status the Composer behaves slightly differently.

![](img/Admin-Composer.png)

## Topbar

The Topbar shows a list of buttons that allows you to publish, update, save (autosave), preview and close the post.

### Autosave

The Composer autosaves your work for you after you stop typing for a few seconds (by default 10 seconds). If you continue to type after a short break but before the threshold it won't carry out autosave. When autosaves happens you will see a disabled text `SAVED`.

⚠️ It's only for drafts.  When a published post is being updated, you don't want to autosave it to accidently show the public your unfinished work.  

Note: currently offline support is not there, you need to be online for this to work.

### Save

Under certain conditions by design Autosave will not happen, instead you will see the `save` shows up and you can click on it 

- you make changes to the content of a post that is published (this is just discussed above)
- when you make changes to elements on the sidebar or post title, not in the editor

In these circumstances, you have to click on the save button to save the post.

### Publish / Update

Depending whether the post is published or a draft, you would see a Publish or Update button.  The post title is the only thing that is required, when that is missing the button will be disabled.

## Sidebar

The Sidbar contains post information such as post status, date etc.

### Revert to draft

For quick changes to a published post, you just make your changes and hit Publish. But if you find yourself making lengthy changes, I recommend you Rever the post back to draft, so that autosave can help you save.

### Post Date

You can choose any year, month and date, the time will just be the time you hit Publish. Currently there is no scheduling, if you set a future date it'll just show up with that future date.

💥 Be careful to update a published post's date, it may cause issues with search engines as the URL of a post has _yyyy/mm_ as part of it. 

### Category

When you open the Composer to create a new post, the default category will be selected for you automatically. All posts must have a least one category.  See [[Categories]].

### Tags

You can have zero to many tags. ⚠️ The tag selection comes from a dropdown, but if you enter a brand new tag just hit "tab" to delimit it.

### Slug

Slug is the human friendly URL.  The slug auto generates from Title when it first saves it, it's good practice to make sure it's a value you like.

💥 Be careful to update a published post's slug, it will cause issues with search engines.

### Exerpt

When you set the **Display post in** option to `Excerpt` on the blog settings, the blog will show an excerpt for each post instead of full body.  Category and tag pages by default show excerpts.  If you leave this field blank, the blog will calculate an excerpt from post body for you.

## Editor

Fanray has chosen to CKEditor 5 as editor for its stability, easy of use, good response time and a dedicated team to constantly evolve the product. It has great support for

* __Markdown__: very handy to input heading, list etc.
* __Keyboard Shortcuts__: very useful to get around without leaving your keyboard.
* __Microsft Word__: you can copy and paste content from MS Word directly into the Editor.
* __Table support__: display tabular data is very easy.

### Basic Content

I highly recommend getting familiar with the editor's capabilities, so you can effectively input different contents and become more productive blogging. A few example of useful [Keyboard Shortcuts](https://ckeditor.com/docs/ckeditor5/latest/features/keyboard-support.html),

- Add link to highlighted text: Ctrl + k
- Paste html content without style: Shift + Ctrl + v
- Add new line before an image: Shift + Enter

### Images

Clicking on the image icon on the toolbar will launch the Media Gallery and you can upload and select images to insert, see [[Media Gallery]].

### Limitations and Workarounds

The editor does have limitations, but CKEditor team is actively working on these

- source code block (inline code is supported)
- media elements such as youtube video, tweets etc.

For right now, I provide a [[Shortcodes Plugin]] for you to insert your source code and youtube videos.
