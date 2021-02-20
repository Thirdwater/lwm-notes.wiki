see `load` stuff on `onmouseupp.js`

# Output

## Troop Settlement

## Commands

### Basic Components

```javascript
warid = warid
pl_id = pl_id
rand = mathrandom()
```

```javascript
lastturn = lastturn
lastmess = lastmess
lastmess2 = lastmess2
```

### Movement

`(movex != 0) && (movey != 0)`

```javascript
move = 1
my_monster = activeobj
x = movex
y = movey
```

### Attack

`(attackx != 0) && (attacky != 0)`

```
move = 1
attack = 1
my_monster = activeobj
x = attackx
y = attacky
ax = xr
ay = yr
magicp = magicp
```

### Magic

`magicuse != ""`

```
move = 1
magical = magicuse
my_monster = activeobj
magicp = magicp

/* (magicuse) layhands, orderofchief, harmtouch, allaroundslash, feralcharge, slam, mightyslam,
 * leap, harpoonstrike, incinerate */
x = attackx
y = attacky
ax = xr
ay = yr

/* (magicuse) else */
x = this.obj[activeobj].x
y = this.obj[activeobj].y
ax = magicx
ay = magicy
```