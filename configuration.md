Due to many varying preferences for uploads, salmon has a lot of configuration
options which allow you to change how the script behaves and what it outputs.
There are precious few mandatory configuration options; the rest all have
defaults which can be changed if necessary. This page lists all the
configuration options and explains what each of them does. If you wish to
change one of the following configuration options from the default,
add the option and your selected value to your `config.py` file.

# Required

##### DOTTORRENTS_DIR - Path

This is the folder to which `.torrent` files are saved. `.torrent` files are
only moved to this directory after having been uploaded, so it is safe
to make this folder one that is actively scanned by a torrent client that
deletes `.torrent` files.

##### One of RED_SESSION or OPS_SESSION- Str

We cannot get data or upload to the site without authentication. This must be
set in order to properly utilize any uploading functionality. To get it, open
your browser, log into RED or OPS with Remember Me checked, right click, go to Inspect
Element, then to the Application tab, and then copy the entire cookie with the
value labeled `Session`.

##### PTPIMG_KEY - Str

This key is required if you set `ptpimg` as an image host for any of the optional
image uploading options, or if you left them as default (`ptpimg` is the default
host for album covers). It can be obtained by logging into ptpimg, right clicking,
Inspect Elementing, and searching the HTML for `api_key`. The value associated
with that `input` field is your PTPIMG API key.

##### DISCOGS_TOKEN - Str

Discogs mandates use of its API for automated requests for its metadata, and in
order to use it, salmon needs an API token. I recommend against sharing discogs
tokens because they are rate limited, and users who share them may clash against
each other for the request-heavy features. You need to create a discogs account
then visit https://www.discogs.com/settings/developers, where you can create
a token.

# Optional

## Tracker  
  
##### TRACKER_LIST - List (Example: TRACKER_LIST=['RED','OPS'])  
This is the list of trackers the script will offer you the choice of uploading to.  

##### DEFAULT_TRACKER - Str  
This should be set to the three letter code of the tracker you want the script to upload to if not given an explicit choice with -t.  
  
##### RED_API_KEY -  Str
If this is set the script will upload to RED using the API rather than using upload.php
  
##### MULTI_TRACKER_UPLOAD - Str (Default: True)
If True the script will offer the chance to upload to another tracker after the first upload is done.

##### RED_DOTTORRENTS_DIR - Path

This is the folder to which `.torrent` files are saved specifically for RED uploads. Overrides DOTTORRENTS_DIR.

##### OPS_DOTTORRENTS_DIR - Path

This is the folder to which `.torrent` files are saved specifically for OPS uploads. Overrides DOTTORRENTS_DIR.
 
## General
  
##### CHECK_REQUESTS - Str (Default: True)
Set to false if you do not want the script to search for possible request fills.  

##### ALWAYS_ASK_FOR_REQUEST_FILL - Str (Default: False)  
Set to true if you always want to be prompted to input a request id, even if the script doesn't think there are any to fill.  

##### CHECK_RECENT_UPLOADS - Str (Default: True)
Set to false if you do not want the script to search the log for recent possible dupes.

##### LOG_DUPE_TOLERANCE - Number (Default: 0.5)
This is how similar a recent upload has to seem for the script to flag it as a possible dupe.
This uses pythons inbuilt SequenceMatcher
 
##### COPY_UPLOADED_URL_TO_CLIPBOARD - Bool (Default: False)

Do not enable this if you are uploading remotely over SSH. It will copy the
permalink of newly uploaded torrents, uploaded images from the `images` command,
generated descriptions, and uploaded spectral from the `specs` command to the
clipboard once those processes are over, enabling easier copy/pasting.

## Naming files and folder

##### FOLDER_TEMPLATE - Str (Default: '{artists} - {title} ({year}) [{source} {format}] {{{label}}}')

The folder name template, populated with scraped metadata. Allowed keys:
`artists`, `title`, `year`, `edition_title`, `label`, `catno`, `rls_type`,
`source`, and `format`. If a key does not exist in the metadata (e.g. no
catno), it and its parallel brackets / surrounding spaces will be removed.
Note: Non-16 bit FLAC `format` tag will include differing encodings (e.g. 24bit
FLAC). If you wish to have `{}` as bracket characters, use `{{}}`, per python
string formatting conventions. Subfolders are supported with the `/` character.
`/` will be replaced in all data entering the template, but the template itself
may contain that character. For example, `'{artist}/{album}` would place a folder
with the name `{album}` into an `{artist}` subdirectory.

##### FILE_TEMPLATE - Str (Default: '{tracknumber}. {artist} - {title}')

