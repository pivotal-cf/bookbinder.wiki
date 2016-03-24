To make the PCF PDF, you need a yml file that lists all of the web pages. 


Copy `pcf-docs-1.6.yml` from docs-book-pivotalcf. Name the copy `pcf-docs-X.Y.yml`, where `X.Y` is the version number.

Follow these steps to generate the list of web pages:
1. Open [http://cf-p1-docs-staging.cfapps.io/pivotalcf/](http://cf-p1-docs-staging.cfapps.io/pivotalcf/) in a browser.
2. Press `Opt` + `Cmd` + `i` to open Chrome Dev Tools.
3. Select the **Console* tab.
4. Paste the following in the Console window:

```
var links = $('.menu-link a');
var urls = $.map(links, function(link, i) {
    return link.href;
});

$.map(urls, function(url, i) {
    console.log(url);
});
```

5. Right-click the output and select **Save As**.
6. Copy the links into your pcf-docs-X.Y.yml and format them like the existing links. Delete the old links.
7. Copy and paste the finished file into [Yaml validator](http://yaml-online-parser.appspot.com/) to verify formatting.

Once you have this file, follow the [steps in the PDFer README](https://github.com/pivotal-cf/pdfer#generating-a-pdf-with-docker) to run docker and create the PDF.

**Note**: 
You might receive the following error when trying to run any docker commands: 
`Error response from daemon: client and server don't have same version (client : 1.19, server: 1.18)`

To resolve this error, run `boot2docker upgrade` 