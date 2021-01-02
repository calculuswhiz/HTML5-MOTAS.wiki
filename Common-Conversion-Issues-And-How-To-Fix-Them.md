This is a Lessons Learned page for people that undergo similar Flash conversion projects. Some of these come from my years of experience with a similar project I did for my old job.

For now, these are in no particular order.
- Bitmap fills are extremely glitchy. To bypass the issue, you can convert a shape to a bitmap and there will be no rendering issues.
- Don't forget to use `.bind(this)` in your event listener code! Or use arrow functions if you don't care about anyone running old browsers.
- To prevent re-running code when a frame re-enters:
```js
if (this._sentinel_ === undefined)
{
  this._sentinel_ = true;
  // ...
}
```
- A lot of tasks are tedious. Automate when possible. Write Commands for use with Animate to save time so you can bind them to keyboard events later. Even something as simple as Delete Layers (why isn't that a bindable command by default, Adobe?).
- Frame labels are good!
- If something is undefined that's supposed to be defined, try `setTimeout(function(){/*code here*/}, 0)`. This is a useful hack in other applications too, like crappy JS Widget libraries (looking at you, jqWidgets).
- If something isn't animating right, you may have a Color Transform on. (Those don't tween, btw.) Animate Canvas doesn't like that at all! Only alpha works. Color transforming only works on Shape Tweens, and non-animated objects.
- Canvas rending is slower than flash. Optimize shapes and cache complex drawings when possible.
- `exportRoot` is the main movie clip.