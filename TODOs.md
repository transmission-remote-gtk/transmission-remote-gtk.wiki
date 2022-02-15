This page is a collection of the current work going on for transmission-remote-gtk. It is likely constantly evolving so check back frequently.

If you want to talk to developers try `#transmission-remote-gtk` on [irc.libera.chat](ircs://irc.libera.chat:6697). 

## Major Projects
Below are major overarching projects being done, but they may have smaller parts to them. Primarily they are for future compatibility
with new GTK APIs or best practices.

### GTK4 Port
This is primarily tracked in [#117](https://github.com/transmission-remote-gtk/transmission-remote-gtk/issues/117) and has 3 parts

1. Remove GTK3 deprecations (DONE)
2. Move GTK3 functions/widgets over to GTK4 compatible functions/widgets
3. Switch incompatible GTK3 functions to GTK4 

#3 is only possible as a hard switch, so they must be done in a single commit.

### GtkBuilder API Usage
This project contains a lot of monotonous code duplication of things that could be automated with the [`GtkBuilder` API](https://gnome.pages.gitlab.gnome.org/gtk/gtk3/class.Builder.html). This includes:

 - Removing `GtkMenu` usage in favor of generating menus with `GMenuModel` via a builder UI file (also required for GTK4)
 - Removing various dialog C code and transferring them to builder UI files
 - Other widgets such as menu buttons which can be specified easily with buidler UI files

### Keep RPC methods/fields up to date with Transmission
Upstream has had a few RPC changes, this project should always strive to support 100% of transmission's RPC

See [`rpc-spec.md`](https://github.com/transmission/transmission/blob/main/extras/rpc-spec.md)

## Misc. Refactors
Below are things that are not major things, but will also help overall maintainibilty and code quality. This is not an all inclusive
list.

### Move to new `GObect` API for private instances
Right now, trg uses `-DGLIB_VERSION_MIN_REQUIRED` and `-DGLIB_VERSION_MAX_ALLOWED` to hide a variety of deprecation warnings, such as:

```
../src/trg-preferences-dialog.c: In function ‘trg_prefs_profile_combo_populate’:
../src/trg-preferences-dialog.c:490:13: warning: Deprecated pre-processor symbol: replace with "G_ADD_PRIVATE"
  490 |         TRG_PREFERENCES_DIALOG_GET_PRIVATE(dialog);
      |             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~                          
```

Ideally, these deprecated usages should be removed to make future changes easier.
### Re-write `TrgClient` to use libsoup
Right now trg uses libcurl with a threadpool to handle requests, but this is not really optimal. The threadpool adds a lot of overhead
and it uses curl's easy API, which is not designed to be used like this and does not internally re-use connections easily.

Libsoup is advantageous for a couple reasons
 - based on glib/gobject: integrates well with both libraries
 - Has a relatively easy to use async API, which integrates with glib's mainloop well
 - supports http2 and multiplexing
 - would make it possible to drop libproxy as a direct dep, while maintaining proxy support
 - if unix socket support is merged into transmission, libsoup would support that as well

See also: [#147](https://github.com/transmission-remote-gtk/transmission-remote-gtk/issues/147)

### Make `TrgStateSelector` more flexible
`TrgStateSelector` is responsible for filtering torrents by directory, status, and tracker. Currently it depends on a couple of options such as "Directories First", "Show Trackers", and "Show Directories". The code has a bunch of if/else paths to figure out what to do if one or more of these options is configured. This works well if Trackers/Directories are all you care about, but now Labels exist, and `TrgStateSelector` would be a great place to add them. 

This would likely involve a larger refactor to the `GtkTree` model used `TrgStateSelector`, so that different sections (Status, Directories, Trackers, Labels, etc.) are independent of each other and their row number doesn't depend on that of other sections.

### Refactor/Remove unused functions in `torrent.c` and `json.c`
Some functions are unused, or not using some of the other helper functions properly.

### Make `remote-exec.c` more secure
See the discussion in [#134](https://github.com/transmission-remote-gtk/transmission-remote-gtk/issues/134).

Essentially, right now arbitrary substitutions are haphazardly escaped, but a better solution would be to split the command string
before substitution and pass an `argv[] *` array directly to `g_spawn_async()`.

## Other Types of PRs
If you'd like to contribute other small fixes or improvements not listed above, feel free to! There are a [variety of feature requests](https://github.com/transmission-remote-gtk/transmission-remote-gtk/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement) that are not covered above but would be more than welcome.

A couple of things to keep in mind though
 - Changes should not use deprecated GTK3 functions/widgets, and should try very hard to use functions/widgets that do not exist in GTK4
     - The latter is not always possible, but as long as a 1:1 (ish) functionality replacement exists in GTK4, it should be fine
 - Changes should not make already complex widgets more complicated
     - For example, adding another 500 lines to `TrgWindow` would be a bad idea
 - Changes should try to be cross platform compatible
     - GTK and glib should handle most platform specific code for us, there are a couple of places that still need things like `#ifdef G_OS_WIN32` and the like, but they are rare and for very specific things 