TODO:
* How to signal to a button it needs to resize itself to its content? 
* Do we pass text or a sprite? Or do we pass an entity? Or do we have multiple create methods depending on content?

```ts
const theme = {
  createButton(position:Vec2, size:Vec2) {
    return [
      pos(position),
      rect(size),
      {
        add() {
          this.add([
            sprite(button skin, { width:size.x, height:size.y }),
          ]
          this.onPressed(()=>{switch sprite})
          this.onReleased(()=>{switch sprite})
        }
      }
    ]
  }
}
```