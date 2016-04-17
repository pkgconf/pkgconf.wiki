## Short-term goals

### Legacy `pkg-config` compatibility.

Find and support any remaining pkg-config extensions that are actually used by build infrastructure.  The best way of accomplishing this is by running mass tinderbox builds until we have no regressions against pkg-config itself.

Some things should be fixed in pkgconf, other things should be fixed in the upstream sources because they do stupid things they shouldn't be doing, like `pkg-config --version` to query the pkg-config API level.

Several people are helping with this, such as flameeyes (Gentoo) and bapt (FreeBSD).

Any incompatibility on UNIX platform is a regression and should be considered a bug.

### Advocacy with distributions

In order to succeed with our longer-term goals, we need distributions to actually switch their pkg-config implementation in the stack.  Once that is done, we can incrementally work on future goals.

The gears on this are starting to churn.  People are seeing the immediate benefits of changing the pkg-config implementation to `pkgconf`:

* No license issues at all (`pkgconf` is effectively the closest thing you can get to public domain under Oklahoma law).
* Reduced circular dependencies in the toolchain stack.
* Support for features distributions need which are unavailable in pkg-config.
* Strong test-driven development including strong testing against prior regressions.

#### Current state of pkgconf in distributions

* [FreeBSD](http://freebsd.org) - pkgconf has replaced pkg-config entirely.  There is no more pkg-config in tree.
* [Alpine](http://alpinelinux.org) - pkgconf has replaced pkg-config entirely.
* [Gentoo](http://gentoo.org) - In portage tree ( http://packages.gentoo.org/package/dev-util/pkgconf ), currently available as an alternative to fd.o pkg-config
* [Funtoo](http://funtoo.org) - Replaced pkg-config entirely.
* [ArchLinux](http://archlinux.org) - In Arch User Repository ( https://aur.archlinux.org/packages.php?ID=60768 ), maintained by an Archlinux Trusted User.
* [Sabotage](https://github.com/rofl0r/sabotage) - fully replacing pkg-config.
* [pkgsrc](http://pkgsrc.se/wip/pkgconf) default provider for pkg-config functionality. his bring pkgconf available to all platforms supported by pkgsrc (including NetBSD and Dragonfly)

If you want to help convince distributions to switch, those are some good advocacy points to use.

## Longer-term goals (in order)

### libpkgconf library

Allow other frontends to the pkg-config data, this is a critical component for future plans.

### Toolchain direct integration

An initial step is to eventually add a `-framework` option to GCC or Clang (well, really both in reality), so that instead of having a bunch of CFLAGS on the compiler commandline, we can have:

`$ gcc -o mygtkapp mygtkapp.c -framework gtk+-3.0`

To build a GTK app.

The next steps are obvious, define dependencies in the source and object units themselves.  Managed C++ has the `using` keyword for this.  Imagine the following C code:

```C
#using "gtk+-3.0";

GtkWidget *window;

int main(int argc, const char *argv[])
{
    gtk_init(&argc, &argv);
    ...;
}
```

Wouldn't it be great?  I think it would be.

So, essentially, what `pkgconf` is about is making our toolchain not suck, so we can have code that is more direct and to the point.

### Framework discovery for IDEs (if you use such things)

Imagine if you could just add some framework's features by checking a box in Anjuta or whatever.  With libpkgconf, it can be possible.

### Framework discovery for package managers

The data that pkgconf can provide may be useful to package managers and build systems.