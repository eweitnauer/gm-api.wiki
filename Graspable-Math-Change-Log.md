## Release 0.13.6

- better support for older browsers that require a `-webkit-` prefix for the `transform` css style and don't support `Array.find` and `Array.findIndex`

## Release 0.13.5

- place paths in front of all other canvas elements
- fixes incompatibility with older browsers (don't use Array.keys())

## Release 0.13.4

- fixed rendering issue with chained actions affecting factoring

## Release 0.13.3

- new gestures to add fractions with different denominators
- fixes issue with rewriting inequalities on the keyboard
- option to turning term traces across derivations on and off
- added play buttons for demo videos inside the homework menu
- don't show related videos after playback in the video dialog
- improved UI of the email tab in the share menu
- smarter positioning of elements inserted via the insert-menu
- smarter behavior of the spacebar to select more nodes
- fixed issue with rewriting expressions with greek letters on the keyboard
- added absolute value button to the keyboard
- fixed issue with parsing absolute value brackets
- the gesture to move a term out of a denominator has a micro delay now

## Release 0.13.2

- fixed undoing the insertion of images, elements from the insert menu, and paths
- fixed loading & scrubbing for id-actions (like loading `1*x` or scrubbing the `1` in `1*2`)

## Release 0.13.1

- fixes bug in term tracing

## Release 0.13.0

- new semantics-based animations 🎉 
- fixed many previous animation bugs
- html instead of svg based math rendering, which is faster and more compatible across browsers
- improved term tracing: works across derivations
- on touch devices, dragged nodes are moved up so they aren't hidden by the finger
- fixed `CanvasImage` resizing bug
- improved term traces for several actions
- fixed bug with keyboard rewrite when turning a subtracted term into a product
- improved layout: more space after subscripts
- new system to ensure backwards compatibility with old save files
- fixed video dialog bug
- mark the elements that were just created via the insert menu
- fixed slow scrolling bug on touch devices

## Release 0.12.14

- support for parsing more latex expressions as found on wikipedia
- fixed parsing bug with numbers multiplication without multiplication signs

## Release 0.12.13

- fix: make sure we capture keyboard events when GM runs in an iframe
- fix: correctly log gmath version in save files
- API addition: new canvas option `content_min_width`: specifies the minimum width of the canvas content area

## Release 0.12.12

- external links for help pages + customization via `gmath.getHelpEntries()`

## Release 0.12.11

- fixed several bugs in MathXL sidebar (eweitnauer/gm-apps#513)
- save student work in MathXL sidebar
- improved target areas for moving addends across the equal sign (eweitnauer/gm-apps#505)
- updated embed snippet for share menu
- don't show action indicator for delays <150ms
- new save file and classroom API methods for the logging server
- hide native keyboard on touch devices (eweitnauer/gm-apps#514)
- new elements are inserted at the center of the canvas; insert menu does not prompt for location anymore
- fixed loading of several ggb elements at once
- new help menu entry for working with negative numbers
- added submit menu to the canvas (asks for student name and classroom code)
- fix for submit dialog: restricted save file locations to unstable, stable, and mac

## Release 0.12.10

- more robust scrubbing for actions `AddSubNumbers`, `DragSplitNegatives`, `FactoringCommonTerms`, `FractionCancelTermsAction`
- only show term traces from one derivation at a time
- fixed polynomial expansion issue (eweitnauer/gm-apps#515) and `DivideRationalNumbersAction` bug
- "load material" button for GGB element
- better handling of functions in ggb-panel
- keep more of the initial options when loading a saved canvas state
- highlight entries in GGB panel on hover
- fixes css-overflow property of canvas when the toolbar is disabled

## Release 0.12.9

- fixed loading of all action types
- line mappings are drawn for terms with subscripts
- renamed action `polynomialExpansionAction` to `PolynomialExpansionAction`
- renamed action `combineStackedExponentsUpAction` to `CombineStackedExponentsUpAction`
- ggb elements are highlighted when inspecting a derivation term

## Release 0.12.8

- fixed loading bug affecting scrubbing of substitutions

## Release 0.12.7

- refactored homework problems - load on menu click and once per page
- Canvas option for showing help on load
- fixed "done" button in help dialogs
- own file for absolute value class
- to_latex method for Brackets and AbsVal (use \left and \right)
- restricted `a-a` action cases (eweitnauer/gm-apps#503)
- fixed cancelling bug on tap (eweitnauer/gm-apps#500)
- automatically extend canvas vertically size to include newly created elements

## Release 0.12.6

- new actions for dragging to break into and out of brackets
- new action: `a-a` now turns into `0` for any expression `a` (eweitnauer/gm-apps#448)
- for all keyboard actions, the derivation is scrolled into view and edited terms are highlighted (eweitnauer/gm-apps#464)
- a video dialog can be shown after some time of inactivity
- derivations are automatically kept in the visible area after substitution and rewriting (eweitnauer/gm-apps#468, eweitnauer/gm-apps#427)
- simplified language of keyboard notices
- fixed: DL Font Sizes are not saved/loaded correctly (eweitnauer/gm-apps#480)
- fixed: passing through any number of signs when moving a factor into or out of a fraction (eweitnauer/gm-apps#473)
- fixed: crash on saving inequality fountain actions
- fixed: crash on empty or unchanged keyboard input in keyboard actions (eweitnauer/gm-apps#485, eweitnauer/gm-apps#489)
- fixed bug in help dialogs after loading a saved canvas
- API update: use `canvas.model.on()` instead of `gmath.canvasEvents.on()`; new event `move`
- check if save file exists before loading

Technical Changes:

- renamed action: `EquationFountain` => `EquationFountainAction`, `InequalityFountain` => `InequalityFountainAction`
- improvements to our testing framework (eweitnauer/graspable-math#867, eweitnauer/graspable-math#861)
- new method canvasModel.scrollToViewElement + animated scrolling
- updated to tree.js@1.3.3 (`remove` and `remove_range` now set the nodes' parent link to null) and jquery@3.1.1
- `select_text_on_create` option of textboxes is false by default now
- new `show_welcome_tutorial` option for canvas factory
- renamed several classes
  - DerivationList ==> Derivation
  - gmath.ui.TextBox ==> gmath.TextBox
  - gmath.ui.CanvasFactory ==> gmath.Canvas
  - gmath.ui.CanvasElement ==> gmath.CanvasElement
  - gmath.ui.CanvasImage ==> gmath.CanvasImage

## Release 0.12.5

- new help system with iframes in modal dialogs
![image](https://cloud.githubusercontent.com/assets/53043/19940523/5adda9e6-a103-11e6-85b2-fa4ddf809b37.png)
- new method `canvas.callWhenReady(callback)`
- allow to parsing operators and function names as variable names when in quotes (e.g. "+" or "sin")

## Release 0.12.4

- fixed bug in loading old save files
- `gmath.canvasEvents` for public API
- users can still drag after hold
- fixed crash when holding on single number (eweitnauer/gm-apps#418)
- cleaned up `CanvasModelView` and `CalculatePowerAction`

## Release 0.12.3

- better sign handling (eweitnauer/gm-apps#459, eweitnauer/gm-apps#460)
- nicer share menu (tabbed menu & subject + body field for email)
![image](https://cloud.githubusercontent.com/assets/53043/19606375/c2119064-978f-11e6-9651-3855d6f26fcf.png)
- combining like terms works for functions and radicals (eweitnauer/gm-apps#419)
- fixed construction of wrong line in ggb due to regex bug; added regex test cases (eweitnauer/gm-apps#475)
- added missing import of Func to AlgebraModel  (eweitnauer/gm-apps#474)
- fixed missing  cleanups (eweitnauer/gm-apps#451, eweitnauer/gm-apps#470)
- allow removal of brackets by clicking operators (eweitnauer/gm-apps#451)
- fixed sqrt keyboard editing bug (eweitnauer/gm-apps#455)
- flip radicals (eweitnauer/gm-apps#440)
- adjusted target box for root splitting (eweitnauer/gm-apps#454)
- changed behavior of radical.to_ascii() => to_ascii on radicals now uses spaces like this: `sqrt x`, `sqrt[3]x`, `sqrt{x+1}`, `sqrt[3]{x+1}`