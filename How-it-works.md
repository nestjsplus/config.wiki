<h3>Table of Contents</h3>

- [General concept](#General-concept)
- [Basic environment variables and Node](#Basic-environment-variables-and-Node)
- [How dotenv helps](#How-dotenv-helps)
- [What you get with dotenv](#What-you-get-with-dotenv)
- [Building on dotenv](#Building-on-dotenv)

### General concept

Here we'll talk about how `nestjs-config-manager` interacts with the environment.
While you control the **details** of this with a [schema](Schemas) and
[module configuration options](Module-configuration-options), the basic mechanics are built into the module.

### Basic environment variables and Node
Loosely speaking, when your app starts, `node` reads the environment and loads it into a `hash` that is available
to your app at `process.env`.  If you dump `process.env`, you'll see something like this:

`dotenv` provides what I call a shim on the environment.  If you want to create environment variables that are
visible inside node, you can **either** define them in the environment itself:

**linux example**

`export MY_NAME=John`

**Windows example**

`set MYNAME=John`

This can be a nuisance because:
* environment variables are ephemeral -- they go away when you reboot or open a
new shell/terminal window (unless you make them *permanent* with something like
a `.bashrc` file, which makes it harder to toggle them with ease)
* what if you want to have different environment variable values in development,
stage, test, etc.?

### How dotenv helps

`dotenv` solves this problem.  Instead of using the **external** environment system shown above, you create a `.env` file with these values.  To add new environment variables, just add a new value to the file. To have different environment variables on different platforms, just create new `.env` files.
```bash
// /project/config/development.env
DB_PASS=secret
DB_NAME=mydb
...
```

### What you get with dotenv

Using `dotenv`, when you read `process.env`, `dotenv` will **fill in** any missing environment variables. There's a sort of *"cascade"* going on:

<img src="https://user-images.githubusercontent.com/6937031/60917584-2a252a80-a246-11e9-8011-c2d770678002.png">

Note that `dotenv` will **never** override an environment variable that is present in the actual external environment. In the example above, `DB_PASS` appears both in the external environment **and** in the `.env` file. What's visible after `dotenv` processes the
environment is the value from **the external environment**.

### Building on dotenv

`nestjs-config-manager` builds on top of `dotenv` by:
* making it easy to dynamically locate the actual ".env" file (which can be named anything you want)
* providing a convenient way to validate environment variable values
* allowing you to make variables required or optional.  optional values (`required` set to `false`) must have a default value

We discuss dynamic location in [Module Configuration Options](Module-configuration-options).

We discuss validation in [Schemas](Schemas).

We also discuss the `required` setting in [Schemas](Schemas), which has an effect
on the *cascade*. If you read that section now, you'll see a variation on the
diagram shown above that illustrates handling *optional* environment variables
with default values.