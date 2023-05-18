## Todo for initial release
1. Colors mapped to KML
2. rteType element of GPX schema

## Spec

[Element: gpx](https://www.topografix.com/GPX/1/1/#element_gpx) **+**

[Complex Type: gpxType](https://www.topografix.com/GPX/1/1/#type_gpxType) **+**

[Complex Type: metadataType](https://www.topografix.com/GPX/1/1/#type_metadataType)

[Complex Type: wptType](https://www.topografix.com/GPX/1/1/#type_wptType) **+**

[Complex Type: rteType](https://www.topografix.com/GPX/1/1/#type_rteType)
 
[Complex Type: trkType](https://www.topografix.com/GPX/1/1/#type_trkType) **+**

[Complex Type: extensionsType](https://www.topografix.com/GPX/1/1/#type_extensionsType)
 
[Complex Type: trksegType](https://www.topografix.com/GPX/1/1/#type_trksegType) **+**

[Complex Type: copyrightType](https://www.topografix.com/GPX/1/1/#type_copyrightType)

[Complex Type: linkType](https://www.topografix.com/GPX/1/1/#type_linkType)

[Complex Type: emailType](https://www.topografix.com/GPX/1/1/#type_emailType)

[Complex Type: personType](https://www.topografix.com/GPX/1/1/#type_personType)

[Complex Type: ptType](https://www.topografix.com/GPX/1/1/#type_ptType)

[Complex Type: ptsegType](https://www.topografix.com/GPX/1/1/#type_ptsegType)

[Complex Type: boundsType](https://www.topografix.com/GPX/1/1/#type_boundsType)

## Extensions
Garmin https://github.com/organicmaps/organicmaps/issues/624#issuecomment-1229267919
[Garmin](https://www8.garmin.com/xmlschemas/GpxExtensions/v3/GpxExtensionsv3.xsd)

Surface
`<gpxtpx:Extensions>`
    `<surface>asphalt</surface>`
`</gpxtpx:Extensions>`

Speed
`<gpxtpx:TrackPointExtension>`
            `<gpxtpx:speed>2.21</gpxtpx:speed>`

[Track colors](https://github.com/organicmaps/organicmaps/issues/624#issuecomment-1147630453)
`<trk>`
    `<name>new</name>`
    `<type>Cycling</type>`
    `<extensions>`
        `<gpx_style:line>`
        `<color>0433ff</color>`
        `</gpx_style:line>`
    `</extensions>`

[Timestamsp and elevation](https://github.com/organicmaps/organicmaps/issues/624#issuecomment-902203363) 
See ele and time [tags](https://www.topografix.com/GPX/1/1/)

[Garmin icons](https://github.com/organicmaps/organicmaps/issues/624#issuecomment-1080047753)

## Nice to have
[GPX polygons](https://www.topografix.com/GPX/1/1/#type_ptsegType)