The file name template, populated from tag data. It only supports tracknumber,
artist, title, and ISRC (why ever though lol). Multi-Disc is automatically made
into subfolders by the script. The file extension is automatically handled.

##### NO_ARTIST_IN_FILENAME_IF_ONLY_ONE_ALBUM_ARTIST - Bool (Default: True)

If the artist is in the filename template, this option lets you use an
alternative filename template in cases where the same album artist is present
throughout the entire release. The alternative template is stored in
`ONE_ALBUM_ARTIST_FILE_TEMPLATE`.

##### ONE_ALBUM_ARTIST_FILE_TEMPLATE - Str (Default: '{tracknumber}. {title}')

This template is used for releases that have the same album artist across all
tracks. It is only used if the `NO_ARTIST_IN_FILENAME_IF_ONLY_ONE_ALBUM_ARTIST`
option is set to True.

##### LOWERCASE_COVER - Bool (Default: False)

If you care enough to turn `Cover.jpg` into `cover.jpg`, make this True.

##### VARIOUS_ARTIST_THRESHOLD - Int (Default: 4)

This is the number of artists which should be present in an artist list before
the file/folder name become the `VARIOUS_ARTIST_WORD`. Keeping it at 3 or 4 is
a good idea.

##### VARIOUS_ARTIST_WORD - Str (Default: 'Various')

The word used to represent multiple artists in the filename and folder names
when the individual count exceeds the `VARIOUS_ARTIST_THRESHOLD`.

##### GUESTS_IN_TRACK_TITLE - Bool (Default: False)

Whether or not to include guest artists in the track title. If this is False,
they will be included in the artist string instead. If you would rather have
them in the title, set this to True.

##### BLACKLISTED_SUBSTITUTION - Str (Default: '\_')

The character to replace operating system reserved characters with. Acceptable
substitutes include a space, underscore, and hyphen. If you wish to use CJK
fullwidth replacements instead, see the following option.

##### FULLWIDTH_REPLACEMENTS - Bool (Default: False)

Instead of replacing blacklisted characters with a single character, use the
CJK fullwidth equivalents (：？＜＞＊｜＂／＼).

##### BLACKLISTED_GENRES - Set\[Str\] (Default: {'Soundtrack'})

Blacklisted genres. Generally only add them here if they are truly garbage or
aliased on RED to delete.this.tag. If you find any that belong in this set,
please edit them in the default config (`salmon/__init__.py`) and create
a merge request.

##### REVIEW_AS_COMMENT_TAG - Bool (Default: True)

Reviews are scraped off certain metadata sites when available, and included
in the uploaded group description. They can also be included in the comment
tag for each of the tracks. Disable this if you do not want it.

##### STRIP_USELESS_VERSIONS - Bool (Default: True)

Strip versions like Original Mix, Remastered, Clean, Album Edition, etc. from
the track title. If you want to keep them, disable this.

##### ADD_EDITION_TITLE_TO_ALBUM_TAG - Bool (Default: True)

Whether or not to add edition titles like (Remastered) / (Reissue) / (Deluxe)
to the album tag.

## Uploading process specific

##### FLAC_COMPRESSION_LEVEL - Int (Default: 8)

Since FLAC is a lossless codec, it does not lose any data when compressed. The
only difference between compression levels is the amount of time and cpu power
it takes to compress/decompress it. However, on modern hardware, that has
become increasingly negligible. FLAC compression is done on a scale of 0-8,
with 0 being minimum compression and 8 being maximum compression. **0 is not
uncompressed FLAC.** Despite the numerical range, the difference in file size
from 0 to 8 is not that great; it is barely noticeable from 5 to 8, yet
5 shaves off a good portion of time during the compression process. If your
computer is absolute garbage, and you gotta go fast, I recommend setting this
to 5; otherwise keep it at 8.

##### NATIVE_SPECTRALS_VIEWER - Bool (Default: False)

If you are uploading locally and you don't want to use the web interface to view
spectrals, you can open them with feh instead. This requires you to install `feh`
and to have an X server running.

##### PROMPT_PUDDLETAG - Bool (Default: False)

Whether or not to prompt to open files in puddltag for manual tag editing once the
metadata process is complete. This requires you to install `puddletag` and to
have an X server running.

##### FEH_FULLSCREEN - Bool (Default: True)

If having feh open fullscreen is traumatizing for you, disable this. You
will likely not need to change this unless you have a problem with it
after uploading a few releases. This is only relevant if the `NATIVE_SPECTRALS_VIEWER`
configuration option is set to True.

##### COMPRESS_SPECTRALS - Bool (Default: False)

