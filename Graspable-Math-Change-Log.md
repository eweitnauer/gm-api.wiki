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