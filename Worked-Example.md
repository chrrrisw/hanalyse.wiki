Here's a worked example using a music database file.

I have a USB key drive with seven MP3 files on it. They are categorised into two genres,
four performers, four albums and three playlists.

Let's open the database file (using File -> Open) and show the result:

![Hanalyse with a file open, showing two hex panes.](file_open.png)

There are two hex panes displayed, we'll refer to the one on the left as the *Master* and
the one on the right as the *Slave*. They both show the contents of the same open file.

Hanalyse currently has the following features:

From the *Master*:
* Tagging regions within the file
* Navigating to an absolute or relative offset (shown in *Slave*)

From the *Slave*:
* Finding an offset (shown in *Master*)

Lets go through these.

### Tagging
Tagging allows you to annotate the binary file with metadata.

I know, for instance, that every music database file I've looked at starts with:

    4B 57 44 42 00 01 03 01

So let's select those first eight bytes in the *Master*, right click to bring up the
context menu and select 'Tag'.

![Tag dialog.](empty_tag.png)

This brings up a dialog, that allows us to enter a name for the tag, a tag type, a tag
role, and a comment.

We'll assume these first eight bytes are some sort of signature for the file type, so
here's the details I've filled in.

![Signature tag dialog.](signature_tag.png)

More usefully, I've also looked at a number of music database files and found that the
next two bytes:

    07 00

Seem to encode the number of MP3 files found on the USB key (in little endian format).
So let's tag that as well:

![Number of titles tag dialog.](number_of_titles_tag.png)

By varying the number of MP3 files (and therefore the number of performers, albums and
playlists), I've also worked out that some of the following little endian short integers
encode these values as well. So here they are:

![Hanalyse showing tags.](counts_tags.png)

You'll note that the tagged parts of the file are shown using highlighting, and that the
tags we've entered are shown in a table down the side.

### Navigating
Using the *Master*, we can select some data that we suspect might be an absolute or relative
offset to another part of the file, and show that part of the file in the *Slave*.

To do this, simply use one of the following in the *Master* context menu:
* Show absolute offset, or
* Show relative offset

And then select either:
* Little endian, or
* Big endian

