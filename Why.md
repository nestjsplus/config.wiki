### Why another Configuration Manager?

Honestly, I wanted one with the features that made sense **to me**.
[`nestjs-config`](https://github.com/nestjsx/nestjs-config) seems like a perfectly
good configuration module, has been around for a while, is actively
maintained by a smart group of devs, and has a bunch of stars.
I have every reason to believe it nicely suit many needs.

I just wanted one that worked [**my way**](#What-is-my-way).

Also, candidly, I wanted to go through the process of building a reasonably
sophisticated Nest *Dynamic Module*, and set it up as a public `npm package`.
While I've been
an [active contributor](https://github.com/nestjs/docs.nestjs.com/graphs/contributors) to Nest and other OSS projects, oddly, I'd never created
my own.

When I was done with that, I decided I might as well open it up for others to use
and/or contribute to.

### What is **my way**?

Configuration is one of those things that ought to be easy. It's not something
you want to spend a lot of time building or tinkering with. You just want it to
work in all of your environments, be convenient, provide helpful features,
and then just stay out of the way.
You want to figure it out once, and then have something you can re-use in each project.
Ideally, it's something that the framework itself
might provide (and maybe Nest will have a native one, some day).

Well, it turns out that rolling my own was *not as easy* to do as I had initially
planned. What I wanted, in a nutshell, was something that:

* was based on and fully leveraged `dotenv`.  `dotenv` is a wonderful shim for
development. Need a new env var? Just toss it in `dotenv`.
* adds useful features **on top of** of `dotenv`. `dotenv` is blessedly simple.  It
doesn't validate, it doesn't provide default values, it has no opinion or facility
for dealing with multiple environments. It doesn't have any notion of a `schema`
to help manage what are/aren't possible values. It does what it does well, but it's basic.
* I wanted more than basic: a schema, default values, validation, and a few other tidbits
* which leads to the next, tricky point: dealing with production deployment, and
especially Docker. Any minor googling of `dotenv` leads you to all kinds of debate
about how to manage env vars in production. What **I** wanted was the ability to
shim env vars in development, but pull them from the outside environment (e.g.,
Docker env vars, or external linux env vars) in production.  And to do so without
having to change any source code.  And to use the same validation and defaulting
logic used in development.
* which leads to the next, tricky point: moving your app between environments
almost always introduces glitches in the config (e.g., last minute env vars that
you forgot to move into production). So I wanted the tool to provide a useful
tracing utility that makes it easy to figure out "Where the heck did this particular
environment variable value come from?".

