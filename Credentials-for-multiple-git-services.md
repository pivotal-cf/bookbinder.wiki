# Credentials for multiple git services

You need git credentials to be able to aggregate your various documentation sources.

For example, if you are using both GitHub and Bitbucket to store different documentation sections, you'd need to configure git credentials so that both services can be accessed.

The most straightforward way to manage git credentials is using the SSH protocol. This means that your sections' URLs look like git@github.com:myorg/myrepo or git@bitbucket.org:myaccount/myrepo. These would be specified in your book's config.yml like so:

```YAML
sections:
- repository:
    name: git@github.com:myorg/myrepo
  directory: myfinaldirectoryname
- repository:
    name: git@bitbucket.org:myaccount/myrepo
  directory: anotherfinaldirname
```

