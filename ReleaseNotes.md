Release Notes
=============

TP v1.2
-------

TPUI:
* Added [TogglableTextWidget] and [ToggleButton].
* Added [BorderLayout], like AWT's layout of same name.
* Added [AxisLayout] `stretchByDefault`.
* Added [Field] `focus()`, [Field] `maybeFocus()` for setting focus
  programmatically.
* Modified [Field] to use [Keyboard] `getText` on platforms with no hardware
  keyboard.
* Added [Scale9Background] and [Background] `scale9`.
* Added [BorderedBackground] and [Background] `bordered`.
* Added [Element] `hierarchyChanged` signal, which is emitted when an element is
  added to or removed from the UI hierarchy.
* Added [TableLayout] `(int)` constructor for easier creation of table with many
  standard columns.
* Changed [Background] insets configuration to [Background] `inset(int)`, etc.
* Changed `NullBackground` to `BlankBackground` for consistency.
* Made labels not intercept clicks.
* Made elements/group not respond to clicks when not visible.
* Fixed bug where icon gap was shown when we had icon and no text.
* Rewrote event handling to use PlayN's new built-in event dispatch to layers.
  This means [Interface] no longer takes a [Pointer.Listener] and TPUI plays
  more nicely with other click handling you are doing on layers in your game.

TPAnim:

* Added [Animator] `tween` to allow tweening of custom properties.
* Added [Animator] `reparent` for reparenting a layer during an animation.
* Added [Flicker] for doing iOS-style flick scrolling.

TPUtil:

* Added [Timer] for periodic and one-shot timers.
* Added [Layers] `reparent`.
* Added `long` and `double` values to [TypedStorage].
* Added [Logger.PlayNImpl] for easy wiring of logging facade to PlayN.

TP v1.1 and TP v1.0
-------------------

I wasn't maintaining release notes back in those glorious days.

[Animator]: http://threerings.github.com/tripleplay/apidocs/tripleplay/anim/Animator.html
[AxisLayout]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/AxisLayout.html
[Background]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Background.html
[BorderLayout]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/BorderLayout.html
[BorderedBackground]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/bgs/BorderedBackground.html
[Element]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Element.html
[Field]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Field.html
[Flicker]: http://threerings.github.com/tripleplay/apidocs/tripleplay/anim/Flicker.html
[Interface]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Interface.html
[Keyboard]: http://docs.playn.googlecode.com/git/javadoc/playn/core/Keyboard.html
[Layers]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Layers.html
[Logger.PlayNImpl]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Logger.PlayNImpl.html
[Pointer.Listener]: http://docs.playn.googlecode.com/git/javadoc/playn/core/Pointer.Listener.html
[Scale9Background]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/bgs/Scale9Background.html
[TableLayout]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/TableLayout.html
[Timer]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Timer.html
[TogglableTextWidget]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/TogglableTextWidget.html
[ToggleButton]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/ToggleButton.html
[TypedStorage]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/TypedStorage.html
