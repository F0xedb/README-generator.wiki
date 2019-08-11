With readme-generator you can build your own themes and populate them automatically.

Adding a theme is as followed

```bash
readme-gen -a theme-file # copy the file into readme database
```

using the theme is as followed

```bash
readme-gen -t theme-file # the file doesn't need to be in the same directory
```

if you don't know which themes this tool knows simply list them

```bash
readme-gen -l
```

Now you know the basic commands to manipulate a theme.
Lets see how to build your own theme.

### Building a theme

A theme is nothing more than a markdown file. Making use of variables. A variable is a simple text identifier that readme-gen will change for the data it contains.

eg

```markdown
# title
desc_var
```

In the theme snippet above the `title` will be changed with the real title and `desc_var` will be changed to the description

Here is a list of all variables

* `repo` - The name of the repository
* `org_name` - The name of the organization/user
* `usr_name` - Name of the maintainer
* `usr_email` - Mail of the maintainer
* `title` - The title of the readme
* `desc_var` - A short description of the readme
* `doc_var` - URL to the documentation
* `license_var` -  The license of the projects
* `image_url` - url of the project logo
* `width_img` - Width of the image
* `height_img`- Height of the image

The variables above should be used to populate your readme with data

Here is an example using all variables

```bash
<a href="https://github.com/org_name/repo">
    <img src="image_url" alt="Logo" width="width_img" height="height_img">
</a>

# title
desc_var

Contact usr_name - usr_email

This repository falls under the license_var license.

Our [github url](https://www.github.com/org_name/repo)
For more info visit the [Documentation](doc_var)
```

Now you can style your readme however you want it.