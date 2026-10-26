## on the subject of music offset

this could have a variety of sources, from hardware & software of metal and flesh
the best offset is the one a player chooses which feels best for themself, but that doesn't necessarily mean any particular offset on the software side
-> TODO add diagram of what i mean

as for how to deal with this, uhhhh
TODO figure out


## music annotations (chart)
each individual background music track (a.k.a the battlefield for a match) will have a file of annotations containing information about the notes & time signature/bpm changes \
the format can be anything, but for now we will use the `.aff` format used by (arccreate)[https://github.com/Arcthesia/ArcCreate] \
it is a plaintext format with `;` as delimiters between entries which might be a note, hold note, timing event, etc

for clarity we will use `.chart` to refer to such a file for our purposes.
we will use the term 'note' to refer to such an annotated note within the `.chart`


for more information, see -> TODO link to music gameplay explanation



## the music loader
it may be possible that loading the `.chart` all at once may lead to variable amounts of offset, but for simplicity we will do that for now (as of fall 2026)

the `.chart` format is designed to be easily modified by a human, but it will need to be interpreted and stored in data structures when loaded by the game.


## annotation playback
the game will have 2 'lanes' of notes playing back simultaneously (room for expansion on this eventually) \
1 should be for tap notes (in the format of `(timing, num)` in the `.aff` format \
	where `timing` is the timestamp in (miliseconds after start of music) at which such a note should be played



