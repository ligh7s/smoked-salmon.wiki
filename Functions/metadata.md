This script searches multiple sites for metadata, and compiles information in
a similar fashion to YADG. Bandcamp, Beatport, Discogs, iTunes, Junodownload,
MusicBrainz, Deezer, and Tidal are used. Searching for releases is supported on all the
sources, as well as getting information for one single specific release. This
part of the script is primarily incorporated into the tagging process, but it
can also be used independently to search or scrape metadata and generate descriptions.
Addition of other sources may be possible upon request.

## Copyright / Label

Some metadata sources do not provide label information, but they do provide
a copyright. Sometimes this is the label, sometimes this is the artist themselves,
other times it is some crackpot nothing. It is a very messy field full of useless
strings, but salmon regexes out a lot of the cruft and leaves only the name
of the copyright holder. Typically, with few exceptions (e.g. Hammock), whenever
one comes across the artist name as the label/copyright name, the release can
be labeled `Self-Released` or `Not On Label`.

## Description Generation

The description generated for uploads can also be created independently from metadata
sources. Multiple links are accepted. If the `COPY_UPLOADED_URL_TO_CLIPBOARD` config
option is set to `True`, the generated description will be copied to the clipboard.

## Source Overviews

### Discogs

Discogs is a large music database and a marketplace for physical music content.
They reveal an API which allows us to get information about releases they have.
They are an invaluable source for physical media; less so for web releases.
They will still come through sometimes. As a metadata source, they are superb.

### Beatport

Beatport is a major electronic music store. They do not have information for
most non-electronic music, although some other genres, for example Grime,
Reggae, and Funk are also sold there. Their releases will usually have label
and catalog numbers, but sometimes the catalog numbers are the UPC code, which
is removed by salmon. They will also sometimes have reviews, which are included
by salmon into the description of a release. They have a decent but slow search,
and do not categorize any artists as guests, which can cause issues.

### Junodownload

Junodownload is another major electronic music store. Like Beatport, you are
unlikely to find much non-electronic music there. Their releases will also
frequently have label and catalog numbers, as well as the occasional review.
They have a good search feature, but scraping their metadata leaves much to be
desired, especially the prevalence of combined artists.

### Bandcamp

Bandcamp is an independent music platform. The scraping is messy and can
result in weird metadata, but it will usually work. I recommend avoiding
Bandcamp as a metadata source for compilations. Their genres are very messy
and full of riff-raff, and as a result they are based on a whitelist. Genres
can be added to the Bandcamp whitelist (commit them yourself or ask puff).

### iTunes

iTunes is a web store carrying music of all genres, and has a lot of releases
in its database. The metadata is far from ideal, however, especially their
handling of combined artists. Their tags are also shit. For simple releases
however, it is good.

### MusicBrainz

MusicBrainz... I don't even know why I added this to the script. I have used it
a total of two times. Their search is abysmal and their content eclipsed by
Discogs. Fucking whatever.

### Tidal

Tidal has a lot of releases available for metadata scraping; however, the
formatting is not consistent and the artists can be fucky. No genre or catalog
information is provided. It is good pretty much only as a base for downloaded
content.

### Deezer

Deezer is very similar to Tidal; it will sometimes have more information
available (it at least has a genre), but is also really only good as a base for
downloaded content.

## Example metadata scrape

<pre>
$ ./run.py meta https://itunes.apple.com/bo/album/no-limit-feat-a%24ap-rocky-cardi-b-single/1278388839

Getting metadata from iTunes.

{'artists': [('G-Eazy', 'main'), ('A$AP Rocky', 'guest'), ('Cardi B', 'guest')],
 'catno': None,
 'comment': None,
 'cover': 'https://is1-ssl.mzstatic.com/image/thumb/Music128/v4/42/f6/86/42f6868e-30ec-7b31-7a46-5c0bb70ebe5d/886446711249.jpg/939x0w.jpg',
 'date': 'Sep 8, 2017',
 'edition_title': None,
 'genres': ['Hip-Hop', 'Rap'],
 'group_year': 2017,
 'label': 'RCA Records',
 'rls_type': 'Single',
 'title': 'No Limit',
 'tracks': {1: {1: {'artists': [('G-Eazy', 'main'),
                                ('A$AP Rocky', 'guest'),
                                ('Cardi B', 'guest')],
                    'disc#': 1,
                    'explicit': True,
                    'format': None,
                    'isrc': None,
                    'peak': None,
                    'replay_gain': None,
                    'stream_id': None,
                    'streamable': None,
                    'title': 'No Limit',
                    'track#': 1}}},
 'upc': None,
 'url': 'https://itunes.apple.com/us/album/no-limit-feat-a%24ap-rocky-cardi-b-single/1278388839',
 'year': 2017}
