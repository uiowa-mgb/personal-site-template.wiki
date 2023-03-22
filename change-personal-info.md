You are almost surely going to want to change the personal info. Unless you
happen to be Pythagoras of Samos. All of this configuration can be found inside
`config.toml`. Most of these field should be pretty obvious what they do so we
will only point out a couple of them.

- `baseURL`: This is the address of your website, it should point to your actual website.
- `title`: This is the name of the website, it's what will show up in the tab
	bar of a browser
- `favicon`: This is the name of that little icon up in tab bar of your browser
	next to the name of the website.

## Change the photo

To change the photo you will first need to upload a photo to be used. This can
be done inside the `static/images` directory. Clicking on `add file > upload
files` should allow you to upload a new photo to use.

Then update the `config.toml` file to point to the new image.

## Change the favicon

Step one is to get a favicon. May I suggest [favicon.io](https://favicon.io/)
to generate one? This will give you a zip file, unzip it and upload all of the
contents to `static/icons`. That'll set you up with a shiny new icon. If you're
making your own favicon I'm sort of assuming you know what you're doing.

## Adding social media presence

To add another social media presence to your website simply add a new
`params.handles` section. To render icons the website is using [this
list](https://fontawesome.com/v4/icons/#brand) so anything on there should
work. Lets say you wanted to link to your youtube videos. You could add
```toml
[[params.handles]]
link = "https://www.youtube.com/<username>"
name = "youtube"
```
and it would show up. Or, if you didn't like that icon you could choose another
icon by adding the `icon` field.
```toml
[[params.handles]]
link = "https://www.youtube.com/<username>"
name = "youtube"
icon = "youtube-play"
```
The website will first try to render the icon (again from [this
list](https://fontawesome.com/v4/icons/#brand)) then try to render the name.
