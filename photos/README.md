# Plant photos

Drop one image per **variety** here, named after the plant key. All 8 junipers
share `juniper.jpg`, all 3 hydrangeas share `hydrangea.jpg`, and so on — 15
files cover all 40 plants.

    cryptomeria.jpg      Cryptomeria japonica 'Radicans'
    thuja.jpg            Thuja x 'Green Giant'
    ilex-opaca.jpg       Ilex opaca 'Satyr Hill'
    chamaecyparis.jpg    Chamaecyparis nootkatensis 'Pendula'
    juniper.jpg          Juniperus scopulorum 'Skyrocket'
    hydrangea.jpg        Hydrangea paniculata 'Quick Fire'
    winterberry-f.jpg    Ilex verticillata 'Winter Red'
    winterberry-m.jpg    Ilex verticillata 'Southern Gentleman'
    viburnum-winterthur.jpg  Viburnum nudum 'Winterthur'
    viburnum-brandywine.jpg  Viburnum nudum 'Brandywine'
    cornus.jpg           Cornus sericea (the variegated one you were sent)
    redbud.jpg           Cercis canadensis
    panicum.jpg          Panicum virgatum 'North Wind'
    hibiscus.jpg         Hibiscus moscheutos (swamp rose mallow)
    ilex-glabra.jpg      Ilex glabra (inkberry)

They render as 44px thumbnails on Today and 72px on Plants, cropped square, so
centre the plant and don't worry about framing. **Resize to about 400x400 and
save at moderate JPEG quality** — these get cached for offline use, and a
handful of 4MB phone photos would make the app slow to install and painful on
mobile data.

Missing files are not an error. The app hides any image that fails to load, so
you can add them one at a time.

To change a filename or point at a different image, edit the `photo:` field for
that variety in `js/plants.js`.

## Credits

Photos that are not your own carry `photoCredit` (author, licence, source) and
`photoSource` (the file's page) in `js/plants.js`; the Plants tab shows them as
a credit line under the blurb. When you replace one with your own photo, delete
both fields.

    hibiscus.jpg      StarInsane135, CC BY 4.0, via Wikimedia Commons
                      https://commons.wikimedia.org/wiki/File:Pink_Hibiscus_moscheutos_flower.jpg
    ilex-glabra.jpg   Alex Abair, CC BY 4.0, via Wikimedia Commons
                      https://commons.wikimedia.org/wiki/File:Ilex_glabra_251258596.jpg

Both are cropped to a 400x400 square and re-encoded; the licence permits that
with attribution.