</pre>

## Example search

<pre>
$ ./run.py metas G-Eazy No Limit
Searching MusicBrainz, iTunes, Junodownload, Tidal, Discogs, Beatport, Bandcamp

Results from MusicBrainz:
> EXILE - No Limit {Tracks: 4} {CD} rhythm zone https://musicbrainz.org/release/94fa3e26-8395-437b-bfb3-4452a515c92e
> Art Pepper - No Limit {Tracks: 5} {CD} Contemporary https://musicbrainz.org/release/f253a2d5-cfe0-4dd5-90b5-6c357dd3b15d
> 2 Unlimited - No Limit {Tracks: 2} {CD} Scorpio Music https://musicbrainz.org/release/e88f3244-e234-4471-9149-9c50dc80d716

Results from iTunes:
> [E] G-Eazy - No Limit (feat. A$AP Rocky & Cardi B) - Single {Tracks: 1} 2017 RCA Records https://itunes.apple.com/us/album/1278388839
> [C] G-Eazy - No Limit (feat. A$AP Rocky & Cardi B) - Single {Tracks: 1} 2017 RCA Records https://itunes.apple.com/us/album/1278381375
> [E] G-Eazy - No Limit (feat. A$AP Rocky, French Montana, Juicy J & Belly) [Remix] - Single {Tracks: 1} 2017 RCA Records https://itunes.apple.com/us/album/1324158642

Results from Tidal:
> [DE] [E] G-Eazy - No Limit {Tracks: 1} 2017 RCA Records https://listen.tidal.com/album/78229033
> [DE] [E] G-Eazy - No Limit REMIX {Tracks: 1} 2017 RCA Records https://listen.tidal.com/album/82315348
> [DE] [C] G-Eazy - No Limit REMIX {Tracks: 1} 2017 RCA Records https://listen.tidal.com/album/82315416

Results from Discogs:
> G-Eazy - The Beautiful & Damned {Album, CD} 2017 CD RCA 88985-46750-2 https://www.discogs.com/release/11270141
> G-Eazy - The Beautiful & Damned {Album, CD} 2017 CD RCA 88985-49668-2 https://www.discogs.com/release/11318506
> G-Eazy - The Beautiful & Damned {LP, Album, Vinyl} 2018 Vinyl RCA 88985-46750-1 https://www.discogs.com/release/12010755

Results from Beatport:
> Instrumental King - No Limit (In the Style of G-Eazy feat. A$AP Rocky & Cardi B) [Karaoke Version] NG!Records https://pro.beatport.com/release/no-limit-in-the-style-of-g-eazy-feat-aap-rocky-cardi-b-karaoke-version/2171988
> G-Eazy, A$AP ROCKY, Cardi B - No Limit BPG/RVG/RCA Records https://pro.beatport.com/release/no-limit/2103596
> G-Eazy, A$AP ROCKY, Cardi B - No Limit BPG/RVG/RCA Records https://pro.beatport.com/release/no-limit/2103609

Results from Bandcamp:
> Los Negros Fumancheros - Cumbia No Limit {Tracks: 10} 2011 losnegrosfumancheros https://losnegrosfumancheros.bandcamp.com/album/cumbia-no-limit

No results found from Junodownload.
</pre>

## Example Description Generation

<pre>
$ ./run.py descgen https://listen.tidal.com/album/78229033
Getting metadata from Tidal.

Description:

[b][size=4]Tracklist[/b]

[b]01.[/b] G-Eazy (feat. A$AP Rocky & Cardi B) - No Limit

[b]More info:[/b] 
[pad=0|3][url=https://listen.tidal.com/album/78229033][img=18]https://ptpimg.me/dhyvs6.png[/img] 
Tidal[/url][/pad]
</pre>
