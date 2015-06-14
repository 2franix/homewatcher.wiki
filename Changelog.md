# Changelog of Homewatcher

## 1.0
First version released on 09/26/2014. This is a beta version that is expected to be good enough to be proposed to external testing.

## 1.1
Released on 11/20/2014.
New features:
- "send-email" and "send-sms" actions can take the context of the event into account to build messages whose text is more accurate and helpful. See [the wiki](https://github.com/2franix/homewatcher/wiki/Configuration-Reference-Guide#parameterizable-send-email-and-send-sms-actions-added-in-v11) for details.
- in configuration file, the `<alerts>` and `<modes>` elements can now contain `<event>` element. Those events are then executed for every alert of mode and save the user from the pain of copying/pasting events multiple times. This is quite handy when used with parameterized send-email or send-sms actions!
- fixed a bug in v1.1.0b2 in setup.py: the homewatcher.plugins package was not declared, then not packaged. Deployment was failing.
- in v1.1.0b3: fixed issues [#22](https://github.com/2franix/homewatcher/issues/22), [#23](https://github.com/2franix/homewatcher/issues/22), [#23](https://github.com/2franix/homewatcher/issues/24), [#25](https://github.com/2franix/homewatcher/issues/25), [#26](https://github.com/2franix/homewatcher/issues/26) and [#28](https://github.com/2franix/homewatcher/issues/28). Implemented the new 'includesPending' for the <context> element of type "mode.enabled-sensors".

## 1.2
Released on 06/01/2015.
- Implemented [issue #30](https://github.com/2franix/homewatcher/issues/30). **This makes version 1.2 be the first version to be compatible with Pyknx version >= 2.2.** It remains compatible with any 2.x version of Pyknx as well.
- Fixed [issue #32](https://github.com/2franix/homewatcher/issues/32) in v1.2.1.

