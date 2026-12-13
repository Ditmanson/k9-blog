# Belts series template

Copy into `newcontent.md`, one per command (sit/down/stand, place/load, fetch, find/track/trail).
Skip any heading that doesn't fit the command. Then ask Claude to "review the new content".

In the Post, each belt collapses: wrap it in `{{< belt "⚪ White belt" >}}` ... `{{< belt-end >}}`
(black belt: `{{< belt "⚫ Black belt" open >}}`), and each title's requirements under black belt in
`{{< rules "IGP" >}}` ... `{{< rules-end >}}`. Leave blank lines around each marker.

```markdown
# Title <command> whitebelt-to-blackbelt

# White Belt <command>
What the dog knows coming in:
What the handler can expect:
## engagement with food and play
how we start it:
what matters (timing, placement, dynamics, anything else):
## engagement through force
### On flat collars
### On training aka prong/pinch collars
patience/discomfort notes:

# Blue Belt <command>
What the dog can already do:
The handler's complaints (too slow, breaks, doesn't work in certain places...):
The one phase we pick to improve:
### new techniques with food and play
### new escape training techniques
### family/kids: who can start doing what

# Purple Belt <command>
What "solid" looks like here (drive, frustration, verbal cue from rest...):
Finish work / style we add (position, precision, speed...):
New environments or handlers it should work with:

# Brown Belt <command>
What mastery looks like:
The funny/annoying thing a dog this good does:
What we play with from here:

# Black Belt <command>
Which title/competition/score earns it:

--- Media (optional)
videos I have or want to record:
photos I have or want to take:
```
