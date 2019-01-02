Since iReport 3.6.1, we will need to use the 'Font extension' feature to support UTF-8 code when export the jasper report from web app.

[Official Guide to Install Font](https://community.jaspersoft.com/wiki/ireport-fonts)

After export the JAR as Font Extension, follow the steps to add it to the project

1. Copy jasperreports_extension.prperties to resource folder
2. Copy fontsfamilyxxxxxxxx.xml and XXXXXX.TTF to resource/static/fonts folder
3. Point the font family configuration to the right folder(in jasperreports_extension.prperties). Note the path is _**static/fonts/xxxxx.xml**_
'''
net.sf.jasperreports.extension.registry.factory.fonts=net.sf.jasperreports.engine.fonts.SimpleFontExtensionsRegistryFactory
net.sf.jasperreports.extension.simple.font.families.ireportfamily1546404004936=static/fonts/fontsfamily1546404004936.xml
'''
4. Point the font family to the right file(in xxxxxxx.xml file). Note the path is _**static/fonts/XXXXXX.TTF**_
'''
<?xml version="1.0" encoding="UTF-8"?>
<fontFamilies>

   <fontFamily name="Arial Unicode MS">
       <normal><![CDATA[static/fonts/ARIALUNI.TTF]]></normal>
       <pdfEncoding><![CDATA[Identity-H]]></pdfEncoding>
       <pdfEmbedded><![CDATA[true]]></pdfEmbedded>
   </fontFamily>


</fontFamilies>
'''

Font available in this project:

Arial Unicode(/src/main/resources/static/fonts/ARIALUNI.TTF)
