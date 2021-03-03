## Access

```javascript
window.stage[war_scr].obj  // rather than window.obj
```

## Data

See `show_polep.js` for most of the details.

```javascript
var stack = window.stage[war_scr].obj[i];  // for some i

// Metadata
stack.id               // Stack's entity ID
stack.nametxt          // Stack name at the top of the info window
stack.hero             // 1 if the stack is a commanding lord/lady, undefined otherwise
stack.owner            // (Stack) ID of the commanding lord/lady
stack.exp
stack.level            // Unit tier
stack.x
stack.y
stack.side             // 1 left, -1 right (check)
stack.ret              // Retaliation flag

// Stats
stack.maxnumber        // Starting stack size (for units) (see spell power)
stack.nownumber        // Current stack size

// See show_polep::prepare_info for calculations
stack.attack           // Stack's base attack
stack.attackaddon      // Stack's additional attack (e.g. Chastise)
stack.rageattack       // Stack's attack bonus from tribal spirits
stack.attackmodifier
stack.defence
stack.defenceaddon
stack.ragedefence
stack.defencemodifier
stack.mindam
stack.mindamaddon
stack.maxdam
stack.maxdamaddon
stack.ragedamage

stack.realhealth       // Stack's original max hp (not effected by raise dead)
stack.maxhealth        // Stack's current max hp (effected by raise dead)
stack.nowhealth        // Stack's current hp
stack.ragehp

stack.maxnumber        // Stack's spell power (for commanding lord/lady) (see stack size)
stack.addpower         // Stack's additional spell power


/* https://dcdn.lordswm.com/js/show_polep.js
 * (maxinit + initaddon + initaddon2 + rageinit) * initmodifier * initmodifier2 * initmod2 */
stack.nowinit          // Stack's position on the ATB scale
stack.maxinit          // Stack's base initiative
stack.initaddon
stack.initaddon2
stack.rageinit
stack.initmodifier
stack.initmodifier2
stack.initmod2

stack.maxmanna         // With 2 'n's
stack.nowmanna

stack.morale
stack.moraleaddon
stack.luck
stack.luckaddon

stack.range
stack.shots

/* https://dcdn.lordswm.com/js/onmouseupp.js
 * round( (speed + speedaddon + ragespeed) * speedmodifier ) */
stack.speed
stack.speedaddon
stack.speedmodifier
stack.ragespeed
```