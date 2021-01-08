# Access

To view the combat encodings, we switch from `war.php` to `battle.php` and supply the combat id (`warid`) along with the CRC key if necessary (`show_for_all`).

<details>
<summary>Example</summary>

> Graphical: https://www.lordswm.com/war.php?warid=936176823  
> Encoding: https://www.lordswm.com/battle.php?warid=936176823
> 
> Private combat: https://www.lordswm.com/battle.php?warid=1116167882  
> With CRC key: https://www.lordswm.com/battle.php?warid=1116167882&show_for_all=L7c829272b1
</details>

## States

At any given moment, we have access to two states in a combat: the initial state after the setup, and the current state.
The current state also happens to be the last state in the case of completed combats.

To view the initial state, we supply `lastturn=-1`.  
To view the current state, we supply `lastturn=-2`.

Note that the current state actually points to the latest player-input turn.
That's why we sometimes see a couple of moves being made when openning the "end" of the combat;
those moves are the last player input followed by AI moves that ended the combat.

<details>
<summary>Example</summary>

> Initial: https://www.lordswm.com/battle.php?warid=936176823&lastturn=-1  
> Current: https://www.lordswm.com/battle.php?warid=936176823&lastturn=-2
</details>

<details>
<summary>Relevant Code</summary>

> The query strings are parsed inside the `get_data()` function in [`show_polep.js`](https://dcdn.lordswm.com/js/show_polep.js?v=11784.3e102f).  
> Here, the `lastdata` argument corresponds to the current state and we see that setting `lastturn` to -1 skips this argument while -2 adds it:
> ```javascript
> function get_data() {
>     // ...
>     if (lastturn == -1) {
>         // global variable initialised to 0
>         show_last_turn = 1;
>     }
>     // ...
>     if ((lastturn == -2) && (show_last_turn == 0)){
>         data += '&lastdata=1';
>     }
>     // ...
>     refresh_data.open('GET', server_name + 'battle.php?' + data, true);
>     // ...
> }
> ```
</details>

## Moves

# Decode

## States

## Moves