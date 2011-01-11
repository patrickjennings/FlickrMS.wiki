= Mounting to a Directory =
<pre>
$ FlickrFS directory/
</pre>

Note: the user needs the correct privileges to mount to the directory.

= Unmounting a FlickrFS directory =
<pre>
$ fusermount -u directory/
</pre>

Note: Do not <pre>rm -rf directory/ </pre> or you will delete your entire Flickr content. You have been warned.