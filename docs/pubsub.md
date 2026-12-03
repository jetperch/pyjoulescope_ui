
# Publish-Subscribe

The Joulescope UI is built around a publish-subscribe (PubSub) architecture
([Wikipedia](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern))
combined with the
Command pattern ([Wikipedia](https://en.wikipedia.org/wiki/Command_pattern)).
This choice allows for loose coupling between UI modules by topic name.
Modules can create, publish, and subscribe without importing other modules.
Compared to the Qt Signal-Slot pattern, PubSub offers improved scalability.
The downside is that topic names must be stable and well-known.
For the reasons behind this choice, see [Background](#background).

The Command pattern (also called "action" or "transaction" pattern)
allows for all UI actions to funnel through a central location.  This enables
consistent state management and support for undo/redo.  The Joulescope UI
intentionally does not use the Qt Undo framework, because we can provide
much greater flexibility in Python.


## Background

The Joulescope UI started small, and its widgets first communicated with
Qt signals and slots, which are Qt's implementation of the Observer
pattern.  A widget emits a signal, and Qt calls every connected slot.
Neither end knows about the other, but some other code must connect each
signal to each slot.

As the UI grew, the same state appeared in several places.  More than one
control can change the instrument's current range, and more than one widget
displays the same measurement.  Each new control or widget had to be
connected to all of its peers, which approaches a fully connected graph.
Signals and slots work well between closely related objects, but they do
not scale across an application.

Release 0.7 (December 2019) replaced this glue code with PubSub and the
Command pattern, and the 1.0 rewrite built the whole UI on them.  The
design meets five needs:

* **Decouple components.**  A publisher and a subscriber each know only the
  PubSub instance and the topic name.  Nothing else connects them, and a
  subscriber subscribes once however many publishers exist.
* **Save and restore state.**  PubSub holds every retained value and its
  metadata, so saving and restoring the application state happens in one
  place.
* **Configure settings in one place.**  PubSub can traverse the topics and
  their metadata, so the **Settings** widget populates itself.  A new
  setting appears there with no additional code.
* **Support profiles and views.**  Switching the active profile or view
  swaps a whole set of retained values.
* **Undo and redo.**  Undoing a setting republishes its previous value.  A
  command provides its own inverse, as described below.

Each command topic has exactly one handler.  The handler's return value
tells PubSub how to undo the command:

| Return value | Meaning |
|---|---|
| `None` | No undo, such as saving a file, or a command that failed |
| `[topic, value]` | Publish this entry to undo.  Redo publishes the original command again |
| `[undo, redo]` | Each a `[topic, value]` entry.  Use this when redo must repeat the processed result, not the original request |

PubSub records these entries in its history, and the
`common/actions/!undo` and `common/actions/!redo` commands step through it.

Funneling every change through PubSub brought two more benefits:

* **One thread.**  PubSub processes every publish on the Qt event thread, in
  order.  A publish from any other thread is queued.  This removed race
  conditions, such as one that left Waveform markers partially deleted.
* **Safe object lifetime.**  When a bound method subscribes, PubSub keeps
  only a weak reference to its object, so a subscription never keeps a
  widget alive after Qt deletes it.  PubSub removes the subscription when it
  finds that the object is gone.  Plain functions and lambdas are held by
  normal references.


## Capabilities

The Joulescope UI also uses the PubSub implementation to:

* Hold shared state (retained values)
  * Arbitrary value types: integers, floats, str, binary, lists, maps
  * Value validation on publish
  * Support metadata
  * Support retained value query
  * Support subscriber callbacks of retained values on subscribe
* Hierarchical pubsub support
* Support commands (no retained value, with undo/redo)
* Support events (no retained value, no undo)
* Support completion code
  * Supports request topic that replies to response topic when done
* Many-to-many communication between endpoints
* Save and restore operation
* Support "profiles"
  * Reconfigure profile with auto-save
  * Save profile to different name 
  * Load arbitrary profile
  * Revert profile to past history, last manual save?
  * Restore to default
* Support "views" of different widget arrangements within the same profile
  * Multimeter (default, with reset to default option)
  * Oscilloscope (default, with reset to default option)
  * custom
* Support undo / redo for values & commands
* Support automatic "preferences" widget population
  * Global, for all preferences in profile
  * Local, for a single entity [device, widget, plugin]
* Resynchronize all message processing the Qt thread.
  * Supports publishing from Qt, native, and Python threads.
  * Guaranteed in-order processing
  * Support blocking publish (except on Qt event thread). 

This implementation has some features in common with "registry" systems,
such as the Microsoft Windows registry.

Topic names are any valid UTF-8. However, we highly recommend restricting topic
names to ASCII standard letters and numbers 0-9, A-Z, a-z, ".", _ and - 
(ASCII codes 45, 46, 48-57, 65-90, 95, 97-122).
The following symbols are reserved:

    /?#$'"`&@%~

Topic values are retained and deduplicated by default.
Subtopic starting with '!' are not retained and are not deduplicated.
As a result, subtopics for commands, events, and completion callbacks
should all start with '!'.

Topic metadata can be queried.  Updates are published to metadata
subscribers with the topic name appended with "$".  For details
on the metadata fields, see
`joulescope_ui.metadata.Metadata`.


## Topics

The Joulescope UI uses a topic hierarchy.  The topic name
is constructed by concatenating each level with '/'.  Leading
and trailing '/' are not used.  The hierarchy is

* common  # shared across all profiles, saved as common.json
  * actions
    * !undo {count}
    * !redo {count}
    * !subscribe {topic, update_fn, flags}
    * !unsubscribe {topic, update_fn, flags}
    * !unsubscribe_all {update_fn}
    * !topic_add {topic, metadata}
    * !topic_remove {topic}
    * profile
      * !add {name}
      * !remove {name}
      * !save
      * !load {name}
  * settings
    * name: {app_name}
    * profile 
      * active: {name}
      * start_mode: {previous, ignore, named}
      * start_name: {name}
    * paths 
      * app
      * config
      * log
      * styles
      * update
* registry_manager
  * actions
    * capability
      * !add
      * !remove
    * registry
      * !add
      * !remove
  * capabilities
    * {capability}
      * !add
      * !remove
      * !update
      * list: [{unique_id1}, ...]
  * next_unique_id
* registry
  * {unique_id}
    * instance: {python_object} 
    * instance_of: {unique_id}        # for instances
    * instances: [{unique_id1}, ...]  # for classes
    * capabilities: []
    * parent: {unique_id}
    * children: [{unique_id1}, ...]
    * actions         # used to control this instance
      * !{action1}
    * callbacks       # used to receive replies to actions sent to other instances
      * !{callback1}
    * events          # asynchronous events published by this instance
      * !{event1} 
    * settings        # settings that control behavior of this instance
      * {path}: {value}
      * name: {name}  # the name for this instance - recommended!

The unique_ids can be any string.  However, the following
are defined:
* 'view': The view class
* 'help'
* 'jsdrv'
* 'jls'
* '{device}-{serial_number}'
* '{package.module.class}' for instantiable classes
* hex string of incrementing integer for dynamic objects


## Registration

The pubsub implementation supports object registration and unregistration.
During this process, registered classes and objects are inspected for
methods by name.  For classes, the specially named methods are:

* on_cls_action_*
* on_cls_setting_*
* on_cls_callback_*
* on_cls_event_*
* on_cls_pubsub_register(pubsub)
* on_cls_pubsub_unregister(pubsub)
* on_cls_pubsub_delete(pubsub)

For object (instances), the specially named methods are:

* on_action_*
* on_setting_*
* on_callback_*
* on_event_*
* on_pubsub_register(pubsub)
* on_pubsub_unregister(pubsub)
* on_pubsub_delete(pubsub)

Registration also assigns the following attributes:

* unique_id
* topic
* pubsub


## References

* Publish-subscribe
  * [Wikipedia](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)
  * [The Many Faces of Publish/Subscribe](http://members.unine.ch/pascal.felber/publications/CS-03.pdf)
* Command pattern
  * [Wikipedia](https://en.wikipedia.org/wiki/Command_pattern)
* Implementations
  * Fitterbap pubsub 
    [doc](https://github.com/jetperch/fitterbap/blob/main/include/fitterbap/pubsub.md)
    [header](https://github.com/jetperch/fitterbap/blob/main/include/fitterbap/pubsub.h)
  * [QSettings](https://doc.qt.io/qt-6/qsettings.html) -
    [PySide](https://doc.qt.io/qtforpython/PySide6/QtCore/QSettings.html)
  * [Implementing a preferences dialog window in PyQt](https://stackoverflow.com/questions/39023584/implementing-a-preferences-dialog-window-in-pyqt)
  * [PyQtConfig](https://www.mfitzp.com/article/pyqtconfig/)
  