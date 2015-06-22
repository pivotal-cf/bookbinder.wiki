When you bind your book with e.g. `bin/bookbinder bind local`, you will get a report on the broken links that appear in your site. As of version 4 of the bookbindery gem, this will produce a non-zero exit code (which will usually break your CI build).

If the broken links are considered harmless, for example if you are using [compass](http://compass-style.org/) to produce IE compatibility hacks, then you can configure bookbinder to regard these as working links. In your config.yml:

```yaml
broken_link_exclusions: iefix
```

The above string, 'iefix', is a regexp that will match any path such as '../../../fonts/fontawesome-webfont.eot?#iefix&v=4.1.0'. Note that if you have links to paths or URLs that include the word 'iefix' these will also not fail the link checker. You may wish to make the regexp more strict if this is the case.