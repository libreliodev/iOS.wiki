All publications and assets need to be uploaded to our  server (if you are using Librelio's Developer or Publisher [plans](http://www.librelio.com/#pricing) ), or to a server you will need to set up otherwise.

### Web console or API

You can use the [Librelio console](https://librelio-admin.s3.amazonaws.com/index.html) to upload contents to the Librelio server.

Alternatively, you can automate this process by using one of AWS SDKs, for example the [AWS SDK for PHP](https://github.com/libreliodev/php-sdk).

### Declaration

In [iTunes Connect](https://itunesconnect.apple.com/), enter a new "Consumable" in App purchase .

The product id should be entered under the form:

    com.[Company].[App].[Issue] 
    
for example 

    com.niveales.grandsreportages.grandsreportages_352


 