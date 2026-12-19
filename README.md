# Kingshot - Timing Your Reinforcements

Works for a reinforcement or a solo march at a target you're trying to hold.
Enter your walk time to the target, your best guess of the
enemy rally lead's walk time, and how many seconds before (or after) the enemy
hit you want to land. The page tells you when to send.

Pick "Our rally is landing" when you know the game-clock time your own rally
lands. Enter it as `30:11`, `30.11`, `12:30:11` or `3011`, or paste the whole
"last rally lands" chat message. The page gives the clock time to send at.

## Running it

Live at **https://somebodyelsegaming.github.io/ks-garrison-timing/**

`index.html` plus `walk-time.jpg` (the "where do I find my walk time" screenshot),
with no build step, no backend and no outside files.
Opening it straight from disk works.

## The math

```
enemy hits = rally countdown + enemy walk time
I land     = when I send + my walk time

send at rally countdown = my walk - enemy walk + gap   (land before)
                        = my walk - enemy walk - gap   (land after)
```

If that comes out below 0:00, the rally has already marched. Send when the
enemy march shows `my walk + gap` (before) or `my walk - gap` (after) seconds
left. If that is also below 0, send that many seconds after the hit.

For our own rally:

```
send at = rally lands - my walk + gap   (land after)
        = rally lands - my walk - gap   (land before)
```

## Credits

Built by Somebody Else, the gnome you know.
