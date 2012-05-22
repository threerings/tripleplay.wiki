Release Notes
=============

TP v1.3
-------

TPUI:
* Removed focus support, modified [Field] to always use `Keyboard.getText`.
* Added [CheckBox].
* Added [Slider] `setIncrement` and [Slider] `setThumb`, made [Slider] use configured background
  style.
* Added [Element] `getStyleClass`.
* Added [Background] `roundRect`.
* Added [TextConfig].
* Added [FlowLayout].
* Added [AxisLayout] `stretch`.
* Added [Style] `SHADOW_X` and `SHADOW_Y`.
* Added [Style] `TEXT_EFFECT.vectorOutline`, `OUTLINE_WIDTH`, `OUTLINE_CAP`, and `OUTLINE_JOIN`.
* Changed [Style] `TEXT_EFFECT.outline` to [Style] `TEXT_EFFECT.pixelOutline`
* Added [TableLayout.Column] `copy`.
* Added [Interface] `roots`.
* Revamped `TextWidget` which resulted in changes to [Button] and [Label].
* Clicks are now ignored by non-enabled widgets.
* Fixed issue where text was positioned on non-integral-pixels in HiDPI mode.

TPAnim:
* Added [Animation] `from` and `to` that take a `Point`.
* Added [Animator] `setVisible`, `addAt`.
* Added [Animator] `flipbook`, `flipbookAt` and [Frames], [SimpleFrames], [PackedFrames].
* Added a tool to create packed frame images. See `tripleplay.tools.FramePacker`.
* Improved flow when transitioning between animations (no longer does it force a frame to elapse
  when one animation ends and then next starts).

TPGame:
* Added [ScreenStack] `popTo` and `push(Iterable<Screen>)`.
* Added [ScreenStack.Transition] and [ScreenStack] `slide`.
* Added [Screen] `showTransitionCompleted` and `hideTransitionStarted`.
* Added [AnimScreen], [UIScreen] and [UIAnimScreen].

TPUtil:
* Added [Logger] `Level` and `Levels`.
* Simplified [Logger.Impl].
* Added [TypedStorage] `valueFor(String,String)`.

TP v1.2
-------

TPUI:
* Added [TogglableTextWidget] and [ToggleButton].
* Added [BorderLayout], like AWT's layout of same name.
* Added [AxisLayout] `stretchByDefault`.
* Added [Field] `focus()`, [Field] `maybeFocus()` for setting focus programmatically.
* Modified [Field] to use [Keyboard] `getText` on platforms with no hardware keyboard.
* Added [Scale9Background] and [Background] `scale9`.
* Added [Background] `bordered`.
* Added [Element] `hierarchyChanged` signal, which is emitted when an element is added to or
  removed from the UI hierarchy.
* Added [TableLayout] `(int)` constructor for easier creation of table with many standard columns.
* Changed [Background] insets configuration to [Background] `inset(int)`, etc.
* Changed `NullBackground` to `BlankBackground` for consistency.
* Made labels not intercept clicks.
* Made elements/group not respond to clicks when not visible.
* Fixed bug where icon gap was shown when we had icon and no text.
* Rewrote event handling to use PlayN's new built-in event dispatch to layers. This means
  [Interface] no longer takes a [Pointer.Listener] and TPUI plays more nicely with other click
  handling you are doing on layers in your game.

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

[AnimScreen]: http://threerings.github.com/tripleplay/apidocs/tripleplay/game/AnimScreen.html
[Animation]: http://threerings.github.com/tripleplay/apidocs/tripleplay/anim/Animation.html
[Animator]: http://threerings.github.com/tripleplay/apidocs/tripleplay/anim/Animator.html
[AxisLayout]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/AxisLayout.html
[Background]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Background.html
[BorderLayout]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/BorderLayout.html
[Button]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Button.html
[CheckBox]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/CheckBox.html
[Element]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Element.html
[Field]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Field.html
[Flicker]: http://threerings.github.com/tripleplay/apidocs/tripleplay/anim/Flicker.html
[FlowLayout]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/FlowLayout.html
[Frames]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Frames.html
[Interface]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Interface.html
[Keyboard]: http://docs.playn.googlecode.com/git/javadoc/playn/core/Keyboard.html
[Label]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Label.html
[Layers]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Layers.html
[Logger.Impl]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Logger.Impl.html
[Logger.PlayNImpl]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Logger.PlayNImpl.html
[Logger]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Logger.html
[PackedFrames]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/PackedFrames.html
[Pointer.Listener]: http://docs.playn.googlecode.com/git/javadoc/playn/core/Pointer.Listener.html
[Scale9Background]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/bgs/Scale9Background.html
[ScreenStack.Transition]: http://threerings.github.com/tripleplay/apidocs/tripleplay/game/ScreeStack.Transition.html
[ScreenStack]: http://threerings.github.com/tripleplay/apidocs/tripleplay/game/ScreeStack.html
[Screen]: http://threerings.github.com/tripleplay/apidocs/tripleplay/game/Screen.html
[SimpleFrames]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/SimpleFrames.html
[Slider]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Slider.html
[Style]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/Style.html
[TableLayout.Column]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/TableLayout.Column.html
[TableLayout]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/layout/TableLayout.html
[TextConfig]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/TextConfig.html
[Timer]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/Timer.html
[TogglableTextWidget]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui/TogglableTextWidget.html
[ToggleButton]: http://threerings.github.com/tripleplay/apidocs/tripleplay/ui.html
[TypedStorage]: http://threerings.github.com/tripleplay/apidocs/tripleplay/util/TypedStorage.html
[UIAnimScreen]: http://threerings.github.com/tripleplay/apidocs/tripleplay/game/UIAnimScreen.html
[UIScreen]: http://threerings.github.com/tripleplay/apidocs/tripleplay/game/UIScreen.html