Compress the spectrals with optipng; you should see size reductions around 20%.
This will take a bit of extra time and cpu power, as well as require `optipng` to
be installed and in your PATH.

## Multithreading

##### SIMULTANEOUS_SPECTRALS - Int (Default: 3)

Spectrals can be generated simultaneously, taking advantage of multiple
threads in a computer. If your computer is an absolute beast, this number can be
cranked up very high. But if it's shit, the number should be left as is, or dialed
lower.

##### SIMULTANEOUS_CONVERSIONS - Int (Default: 2)

Transcodes and downconverts can also happen simultaneously. They are very CPU
intensive and I recommend raising this number only if your computer can handle it.

## Tag and release searching

##### SEARCH_LIMIT - Int (Default: 3)

When salmon searches the various metadata sources for releases, dozens of
releases can be returned. To prevent the terminal from being flooded with
barely relevant search results, only the first few results of each metadata
source are shown. If you wish to see more by default, raise this number.

##### TIDAL_SEARCH_REGIONS - List[\Str\] (Default: \['DE', 'NZ', 'US', 'GB'\])

This determines which regions to use when searching Tidal. Search results are
limited by region, and in order to get an accurate listing of available
releases, multiple regions are searched and their results compiled. If you have
many accounts, sticking with a few popular regions with a lot of content is
recommended for speed and accuracy purposes. If you have a single account, you
only need to search that region. Tidal does not let you infinitely slam its
API, so it is beneficial to limit the amount of requests you make.

##### TIDAL_FETCH_REGIONS - List\[Str\] (Default: None)

Not every region can fetch metadata for a Tidal release. However, should you
want to manually specify the list which which you want metadata to be scraped,
you can set it here. This is not the same as `TIDAL_SEARCH_REGIONS`, as this
pertains to the fetching of metadata for specific releases, while that
pertains to searching tidal for releases.

##### USER_AGENT - Str (Default: 'salmon uploading tools, maintained by lights')

This is the user agent string sent to "good" sites--ones we care about and do
not want to scrape, such as Redacted, or ones with well-defined API policies.
The sites which we do want to scrape, and scrape a lot of, are sent a random
browser user agent string. You should generally leave this string alone unless
you have a good reason to change it.

##### SEARCH_EXCLUDED_LABELS - Set\[Str\] (Default: None)

Labels to exclude from the metadata provider search results. Must be in
lowercase. Allows you to filter labels which spam compilations, like `EDM Comps`.

## Description preferences

##### TRACKLIST_IN_T_DESC - Bool (Default: False)

Include the tracklist and individual track timestamps in the torrent
description. This is not the group description.

##### BITRATES_IN_T_DESC - Bool (Default: False)

Include the bitrates of tracks in the torrent description after their length.

##### USE_UPC_AS_CATNO - Bool (Default: True)

By default if a catalogue number is not found, the script will put the UPC code as the catalogue number on site.

##### ICONS_IN_DESCRIPTIONS - Bool (Default: False)

If you want to have icons for each of the metadata sources alongside their name
in the descriptions on RED, enable this.

## Image uploading

##### IMAGE_UPLOADER - Str (Default: 'ptpimg')

Available uploaders are listed on the [images page](Functions/images). This
option covers general image uploading, basically all images except spectrals
and covers.

##### COVER_UPLOADER - Str (Default: 'ptpimg')

This option shares the same potential values as `IMAGE_UPLOADER`. It is the
host for cover image uploads. Unless you do not have a ptpimg account, I do not
recommend changing off this host.

##### SPECS_UPLOADER - Str (Default: 'mixtape')

This option shares the same potential values as `IMAGE_UPLOADER`. It is the
host for spectral uploads. Please remember to be respectful of the host you
do choose to use, and do not spam them with uploads.

##### IMGUR_CLIENT_ID - Str (Default: None)

Your imgur client ID. This is only necessary if you set `imgur` as the value
for either of the above two options. More details are found on the [images
page](Functions/images).

## Webserver

##### WEB_HOST - Str (Default: 'http://127.0.0.1:55110')

If you run the salmon webserver through a reverse proxy and give it a domain or
different webroot, please set this configuration option so the script can print
an accurate hyperlink.

##### WEB_PORT - Int (Default: 55110)

The port that salmon will use for its web service. I am not sure why you would
ever need to switch it off 55110, but the option exists if needed.

##### WEB_STATIC_ROOT_URL - Str (Default: '/static')

Nginx reverse proxies let you specify a location block for your webserver; if
that's not the root URL, static content will not know where to link to. This
setting should be set if you are serving the webserver in a custom location
block. If you don't know what this is, ignore it.
