The spectrals command allows you to generate spectrals for a folder of audio files,
upload them to an image host, and receive the links to them as output. The spectrals are
deleted at the end of this process; however, you can preserve them with the
`--no-delete-specs` / `-nd` flag. You can also receive BBCode output for spectral
uploading with the `--format-output` / `-f` flag. If you want the output of this command
to be copied to your clipboard, set the `COPY_UPLOADED_URL_TO_CLIPBOARD` config option to
`True`.

In the event of multi-disc torrents, spectral IDs will continue to increment and not
reset for the track numbers of the second disc.

By default, spectrals are opened in `feh`. For some users, this may be
difficult or impossible, due to restrictions placed on them by their
server/seedbox providers. salmon also offers the ability to serve spectrals
over http, with a custom webserver. Read the [webserver page](Functions/webserver)
to learn more about its configuration. If set up, feh will not open; rather a link to the
spectrals will be printed to stdout.

## Example spectral generation and uploading

<pre>
$ ./run.py specs -f Panic\!\ At\ The\ Disco\ -\ Pray\ For\ The\ Wicked\ \(2018\)\ \[WEB\ FLAC\]\ \{Fueled\ By\ Ramen\}/

Checking lossy master / spectrals...
Finished generating spectrals.
What spectral IDs would you like to upload to PTPIMG? ("*" for all) []: 1
Uploading spectrals for 01. (Fuck A) Silver Lining.flac...
[hide=01. (Fuck A) Silver Lining.flac][img=https://ptpimg.me/0ebopc.png][img=https://ptpimg.me/5x4y20.png][/hide]
</pre>
